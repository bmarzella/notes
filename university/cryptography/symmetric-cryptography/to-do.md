---
handwriting-page-id: a5741a9e-1504-4493-a212-512b521510b1
---
1. Modes of operation
2. CBC MAC
3. prf swiching lemma
4. prg construction from prfs
5. ruby rackoff construction
6. hash constructions 1 and 2
7. HMACs
8. random oracles
9. Key Derivation Functions
10. Merkle Trees & Authenticated Data Structures

- **Modes of Operation (Lectures 5 & 10):** Why ECB fails IND-CPA security, and how randomized modes (CBC, CTR, OFB, CFB) achieve CPA security using random IVs/nonces.
    
- **CBC-MAC (Lecture 11):** Why CBC formatted as a MAC requires a fixed $0^n$ IV (rather than a random IV) and outputs only the final block tag.
    
- **PRF Switching Lemma (Lecture 9):** Bounding the advantage ($\frac{q^2}{\vert{}\mathcal{Y}\vert{}}$) of distinguishing a secure $n$-bit block cipher (permutation) from a true PRF for $q$ queries.
    
- **PRG from PRFs (Lecture 9):** Constructing a pseudorandom generator $G(k)$ by evaluating a PRF $F(k, \cdot)$ on fixed, distinct inputs $(x_1, \dots, x_l)$.
    
- **Luby-Rackoff Construction (Lecture 9):** Building a $2n$-bit secure block cipher from an $n$-bit PRF using a 3-round Feistel network with three independent subkeys.
    
- **Hashes as a Whole (Lectures 12, 13 & 14):** Preimage vs. collision bounds (Birthday attack $\mathcal{O}(2^{n/2})$), the Merkle-Damgård transform with $\langle L \rangle$ padding, Davies-Meyer compression ($E_x(m) \oplus m$), and Sponge constructions (Keccak/SHA-3).
    
- **HMACs (Lectures 15 & 16):** Length-extension attacks on naive $H(k \parallel m)$ and the dual-pass inner/outer pad construction $H((k \oplus opad) \parallel H((k \oplus ipad) \parallel m))$.
    
- **Random Oracles (Lecture 15):** The ideal black-box heuristic model used to prove security when instantiating hash functions in complex protocols.
    
- **Key Derivation Functions (Lectures 17 & 18):** Extract-and-expand paradigms (HKDF), password hashing (PBKDF2, Scrypt/Argon2i memory-hard functions), and distinguishing games.
    
- **Merkle Trees & ADS (Lecture 19):** Binary hash trees allowing $\mathcal{O}(\log n)$ membership proofs and sorted trees for non-membership verification.
