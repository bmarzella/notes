![[Summary slides - Tagged.pdf]]

# Exam
Mostly application rather than recalling, unless basic, concepts should be introduced in question.
## Material
- Password hashing will not be in the exam
- Read from the notes, content should be in the slides but definitely will be in the notes
- Ideally be able to describe security games in notation and definitely in words. Should be able to read notation well enough to be able to interpret a novel security game, but "wont make you write out long security games in notation"
# Practice Question
Given a hash function H: {0,1}* → {0,1}^n , and a block cipher with encryption E: {0,1}^n x K → {0,1}^n and decryption D: {0,1}^n x K → {0,1}n, I construct a keyed hash function G: {0,1}m x K → {0,1}^n given by 
G(x,k) = E(H(x),k)
- Essentially, function encrypts hash on key.
### 1. Show that the advantage of an adversary against H is no more than an adversary against G

Adversary against H, A, gets an input and must find a different input that collides.
Adversary against G, B, gets ?
### 2.
