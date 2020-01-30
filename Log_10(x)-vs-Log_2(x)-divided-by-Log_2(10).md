# Log_10(x) vs Log_2(x) / Log_2(10)
Recently I was a having a conversation with someone as to why I sometimes choose to use `Log_2(x) / Log_2(10)` instead of a direct `Log_10(x)`, so I thought I would permanently document my reasoning.

# High Level Call
At the highest level a this can be represented as the difference between `log10f(x)` vs `log2f(x) / log2f(10.0f)`. A simple optimization is to simply cache the value of `log2f(10.0f)`. After doing that you're simply left with a call to `log2f` and a `divss` (`_mm_div_ss`, SSE divide single float from XMM vector). [Here](https://gcc.godbolt.org/#z:OYLghAFBqd5QCxAYwPYBMCmBRdBLAF1QCcAaPECAM1QDsCBlZAQwBtMQBGAFlICsupVs1qhkAUgBMAISnTSAZ0ztkBPHUqZa6AMKpWAVwC2tQVvQAZPLUwA5YwCNMxEJICspAA6oFhdbT1DE0FvXzU6Kxt7IycXd0VlTFV/BgJmYgJA41NOBJVw2lT0gki7R2dXDwU0jKzg3Ori0ujYyoBKRVQDYmQOAHIpAGZrZEMsAGpxQZ1kI2YCBCnscQAGAEFVtca1ZHG0WmrxqlZUefHWWipJwYARc9RgKghOFYA6Fao2qdl17bxd/aHY6nAjnSRXKZ3E7AcHPN4fL6DH5bNI7PZ0Q7oLoOdjnbTXKEPOHvRHIv4AjGgrEGHGYMHoAn3YDElakzabYFnaEvABiAH1pABPCwPXkQQGgzmggAebXGtFQmGlvU8BHZAHZpONiJgCN1aEyXk9Zd9Juqbuz1lLDSt%2BUKLLQeeLKUcTmdZfLFcrMKqNVqdXriAboca5QB6PFUU3ic2WtbW7m2gXCh6SJ0S10g8YehVKlVq9Yx/26/VM2EeiOscHR2OF9bU2k2m7JkXAF43Z0HKnY3E5r35v3aktBm0QE1Is0WutrBu4xPN%2B20DsZ2d0vt5n0FjaaoeB4NEit49A1qcbes9unzlup5cu1fZuW572%2Bws7gOl6GSMfh%2BknzZ9DpWBAPo3D6UhTD6FYwNQYCdDkORxgULoejpIZODAghgKgtoOgAaxANwViEYDuDAiCoNIGC%2BjAhQQCIzDIIA0g4FgJA0CMTw8HYMgKGdDiuIqUYRGAPkCGIAxaFw0gqC4ghnFoiAHCwsCHGsdJBWA9DSHYowtAIAB5WhWA0xjSCwOZRHYZSzLwHVkgAN0wWjTKVJIDDkzSwOsOSgNM1g8AcYh1L0LBPNIMS8CMTyOhoegmDYDgeH4VwhGElB4JkIQAtoyAOlQVV/GcgBafTJBoxJkg0CBzDqHJSHMZpyhcXJQj8OhapCHw2toRqYgqBoKoKIpan0bJBCUfIUhqEprDKPrmsUaaOoaabetaTgOiQ7pei4QDgNA8DrKo6UAA4ADYirO7g9mEURxggMSJNwuUIFwQgSEmSRBlycY9H47jPsGSQ5TgmQ5Aw5ScNIfDCOIvpSMO0yqJoujwshva%2BjK0gopeIjyOg4CIcYqHHOIXwNG4IA%3D%3D%3D) is some example codegen for the various possible methods of doing this.

At a first glance it might seem like it would be faster to use `log10f` given that it doesn't require an additional divide, of course the true performance is going to be based in the library implementation. One may immediately assume that because we are working with a base 2 system, log2 might be inherently faster, and while that may be true, it's not why I choose to do this.

# Library Implementation
Visual Studio comes with its own implementation of these math functions. I'm not entirely sure where MSVC keeps its binaries for this, but I do know where LLVM and Clang keeps theirs on Windows (which are quite explicitly labels as ms-win, but may be made the LLVM team). The initial place to check would be `api-ms-win-crt-math-l1-1-0.dll`, but that seems to just forward all of its calls to `ucrtbase.dll`, so that's what I've decompiled.

## Log2
Log2 is a pretty simple implementation, some common assembly, couple of `movsd`, `addsd`, and `mulsd` instructions, nothing out of the ordinary.

## Log10
Log10 is quite similar, once again seeing things like `movsd`, `addsd`, and `mulsd`. But there are also some other unique instructions, things like `vmovq`, `vpsubq`, `vsubsd`.

## Difference
So what is the difference between these? At a passing glance they look like basic math functions. The principle difference between the instructions starting with `v` and those which don't is that `v` instructions are `vector` instructions. Now if you're familiar with SIMD you might note that `addsd` and the like are also vectorized instructions; but the difference isn't that they are vectorized, the difference is that `v` instructions are from Advanced **Vector** Extensions, commonly referred to as AVX, whereas `addsd` and the like are from Streaming SIMD Extensions, commonly referred to as SSE. The reason this is bad is due to the performance impact of [AVX-SSE Context Switching](https://software.intel.com/en-us/articles/avoiding-avx-sse-transition-penalties), very briefly when switching contexts the CPU has to save certain parts of the registers which is quite slow, as such it is recommended to never (or at the very least, not frequently) switch between AVX and SSE.

So the first problem is that the _library_ is switching between contexts, but that's not the only problem.

# Compiler CodeGen
The final problem is that for a long time your compiler has probably been generating SSE instructions for all of its floating point math. While it can be instructed to use AVX, it usually defaults to SSE, and even when enabling AVX I haven't seen it exclusively use AVX, if anything I've seen it merely enable extensions up to and including SSE 4.2, but not AVX.

# Conclusion
Thus we can see 2 problems with using `log10`, both revolving around the same issue. The library implementation performs context switching, and when it gets back to your code it'll have to perform more context switching. As such I choose to use formulas like `Log_2(x) / Log_2(10)` when possible. If I do need maximum precision, and don't care much about micro-performance, than I may indeed use `log10`. But in general I prefer, and quite frankly enjoy, writing optimized code, and as such choose to go with the more optimized path, even if a little more obscure.