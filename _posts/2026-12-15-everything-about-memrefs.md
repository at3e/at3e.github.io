# MLIR Overview

# Bufferization dialect

# How Bufferization optimization affects things downstream


# Hardware aspects 
bf16 precision is used, batch size is kept to 1.
How a tensor sits in 1-D memory
A tensor is a flat buffer plus one stride per dimension:
address = Σ index[i] × stride[i].

A contiguous (B, C, T) = (8, 8, 20) tensor has strides (160, 20, 1): consecutive t are adjacent in memory.

In PyTorch, transpose and permute only reorder the strides. Nothing moves, so they cost nothing at that point. The consumer then reads with a different address pattern.
In your MLIR flow, after --flatten-contiguous-memref everything is a 1-D buffer, and a transpose ends up as one of two things:
folded into the consumer's indexing, so the consumer reads with jumps in the address;
or turned into a copy loop, where one side (read or write) is sequential and the other jumps.
What matters: does the innermost dimension change?
reordering	example	in memory
innermost dim stays	(T,B,C)→(B,T,C), transpose(0,1)	moves contiguous blocks (8 floats here): cheap block copies
innermost dim changes	(B,C,T)→(T,B,C), permute(2,0,1)	every element jumps (stride 20): a scatter/gather of single floats, the expensive kind
only a size-1 dim moves	spec_gru output [T,1,B,H]→[T,B,1,H]	same order in memory, effectively a reshape: costs nothing, or at most a plain sequential copy
So the expensive case is the one that changes the innermost dimension, whether you write it with transpose or permute. The ONNX GRU's [0,2,1,3] output reorder keeps H innermost, so it moves rows of 8 floats. For the one-direction spec_gru it only moves a size-1 dimension, so the order in memory doesn't change.

Why time-major helps the GRU loop
Each step of the GRU loop reads x[t] (8×8 = 64 floats) and writes out[t]. Where those 64 floats sit depends on the layout:

layout	address of x[t] elements	access per step
(B, C, T) (your input)	160b + 20c + t	64 single floats, each 20 apart
(B, T, C) (old batch_first)	160b + 8t + c	8 runs of 8 contiguous floats
(T, B, C) (now)	64t + 8b + c	one contiguous run of 64
With time-major data, each step's input and output are one contiguous block. On hardware that means one sequential burst instead of 8 (or 64) separate accesses, and the address is just 64·t + offset.

What it costs
The expensive innermost-dimension change still happens, but now only once:

on encoder entry, for the real and imaginary parts ((B,C,T)→(T,B,C));
for the covariance's (B, C, T) operand.


ONNX can't express the bit-indexed table (no bitcast op, and its built-in GRU gates would bypass it anyway), so I'm checking whether the torch-mlir FX path can carry it after fixing the mixed int types.
