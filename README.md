# Digital Signature Demo using RSA

## Objective
To demonstrate digital signatures for message authentication and integrity using RSA cryptography.

## Technologies Used
- Python
- Cryptography library
- RSA Algorithm
- SHA-256 Hashing

## How to Run
1. Generate keys:
   python3 key_generation.py

2. Sign message:
   python3 sign_message.py

3. Verify signature:
   python3 verify_signature.py

## Result
If the message is unchanged, signature is valid.
If the message is altered, signature verification fails.
