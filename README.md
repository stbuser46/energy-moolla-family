# energy.moolla.family

Serves the **public** key Tesla needs for a household Home Assistant setup
(Tesla Fleet integration), at:

    https://energy.moolla.family/.well-known/appspecific/com.tesla.3p.public-key.pem

Only the public half is here; the private key stays on the Home Assistant
server (`/config/tesla_fleet.key`). Published with GitHub Pages; Cloudflare
has a DNS-only CNAME `energy` → `stbuser46.github.io`.
