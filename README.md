

## Credentials

```bash
SECRET_DIR=$(mktemp -d)

gh secret set CHECKSUM_PGP_SECRET_KEY <<
gh secret set CHECKSUM_PGP_KEY_PASSWORD
```
