```bash
usage: main.py [-h] [-pub PUB] [-priv PRIV] [-jwks] [--kid KID] [--jku JKU]
               [--gen-token] [--get-secret GET_SECRET]

options:
  -h, --help            show this help message and exit
  -pub PUB              Path to public key.
  -priv PRIV            Path to private key.
  -jwks                 Generate jwks config file.
  --kid KID             Set kid
  --jku JKU             Set jku
  --gen-token           Generate token.
  --get-secret GET_SECRET
                        URL to get secret trough SQLi

```
