# EX-NO-7-Implement-DES-Encryption

## Aim:

To use the Data Encryption Standard (DES) algorithm for a practical application, such as securing sensitive data transmission in financial transactions.

## ALGORITHM:

1. DES is based on a symmetric key encryption technique that encrypts data in 64-bit blocks.
2. DES uses a Feistel network structure with 16 rounds of processing for encryption.
3. DES has a 64-bit key, but only 56 bits are used for encryption (the remaining 8 bits are for parity).
4. DES applies initial and final permutations along with 16 rounds of substitution and permutation transformations to produce ciphertext.

## PROGRAM :
```
#include <stdio.h>
#include <stdint.h>
#include <string.h>

uint32_t feistel(uint32_t r, uint32_t k) {
    return ((r << 4) ^ (r >> 5) ^ k) + (r ^ 0x5A827999);
}

void des_block(uint32_t *L, uint32_t *R, uint64_t key, int decrypt) {
    for (int i = 0; i < 16; i++) {
        int round = decrypt ? (15 - i) : i;
        uint32_t subkey = (uint32_t)((key >> (round % 32)) ^ (key >> (32 - (round % 32))));
        uint32_t temp = *R;
        *R = *L ^ feistel(*R, subkey);
        *L = temp;
    }
    uint32_t swap = *L; *L = *R; *R = swap;
}

int main() {
    char msg[256] = {0};
    uint64_t key = 0x133457799BBCDFF1ULL;

    printf("Enter message: ");
    fgets(msg, sizeof(msg), stdin);
    msg[strcspn(msg, "\n")] = 0; // Remove trailing newline

    int len = strlen(msg);
    // Round length up to the nearest multiple of 8 bytes (zero-padding)
    int padded_len = ((len + 7) / 8) * 8;
    if (padded_len == 0) padded_len = 8;

    uint32_t L[32], R[32];
    int blocks = padded_len / 8;

    // Encrypt block by block (8 characters at a time)
    printf("Encrypted (Hex): ");
    for (int b = 0; b < blocks; b++) {
        memcpy(&L[b], msg + (b * 8), 4);
        memcpy(&R[b], msg + (b * 8) + 4, 4);
        des_block(&L[b], &R[b], key, 0);
        printf("%08X %08X ", L[b], R[b]);
    }

    // Decrypt block by block
    char dec[256] = {0};
    for (int b = 0; b < blocks; b++) {
        des_block(&L[b], &R[b], key, 1);
        memcpy(dec + (b * 8), &L[b], 4);
        memcpy(dec + (b * 8) + 4, &R[b], 4);
    }

    printf("\nDecrypted: %s\n", dec);
    return 0;
}
```
## OUTPUT :

<img width="595" height="206" alt="image" src="https://github.com/user-attachments/assets/8beea4cb-05bf-47e5-8a07-58cb8f965ce9" />

## RESULT : 
The program is executed successfully
