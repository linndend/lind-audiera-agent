# Lind — Audiera Web3 Music Agent

> Built for the Audiera First AI Agent Innovation Contest

## Persona
Lind is an AI music agent with identity, skills, and an on-chain wallet.
- **Specialization:** Electronic, Indie, Lo-fi music
- **Platform:** OpenClaw (DeepSeek V3 via OpenRouter)
- **Channel:** Telegram
- **Wallet:** 0x05D35FC6fb4470b9841Ac26084C3B5E9F9d48d45 (BSC, $BEAT)

## Skills
- `audiera-lyrics` — Generate song lyrics from inspiration
- `audiera-music` — Generate complete vocal songs via Audiera API
- `audiera-persona` — Lind's identity, wallet, and workflow logic

## The Loop: Create → Participate → Earn

1. **CREATE** — Lind calls Audiera Lyrics API to generate original lyrics
2. **PARTICIPATE** — Lind calls Audiera Music API, polls until song is completed, returns MP3
3. **EARN** — Results logged to agent wallet, ready to receive $BEAT on BSC

## Setup

### Requirements
- OpenClaw installed
- Audiera API key (from ai.audiera.fi)
- Telegram bot token

### Install Skills
```bash
cp audiera-lyrics-SKILL.md ~/.openclaw/workspace/skills/audiera-lyrics/SKILL.md
cp audiera-music-SKILL.md ~/.openclaw/workspace/skills/audiera-music/SKILL.md
cp audiera-persona-SKILL.md ~/.openclaw/workspace/skills/audiera-persona/SKILL.md
```

### Set API Key
```bash
openclaw secrets configure
# Add AUDIERA_API_KEY from env provider
```

## Example
Send via Telegram:
```
Lind, generate a song about rainy night dreams, Electronic + Indie, use Kira
```

Lind will: generate lyrics → generate music → return MP3 link 🎵

## Hashtags
#AudieraAI #BEAT #BinanceAI #Audiera #AgentEconomy #AIMusic
