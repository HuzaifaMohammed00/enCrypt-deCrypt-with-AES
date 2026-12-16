# Text Encryption and Decryption Demo

A small Python command-line exercise that uses `cryptography.fernet.Fernet` to encrypt and decrypt text. Fernet provides authenticated symmetric encryption; this program is a learning demo, not a production secrets-management tool.

## Requirements

- Python 3
- The `cryptography` package

Install the dependency:

```bash
python -m pip install cryptography
```

## Run

```bash
python AES.py
```

At the prompt, enter `e` to encrypt text or `d` to decrypt a Fernet token. When encrypting, save the generated key securely if you will need to decrypt the result later. The program cannot recover text without the matching key.

## Important key-handling note

The key is the only way to decrypt the output. Do not lose it, share it publicly, or commit it to source control. The demo accepts text and keys through an interactive terminal and does not provide secure key storage; do not use it to protect sensitive or production data.

## About the implementation

Despite the repository name, the script uses Fernet rather than implementing AES directly. Fernet is a higher-level encryption format built on established cryptographic primitives and includes integrity verification.

## License

See [LICENSE](LICENSE).
