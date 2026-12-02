![[hash_functions_lecture_10(1).pdf]]
# Hash Functions

## Hash Function Basics
### Definition
- A hash function can take any input and produces a fixed-length output. 
- More possible inputs that outputs means collisions are inevitable by pigeonhole principle
- Goal is to make collisions practically impossible to find

Hashes can be thought of like fingerprints for data, a short, unique (seemingly) identifier. 
### Functions vs. Permutations
- Permutations require domain (input space) and range (output space) to be identical in size and are bijective & invertible (one input <-> one output)
- Hash functions are many-to-one and **deliberately discard information, making "un-hashing" impossible**.
### Hash Tables
*Non-cryptographic*
- Stores key-value pairs
- Hash key to decide where to store pair
- O(1) lookup as you can just hash the key to find where value is stored
- Ideally, hash function has minimal collisions for the types of values we expect to store
##### Collision Handling
If multiple keys hash to the same location, we can use:
1. **Chaining:** Store them all at that same location
2. **Open Addressing**: Store each subsequent collision at the next free slot
The more collisions, the worse the hash table performs.
### Cryptographic Hash Functions
Prioritise security over speed, collision handling isn't an option. Goal is to prevent adversary from finding any collisions.
## Types of Hash Functions
### Keyed Hash Functions
Polynomial time algorithm that takes a key and input string and gives an output hash.
- Deterministic for a fixed key *k* 
- Key is generally public
- Thus, security must hold even when the key is known
- In this way, they are different from MACs where key secrecy is essential
##### Why use keys?
- Prevents pre-computing attacks
	- Attacker can't spend years building up, say, a rainbow table, until they know the key.
	- Also forces them to rebuild every time a new *k* is selected
- Can use the same function with different keys rather that having to use an entirely new function
- Makes theoretical analysis (security proof through games) simpler
	- For un-hashed, theoretically the adversary could just return a known collision
	- In a security game, key is generated at the start, so there are no known collisions
### Unkeyed Hash Functions
Deterministic function that takes any input and returns a fixed length output hash.
- No key required
- Same input always produces same output
- Completely public and standardised

In practice, most cryptographic hash functions are unkeyed, they are simpler to use and implement. Examples include SHA-256, SHA-3, MD5 (broken) and SHA-1 (deprecated). Thus, **unkeyed hash functions are more practically relevant**.
### Fixed-Length  
Compression function:
- Takes an input of fixed length $n'$ 
- Outputs a hash of fixed length $n$
- where $n' > n$
- For example, $H: \{0,1\}^{512} \rightarrow \{0,1\}^{256}$
- This is used as the building block for variable length functions
### Variable-Length
- Takes an arbitrary length string
- Output: fixed length $n$ 
- For example: $H: \{0,1\}^{*} \rightarrow \{0,1\}^{256}$
- **Most practical functions are variable-length**
### Fixed-Variable Relationship
- Variable-length functions are built from compression functions
- Using techniques such as Merkle-Damgard
- Padding schemes ensure proper block alignment

Only consider functions where domain > range:
- Ensures compression can actually occur
- Makes collisions inevitable
## Security Notions
*Hard means cannot be done within polynomial time.*
From weakest to strongest, stronger implying the weaker:
### Preimage Resistance (One-Way Property)
Given a hash value, $y$, it should be hard to find any input $x$ such that $H(x) = y$
#### Preimage Resistance Game:

![[Pasted image 20261202124212.png]]

1. Generate a random key
2. Pick an input of arbitrary size
3. Find hash of input
4. Pass output to adversary and have them guess the input
5. It should take $O(2^n)$ operations for the adversary to successfully find any $x'$ ($x'$ does not necessarily $= x$) such that $H_k(x') = H_k(x) = y$ 
### Second-Preimage Resistance (Targeted Collision Resistance)
Given one input $x$, it should be hard to find $x'$ such that $H_{k}(x) = H_{k}(x')$
#### Second-Preimage Resistance Game:

![[Pasted image 20261202124758.png]]

1. Generate random key $k$
2. Pick input of arbitrary size $x$
3. Pass $x$ to adversary
4. It should take $O(2^n)$ operations for adversary to find $x'$ such that $H_{k}(x) = H_{k}(x')$ and $x \neq x'$

This differs from preimage as the adversary receives a specific input $x$, whereas preimage, adversary is given a hash and must find any $x$.
### Collision Resistance
It is hard to find any two distinct inputs $x$ and $x'$ such that $H(x) = H(x')$.
#### Collision Resistance Game

![[Pasted image 20261202125254.png]]

1. Generate random key $k$
2. Should take $O(2^{\frac{n}{2}})$ operations to find $x$ and $x'$ such that $H_{k}(x) = H_{k}(x')$

Adversary has freedom to choose both inputs. Must have a larger output size to maintain this level of security due to the birthday attack (next heading).
## Attack Complexity & The Birthday Paradox

### Preimage Attack Strategy 
1. Try random inputs x1, x2 ...
2. Compute H(x1), H(x2) ...
3. Stop when H(xi) = target value
4. After q queries, probability of success is $\frac{q}{2^n}$
5. Thus, expect to take $2^n$ queries

### Collision Attack Strategy
1. Try random inputs x1, x2 ...
2. Compute H(x1), H(x2) ...
3. Stop when H(xi) = H(xj) and xi != xj
4. After q queries, probability of success is $\frac{q^2}{2^{n+1}}$
5. Thus, expect to take $\sqrt{2^{n+1}} \approx 2^{\frac{n}{2}}$ queries

**Collision attacks are exponentially faster than preimage attacks!**
### The Birthday Paradox
How many people needed for a 50% chance of a shard birthday. With 365 birthdays, the answer is only 23.

We can generalise this to hash functions:
- $2^n$ possible hash outputs
- Need $\approx 2^{\frac{n}{2}}$ samples ($x_{i}, H(x_{i})$ pairs) for a 50% collision probability

![[Pasted image 20261202130449.png]]
![[Pasted image 20261202130526.png]]
### Output Size & Security Parameter Requirements

![[Pasted image 20261202130746.png]]
![[Pasted image 20261202130758.png]]

## Relationships Between Security Notions

### Second-Preimage Resistance $\implies$ Preimage Resistance

>**Lemma:** For every adversary A that wins the preimage game, we can construct an adversary B that wins the second-preimage game.

Proof idea:
1. B receives challenge input $x$ in second-preimage game
2. B computes H(x) = y and hands it to A
3. A returns x' such that $H(x') = H(x) = y$
4. Since H has essentially infinite domain, its highly likely that $x \neq x'$
5. Therefore, B wins second-preimage game.

**If we can break second-preimage resistance, we can certainly break the weaker preimage resistance**.
### Collision Resistance $\implies$ Second-Preimage Resistance

> **Lemma:** For every adversary A that wins the second-preimage game, we can construct an adversary B that wins the collision game.

1. B runs collision adversary A internally
2. When A needs challenge x for its game, B chooses a random x from domain and hands it over
3. A returns x' such that $H(x') = H(x)$ and $x \neq x'$
4. B can then output $(x, x')$ as a collision

**Any second-preimage attack immediately gives a collision attack**, assuming second-preimage resistance for every value in range.
### Separations 
Can we have collision resistance without preimage resistance?

Let $G$ be a collision-resistant hash with $n$-bit output. Define a new hash $H$ with $n+1$-bit output:
$$
H(x) = \begin{cases} 
0 \parallel x & \text{if } |x| = n \\ 
1 \parallel G(x) & \text{otherwise} 
\end{cases}
$$
*If input $x$ happens to $n$ bits long, prepend 0 and output, otherwise run $x$ through $G$ and prepend 1 to the result.*
1. Collision resistance holds because $G$ is defined to be collision resistant
2. Preimage resistance is broken because any the only thing done to an input fulfilling the first condition is prepending a 0, so it is trivial to find the input from the output (just strip the 0)

This doesn't break any lemma because the probability that the challenge $y$ for the preimage security game starts with 0 is negligible.

This highlights the difference between the worse and average case, we can invent some algorithm that breaks our games like above, but the games hold for actually practical algorithms.

### Why Focus on Collision Resistance?

1. It is the strongest security notion - implies the others under reasonable assumptions
2. Most demanding requirement, birthday paradox makes it the hardest to achieve
3. Critical for digital signatures, collision attacks can be used to forge them
4. Important for integrity protection, prevents substitution attacks

Some applications only require weaker notions:
1. Key derivation often only needs preimage resistance
2. For password hashing, second-preimage resistance is sufficient
3. Proof of work may use entirely different security models

It is standard practice to design for collision resistance, as it:
1. Provides a margin of security
2. Enables the widest range of use
3. Simplifies security analysis

*When*

### Practical Applications & Security Levels
```[cite: 2, 3]

Whenever you're ready, lay out your understanding of **Topic 1: Hash Function Basics & Definitions**, and we will go through it step-by-step.
