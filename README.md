# Enhanced Rail Fence Cipher (Swap + Modular Arithmetic + XOR)

A stronger version of the classic rail-fence transposition cipher, designed for the CC5009NI Cyber Security in Computing module.

The classic rail-fence cipher only rearranges letters, so it has a tiny key space and predictable patterns. This design adds two more layers on top of the transposition: a character swap inside fixed-size blocks, then modular addition and XOR on each character's ASCII value. Every layer is reversible, so the plaintext is fully recovered.

## Inputs

- **Plaintext**
- **Depth**: number of rails, also used as the swap block size
- **Key**: a small integer used for the modular addition and the XOR

## Encryption

1. Write the plaintext diagonally across `depth` rails (zig-zag).
2. Read the rails row by row to get the intermediate text.
3. Split it into blocks of `depth` characters and swap the first and last character of each block.
4. Convert each character to its ASCII value.
5. Modular addition: `x = (ascii + key) mod 128`.
6. XOR with the key: `x = x XOR key`.
7. Convert the values back to characters to get the ciphertext.

## Decryption

1. Convert each ciphertext character to its ASCII value.
2. XOR with the key.
3. Modular subtraction: `x = (x - key) mod 128`.
4. Convert back to characters and undo the block swap.
5. Rebuild the rail-fence grid with the same depth and read it diagonally to get the plaintext.

Worked example (steps 1-3): `RAILFENCE CYPHER` with depth 3 reads off the rails as `RFEPALE CYHRINCE`, splits into `[RFE] [PAL] [EC ] [YHR] [INC] [E]`, and the first block becomes `EFR` after the swap.

## Testing

Each case was encrypted and decrypted by hand, step by step, and the original plaintext came back every time.

| # | Type | Plaintext | Depth | Key |
|---|------|-----------|-------|-----|
| 1 | Alphabetic with a space | `RAILFENCE CYPHER` | 3 | 5 |
| 2 | Alphanumeric | `P0wer` | 2 | 3 |
| 3 | Longer alphabetic | `MUSCLEBLAE` | 4 | 4 |
| 4 | Special characters | `Omega#@` | 2 | 8 |
| 5 | Numeric | `95642` | 3 | 9 |

## Full report

[Enhanced-Rail-Fence-Cipher-Report.pdf](Enhanced-Rail-Fence-Cipher-Report.pdf) has the full write-up: background on the classic cipher, the algorithm, both flowcharts, every test case worked step by step, and the evaluation.

## Flowcharts

`flowcharts/` holds the encryption and decryption flowcharts. Open them in [draw.io / diagrams.net](https://app.diagrams.net/).

## Limits

This is a teaching cipher, not production cryptography. With a small key and a known structure it can be broken by brute force. Use AES or another vetted algorithm for real data.

Designed by [Abinesh Karki](https://abineshkarki.com.np/).
