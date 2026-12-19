# GPG Signing Action

A GitHub composite action that creates and verifies armored detached GPG signatures.

The action imports the supplied private key into a temporary GPG home, signs each listed file, and verifies the resulting `.asc` signature. It is intended for Linux GitHub Actions runners.

## Usage

```yaml
permissions:
  contents: read

steps:
  - name: Sign files
    uses: ImageMagick/gpg-signing-action@main
    with:
      key: ${{ secrets.GPG_PRIVATE_KEY }}
      passphrase: ${{ secrets.GPG_PASSPHRASE }}
      files: |
        ImageMagick-7.1.2-3.tar.gz
        ImageMagick-7.1.2-3.zip
```

For each file, the action creates an armored detached signature beside it. For example, signing `ImageMagick-7.1.2-3.tar.gz` creates `ImageMagick-7.1.2-3.tar.gz.asc`.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `key` | Yes | Armored GPG private key. |
| `passphrase` | Yes | Passphrase for the GPG private key. |
| `files` | Yes | File paths to sign, one path per line. |

Store the private key and passphrase as GitHub Actions secrets. The action removes the temporary GPG home after signing and verification complete.

## License

This project is licensed under the [ImageMagick License](LICENSE).
