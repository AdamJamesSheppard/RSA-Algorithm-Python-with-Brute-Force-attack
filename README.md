# RSA-Algorithm-Python-with-Brute-Force-attack
A naive implementation of the RSA algorithm with the aim to describe the maths behind the algorithm.

* uses no built-in functionality except basic arithmetic functions 
* Explains the Mathematics from a Number theoretic perspective 
* easily changed to support larger primes etc 
* open to suggestions for improvements

## The mathematical idea

Choose distinct primes $p,q$, set $N=pq$ and $\varphi(N)=(p-1)(q-1)$. Choose $e$ coprime to $\varphi(N)$ and solve $ed=1\pmod{\varphi(N)}$ using the extended Euclidean algorithm. The extended Euclidean algorithm yields integers $s,t$ such that $es+\varphi(N)t=1$; reducing this identity modulo $\varphi(N)$ gives $d=s\bmod\varphi(N)$.

For a message representative $0\leq m<N$, encryption is $c=m^e\bmod N$ and decryption is $c^d\bmod N$. This arithmetic demonstration leaves the original brute-force exercise in place, clarifies the existence condition for inverses and checks the residue domain. It uses textbook, character-wise RSA, which is deterministic and unsuitable for actual cryptographic protection. It does not claim to implement a secure protocol.

Targeted local checks verified the modular inverse, refusal of a noncoprime inverse, round-trip encryption/decryption for small fixed teaching parameters, and rejection of a symbol outside the modulus. The historical large prime enumeration and brute-force exercise were not rerun.

## Mathematical textbook introduction

[Read the mathematical introduction (PDF)](docs/Textbook-Introduction.pdf) · [LaTeX source](docs/Textbook-Introduction.tex).

The companion develops the mathematical foundations, worked examples, figures, implementation changes and limitations.
