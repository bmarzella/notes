![[week18-side-channels-aes(1).pdf]]
# AES
Looking at 128-bit key with 10 rounds.
**Input:** 16-byte plaintext `x[16]` and 16-byte key `k[16]`
**Output:** 16-byte ciphertext `y[16]`
### Overview
1. Plaintext XOR'd with a round key derived from the main key
2. Apply lookup table to each byte
3. Diffusion
	1. Permute bytes around
	2. Transform bytes
4. Repeat $r$ times.
### Detailed Process
1. Plaintext is loaded into a matrix 
2. Bitwise XOR with round key, resulting matrix filled with $a_{0}, a_{1} \dots$
3. Fetch S-Box (lookup table) values for each matrix array, build $b$ matrix
4. Matrix bytes are moved around
	1. Not sure how as a whole, don't think it matters 
	2. `xtime()` is a sub-process. Takes a byte, left shifts by one (doubling), if the most significant bit (MSB) was `0`, then return. If it was `1`, that `1` has just fallen off. We XOR by `0x1B` (`=0001 1011` or `27`, this number wraps the byte with added diffusion) 
	3. Important part, the byte being ran through `xtime()` is dependent on the key, so the **branch is indirectly influenced by the key**, opening up the opportunity for a simple power-trace attack.
## SPA-like Attack on `xtime()`
Assuming we have physical access and can analyse power trace:
1. Observe program flow in power trace
2. Look at `xtime(B0)` 
3. Recover key byte
4. Repeat for each key byte separately
### Detailed Process
1. Pass plaintext `x` in, yields power trace `p(t)` (and encryption result though we don't really need it).
2. If we see the branch in the power trace, we know that the MSB of the byte entering `xtime()` was `1` and conversely we know if it is `0`.
3. Doesn't directly yield key bit, however, we know plaintext, so we can brute force only the 256 relevant key bits and discard any that wouldn't work.
	- This halves the key space for this one byte
4. Repeat with a new value of `x`. Now 1/4 key space. After 8 repetitions (in a perfect world), we've narrowed down the key bit to only one possibility!
### Mitigations
Normally, the attack succeeds in about 10 traces, much more efficient than a cryptographic attack.
To mitigate, we can implement `xtime()` as:
```c
(( y << 1) ^ ((( y >> 7) & 1) * 0x11b))
```
Without going into too much detail, this results in the same thing, but will always execute regardless of the value of the MSB.

Compilers might try to optimise and re-introduce the branch, so make sure that doesn't happen! Also exploitable if a CPU doesn't take constant time for multiplications.
On bigger CPUs, T-tables can be used (out of scope.)
## Differential Timing Attack on `xtime()`
Even with the above fix, `xtime` results in non-constant execution across the entire AES process. 
If we assume the rest of the process is constant time, we'll call it $T_{\text{rest}}$, then $AES_k(x)$ takes $T_{\text{rest}}$ + total time for all `xtime`s.

1. Give input $x$, get out $AES_{k}(x)$ and runtime $T$
2. Repeat many times for different inputs and collect their respective runtimes
### Detailed Process
Similarly to the previous attack:
- We attack byte-by-byte
- Test all 256 candidates
- Against many pairs

1. Run AES on $n$ known plaintexts, time how long each takes.
2. For each candidate key byte:
	1. Colour the timings for the plaintext based on the MSB that guess would yield.
	2. Average the timing for our two colours and calculate the delta, yields a score
	3. Maximum difference must be the correct key byte.
#### Why does this work?
$$
T(k,x) = T_{\text{xtime}}(k,x) + T_{\text{rest}}
$$
Total runtime is the sum of the rest of AES (which is constant or independent noise) plus all `xtime` executions. When we guess the **key byte** correctly, our sorting into the `MSB = 0` and `MSB = 1` heaps matches what actually happened inside the CPU. Because `MSB = 1` takes slightly longer (e.g., an extra cycle), the `MSB = 1` heap has a noticeably higher average runtime than the `MSB = 0` heap, while all other `xtime` variations average out equally across both heaps. When we guess the key byte wrong, traces are sorted randomly into the two heaps, so their average runtimes show almost no difference.