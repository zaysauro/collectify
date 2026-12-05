<div align="center">

# 🗃️ Collectify

### One home for everything you collect: books, vinyl, anime, games, movies, Pokémon cards…

Search a universal catalog backed by eight public databases, add items to your collections in one click, and share them with friends.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs)](package.json)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](tsconfig.json)
[![Neon](https://img.shields.io/badge/Neon-Postgres_+_Auth-00E599?style=for-the-badge&logo=postgresql&logoColor=white)](lib/db.ts)
[![Status](https://img.shields.io/badge/status-early_preview-F59E0B?style=for-the-badge)](#-status)

</div>

---

## 🔎 Universal catalog search

One search box, many sources (`lib/catalog.ts`):

| Category | Source |
|---|---|
| 📚 Books | Open Library, Google Books |
| 💿 Albums | iTunes, MusicBrainz |
| 🎌 Anime | AniList (GraphQL) |
| 🃏 Pokémon cards | Pokémon TCG API |
| 🎬 Movies and TV | TMDB *(needs `TMDB_API_KEY`)* |
| 🎮 Games | IGDB *(needs `IGDB_CLIENT_ID` + `IGDB_ACCESS_TOKEN`)* |

Results are normalized to a single shape (title, subtitle, cover, provider), with timeouts and hourly revalidation.

## ✨ Features

- 🔐 **Accounts** with Neon Auth
- 🗂️ **Collections** with visibility: `private`, `friends` or `public`
- ➕ **Add items** straight from catalog results
- 🤝 **Friends:** send and accept friend requests
- 📊 **Dashboard:** a responsive overview of your collections

## 🚀 Run locally

```bash
npm install
cp .env.example .env.local   # Neon database + auth, optional TMDB/IGDB keys
npm run dev
```

## 🚧 Status

Early preview. The core flows exist, but this isn't a finished product yet, so don't deploy it as one.

## 🤝 Contributing

Want your hobby supported (comics, LEGO, sneakers, coins…)? Open an [issue](https://github.com/zaysauro/collectify/issues) suggesting a public API, or add a provider to `lib/catalog.ts`.

<div align="center">

**Collector at heart? ⭐ Star Collectify and add it to your collection.**

</div>
