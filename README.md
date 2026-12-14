# join-spam

Python project for joining game rooms using configured accounts.

## Security

Do **not** commit `accounts.txt`, passwords, access tokens, or `.env` files. The repository ignores `accounts.txt` and Python cache files. Set runtime credentials through environment variables where supported:

```bash
export WEBSITE_PASSWORD='your-dashboard-password'
export GAME_CLIENT_SECRET='your-client-secret'
```

Copy `accounts.example.txt` to `accounts.txt` locally and add your own credentials. Use this project only where you have authorization and in accordance with the game/service rules.
