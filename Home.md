# Welcome to the helix2-cipher wiki!

⚠️ Educational Cipher: Helix2 has NOT undergone formal cryptanalysis. This is a educational/hobby project.

## Background

I've tried to create a stream cipher using nested and more complex operations than the standard stream ciphers.

## The operation

Each shuffle contains 4 compound (complex) and 4 simple operations

![helix2-compond](https://github.com/user-attachments/assets/72f8ca66-c12d-4d67-8dc5-a32b210d1882)

![helix2-simple](https://github.com/user-attachments/assets/c64bc039-9e50-4436-ab40-1424a5b0393a)

Each shuffle operation is performed on the 16 x 32-bits fields (0:15) 16 times.
* 1st round ; (Row-wise mixing (horizontal) and Diagonal mixing (cross-diffusion) (#1:#8).
* 2nd round ; Column-wise mixing (vertical) and including mirrored Diagonal mixing (#9:#16).

![helix2-pattern](https://github.com/user-attachments/assets/f2de1ba7-66d9-4597-ba11-2cb09e8f16ee)

Each round includes an addition of the original state.

The combination of complex, simple and two rounds, is what I found was the best, in order of security and performance.

## Security Testing

**Statistical Randomness**: Passes both Dieharder and PractRand test suites
- PractRand: 32GB output with no anomalies detected
- Dieharder: All tests pass with healthy p-values

⚠️ Statistical tests only verify randomness, not cryptographic strength.

Educational Cipher: Helix2 has NOT undergone formal cryptanalysis. This is a educational/hobby project.


## More infomation

* [REPOSITORY](https://github.com/Yamakuku/helix2-cipher/)
* [README.md](https://github.com/Yamakuku/helix2-cipher/blob/develop/README.md)