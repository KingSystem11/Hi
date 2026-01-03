# Exton Discord Bot

## Overview

Exton is a comprehensive Discord bot built with discord.py, featuring 400+ commands across 15+ categories. The bot provides advanced server management capabilities including anti-nuke protection, automoderation, music playback, games, giveaways, and various utility functions. It uses a sharded architecture to handle multiple servers efficiently.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Core Bot Framework
- **Bot Class**: Custom `Exton` class extending `commands.AutoShardedBot` with 2 shards for scalability
- **Context**: Extended `Context` class with additional utilities like typing indicators and reference handling
- **Cog System**: Modular command organization using discord.py's Cog pattern with a custom base `Cog` class

### Command Organization
Commands are organized in `cogs/commands/` with each feature as a separate file:
- Security: `antinuke.py`, `blacklist.py`, `block.py`, `emergency.py`
- Moderation: `automod.py`, `nightmode.py`, `ignore.py`
- Entertainment: `Games.py`, `fun.py`, `music.py`, `ship.py`
- Utilities: `help.py`, `general.py`, `Embed.py`, `timer.py`, `giveaway.py`
- AI Features: `imagine.py` (image generation via Prodia API)

### Anti-Nuke System
Located in `cogs/antinuke/`, a comprehensive protection system with dedicated handlers for:
- Ban/kick detection (`antiban.py`, `antikick.py`)
- Channel operations (`antichcr.py`, `antichdl.py`, `antichup.py`)
- Role management (`antirlcr.py`, `antirldl.py`, `antirlup.py`)
- Webhook protection (`antiwebhook.py`, `antiwebhookcr.py`, `antiwebhookdl.py`)
- Bot addition prevention (`antibotadd.py`)
- Member/guild updates (`anti_member_update.py`, `antiguild.py`)

Each anti-nuke module uses audit log analysis with rate limiting and cooldown mechanisms to prevent API abuse.

### Automoderation System
Located in `cogs/automod/`, event-driven moderation with:
- `antispam.py` - Message flood detection
- `antilink.py` - URL filtering (excludes GIFs, Spotify)
- `anti_invites.py` - Discord invite blocking
- `anticaps.py` - Excessive caps detection
- `anti_emoji_spam.py` - Emoji abuse prevention
- `anti_mass_mention.py` - Mention spam control

### Games System
`games/` directory contains standalone game implementations:
- Chess, Connect Four, Tic-Tac-Toe
- Battleship, Rock-Paper-Scissors
- Wordle, TypeRacer, 2048
- Country Guessing, Reaction Games

Games use PIL for image generation and custom Discord UI components.

### Database Architecture
SQLite databases via `aiosqlite` stored in `db/` directory:
- `anti.db` - Anti-nuke settings and whitelists
- `automod.db` - Automod configurations and ignored channels/roles
- `prefix.db` - Custom guild prefixes
- `block.db` - Blacklisted guilds/users
- `media.db` - Media-only channel settings
- `invc.db` - Voice channel role assignments

Database singleton pattern in `db/_db.py` with connection pooling and retry logic for locked database handling.

### Prefix System
Dynamic prefix resolution via `get_prefix` method querying `prefix.db`, with fallback to default prefix. Supports per-guild customization.

### AI Integration
- OpenAI-compatible API for chat responses (`utils/ai_utils.py`)
- DuckDuckGo search integration for internet access
- Prodia API for image generation (`prodia/constants.py` defines models/samplers)
- Multi-language support via `lang/` JSON files

## External Dependencies

### Discord Libraries
- `discord.py` v2.4.0 - Core Discord API wrapper
- `wavelink` v3.4.1 - Lavalink wrapper for music playback
- `jishaku` - Developer/debugging utilities

### Database
- `aiosqlite` - Async SQLite operations
- `motor` - Async MongoDB driver (available but SQLite primarily used)

### Image Processing
- `Pillow` v11.0.0 - Image manipulation for games and features
- `Augmentor` - Image augmentation utilities

### AI/ML Services
- `openai` - AI chat completions
- `duckduckgo-search` v6.3.6 - Web search functionality
- `langdetect` - Language detection
- `gtts` - Google Text-to-Speech

### Web/API
- `aiohttp` - Async HTTP client
- `httpx` - Modern HTTP client
- `Quart`/`Flask` - Web server for webhooks
- `requests` - Synchronous HTTP

### Utilities
- `PyYAML` - Configuration file parsing (`config.yml`)
- `python-dotenv` - Environment variable management
- `colorama` - Terminal output styling
- `chess` - Chess game logic
- `pytz` - Timezone handling
- `topggpy` - Top.gg API integration

### External Services
- Top.gg webhook integration (`top-gg/` directory)
- Prodia API for AI image generation
- Quotable API for typeracer sentences
- FEN-to-image service for chess visualization