# Malaya — Burn After Writing

Isang minimalistang ephemeral venting web app na gawa sa Tailwind CSS at Vanilla JS, handa para i-deploy nang libre sa **Cloudflare Pages**.

## Mga Nilalaman ng ZIP
- `index.html` — Kumpletong single-file web application (UI, fire/wind canvas animations, at procedural ambient audio).
- `_headers` — Cloudflare Pages security & privacy headers (`Referrer-Policy: no-referrer`, `X-Frame-Options: DENY`).

## Paano i-deploy sa Cloudflare Pages
1. I-extract ang ZIP file na ito sa isang folder (o i-upload nang direkta ang ZIP file sa Cloudflare).
2. Mag-log in sa **Cloudflare Dashboard** -> **Workers & Pages** -> **Create** -> **Pages** -> **Direct Upload**.
3. I-drag at i-drop ang extracted folder (o ang `.zip` file) at i-click ang **Deploy site**.
