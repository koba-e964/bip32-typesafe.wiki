Welcome to the bip32-typesafe wiki!

TODOs

- Implement the following:
  - [x] reading base58-encoded keys
  - [x] error handling in `compress`
- [ ] Avoid integer division because it's not constant-time
- Separate the following into packages:
  - [x] secp256k1
  - [x] base58
- [x] Make FE, Scalar and Compressed defined types
- [x] benchmarking
- [ ] benchmark secp256k1 operations
- [x] document all functions, packages
  - [x] base58
  - [x] secp256k1
  - [x] bip32
- [ ] Add README.md
- [ ] Add LICENSE
- [x] Implement fast constant-time multiplication in F_p
  - https://github.com/openssh/openssh-portable/blob/V_9_1_P1/fe25519.c#L196
- [ ] https://eprint.iacr.org/2015/1060.pdf