# Cryptography Challenge Solutions

## Overview
This repository contains three cryptography challenges. All flags have been successfully extracted.

## Pattern Analysis
Two flags follow the pattern `cry{...}` (cryptography flag format), while one contains a plaintext message.

## Challenge Solutions

### 1. XOR Challenge (xor.py)
**File**: `xor.py`  
**Type**: XOR cipher with multiple keys  
**Flag Output**: `institut teknologi sepuluh nopember`

**Explanation**: 
- Uses XOR operations with multiple keys (KEY1, KEY2, KEY3)
- Given: k1 (KEY1), k21 (KEY2 ^ KEY1), k23 (KEY2 ^ KEY3), f123 (FLAG ^ KEY1 ^ KEY3 ^ KEY2)
- Solution recovers keys using XOR properties:
  - KEY2 = k21 ^ KEY1
  - KEY3 = k23 ^ KEY2
  - FLAG = f123 ^ KEY1 ^ KEY2 ^ KEY3

### 2. XOR-XOR Challenge (xorxor.py)
**File**: `xorxor.py`  
**Type**: Multi-key XOR cipher with cyclic key repetition  
**Flag**: `cry{xorxor_is_fun}`

**Explanation**:
- Uses 5 keys with XOR operations
- Given: k1, k21 (KEY2 ^ KEY1), k23 (KEY2 ^ KEY3), k1234 (KEY1 ^ KEY2 ^ KEY3 ^ KEY4), f45 (FLAG ^ KEY4 ^ KEY5)
- KEY5 is derived using known flag prefix 'cry{'
- Solution reconstructs all keys and decrypts the flag

### 3. Diffie-Hellman RSA Challenge (diffie-rsa.py)
**File**: `diffie-rsa.py`  
**Type**: Hybrid Diffie-Hellman and RSA cryptography  
**Flag**: `cry{aarrghh}`

**Explanation**:
- Combines a non-standard Diffie-Hellman variant (using XOR instead of modular exponentiation) with RSA encryption (e=3)
- Exploits weak RSA with small exponent (e=3) - allows cube root attack
- Steps:
  1. Calculate shared_int using XOR operations: A ^ (g ^ B) (note: uses XOR, not modular exponentiation)
  2. Take cube root of ciphertext c (since e=3)
  3. XOR result with shared_int
  4. Convert to bytes to get flag

### 4. Web Challenge
**File**: `web.txt`  
**URL**: http://195.85.19.90:6012  
**Status**: Server unreachable (connection timeout)

## Summary of Flags Found
1. **xor.py**: `institut teknologi sepuluh nopember`
2. **xorxor.py**: `cry{xorxor_is_fun}`
3. **diffie-rsa.py**: `cry{aarrghh}`

## Common Pattern
- All cryptography challenges use XOR operations as a core mechanism
- Two challenges use the CTF flag format: `cry{...}`
- One challenge reveals an institution name (ITS - Institut Teknologi Sepuluh Nopember)
- All challenges require understanding of basic cryptographic operations
