# Phinxz

I build the software behind Stellar and EzLife: Discord trading infrastructure,
marketplaces, and the payment services underneath them.

Most of it runs privately for real communities, so the repositories stay closed.
The work below is what can be shown.

## Platforms

**CATIFIED** · marketplace · private
Hypixel SkyBlock marketplace: Next.js storefront, Supabase data layer, private
escrow worker, and a legacy Discord escrow bot. Marketplace and peer-to-peer
escrow code are built; real-money checkout, custody, and staff tooling are not
connected yet.
`TypeScript` `Next.js` `Postgres` `Docker`

**ListingBot** · Discord bot · private
Bot for SkyBlock trading communities: live Hypixel listings, ticket workflows,
per-guild licensing, SkyBlock valuation, crypto transaction tracking, audit
logs, and optional OAuth member verification.
`Node.js` `discord.js` `SQLite`

**Stellar AutoMM** · escrow bot · private
Peer-to-peer escrow for LTC, BTC, and ETH trades inside Discord threads. One
wallet per deal, chain-verified deposits, a payout state machine, dispute
resolution, and AES-256-GCM key storage. Solana wallet code exists; escrow
stays disabled.
`Node.js` `SQLite` `BlockCypher`

**EzCord** · server protection · private
Self-hosted Discord protection: OAuth verification, member and role snapshots,
pullback queue, alt detection, and structure backups. Bring your own bot, keep
your own SQLite database.
`Next.js` `discord.js` `Prisma`

**EzSecure** · account tooling · private
Securing service for Minecraft and Microsoft accounts. Rotates credentials,
removes foreign passkeys and OAuth grants, enrolls TOTP, and stores the result
encrypted.
`Node.js` `AES-256-GCM` `SQLite`

**NoLifeStreaming** · streaming · private
Anime catalogue and streaming platform. Next.js frontend, Fastify backends,
AniList metadata, and a separate media service for accounts, library, and watch
history.
`Next.js` `Fastify` `Docker`

## Tools

**[totp-gen](https://github.com/PixelledCat/totp-gen)** · public
TOTP codes in the browser, plus revocable share links that show the current
code without handing over the secret.

**[Payment-Api](https://github.com/PixelledCat/Payment-Api)** · public
Self-hosted BTC and LTC payments. A fresh wallet per order, polling and webhook
confirmation, keys encrypted at rest.

**aperture** · private
Personal visual media index: anime, illustration, photography, GIFs, short
video. Hand-written CSS, hand-drawn SVG icons, one normalised model across more
than 20 provider APIs.

**PhinxzMovies** · private
Movie and TV catalogue with library, favourites, continue watching, and a player
flow. Vanilla JS front end on Express and SQLite.

**[Nexis](https://github.com/PixelledCat/Nexis)** · public
Hypixel helper mod on Fabric. Early.

**Autometa** · private
Six page site on AI, made for a school expo.

**Game-1** · private
Unity URP sample project, used for learning.

## Stack

- TypeScript, JavaScript, Python, Java
- Next.js, React, Tailwind
- Node.js, Fastify, Express, discord.js
- PostgreSQL, Supabase, SQLite, Prisma
- Docker, Caddy, PM2, Linux

## Contact

Discord: `phinx.acc4`
