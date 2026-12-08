# n8n easy install

Self-host [n8n](https://n8n.io) at home in a few minutes: an Ubuntu VM created with Multipass, n8n and Postgres in Docker, exposed safely through a Cloudflare Tunnel (no open port on your router), and kept up to date by Watchtower.

## What you get

| Service | Role |
|---|---|
| `n8nio/n8n` | n8n itself |
| `postgres:16-alpine` | its database |
| `cloudflare/cloudflared` | the tunnel to your domain, no port forwarding |
| `containrrr/watchtower` | automatic n8n updates |

## Requirements

- A domain registered on or proxied through Cloudflare
- [Multipass](https://canonical.com/multipass) on your host machine

## Install

### 1. Create an Ubuntu VM with Docker

```bash
multipass launch docker --name n8n --cpus 4 --memory 8G --disk 50G
multipass shell n8n
```

### 2. Get the project

```bash
git clone https://github.com/JeremieAlcaraz/n8n-easy-install.git
cd n8n-easy-install
```

### 3. Create the `.env` file

```bash
chmod +x init.sh
./init.sh
```

The script asks for your database credentials, your domain and your Cloudflare Tunnel token (see [`.env.example`](.env.example)).

### 4. Create the Cloudflare Tunnel

1. Sign in to [Cloudflare Zero Trust](https://one.dash.cloudflare.com)
2. Go to **Networks → Tunnels** and create a `cloudflared` tunnel
3. Name it (for example `n8n_app_prod`) and pick **Docker**
4. Copy the command shown and keep only the token, for `init.sh`
5. Add a public hostname for your domain that points to the n8n service:

   ![Cloudflare public hostname settings](https://github.com/user-attachments/assets/25416f3a-1dfd-45b8-bfeb-3e6a77d8aa7a)

Then follow the prompts in the terminal.

### 5. Start n8n

```bash
docker compose up -d
```

n8n is now live on your domain.

## Troubleshooting

- Check that your domain is set up correctly in Cloudflare
- Check that the tunnel token is valid and has the right permissions
- Read the logs: `docker compose logs -f`

## Resources

- [Multipass docs](https://multipass.run/docs)
- [Cloudflare Tunnel docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [n8n docs](https://docs.n8n.io/)

## License

[MIT](LICENSE)
