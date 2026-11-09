# Keshav M.

I build local-first software that works when the cloud doesn't — private messaging, shop ledgers, and meeting notes that stay on your machine.

## Selected work

### HUSH — private messaging you can host yourself
[github.com/itskeshavm-sketch/hush](https://github.com/itskeshavm-sketch/hush)

End-to-end encrypted messaging for Android with no accounts, no server history, and no edit path. The client, relay, and protocol are all open source; the relay is a few hundred lines of Node with no database, so you can run it on a laptop or a free Cloudflare Worker.

`Kotlin` `Jetpack Compose` `Node.js` `WebSocket` `E2EE`

### VyaparTrack — WhatsApp orders into a real ledger
[github.com/itskeshavm-sketch/vyapartrack](https://github.com/itskeshavm-sketch/vyapartrack)

A tracker for small Indian shops that run on WhatsApp. It reads Hinglish order messages and turns them into customer, item, cost, profit, and revenue, with a local dashboard and an Android app. All order parsing runs offline on the device — no API key, no AI service, no server required.

`Node.js` `Android` `WhatsApp` `Local-first`

### Recorda — meeting notes without the bot
[github.com/itskeshavm-sketch/recorda](https://github.com/itskeshavm-sketch/recorda)

A browser meeting recorder. Capture a meeting tab plus your mic, transcribe with Groq Whisper, separate speakers, summarize, and chat with the transcript. No bot joins the call, and you bring your own keys.

`Node.js` `Whisper` `Groq` `Speaker diarization`

## How I build

- **Local-first by default.** Data stays on the machine unless the user explicitly sends it somewhere.
- **Bring your own keys.** No shared API keys, no hidden accounts, no telemetry.
- **Status tables, not feature lists.** Every README says what works and what does not.
- **Small enough to audit.** A relay should be readable; a parser should still work when the network is down.

## Also on GitHub

[ai-trading-bots](https://github.com/itskeshavm-sketch/ai-trading-bots) — paper-first trading bots for NSE stocks, crypto, and memecoins. Live mode is behind an explicit arm switch.

---

Best way to reach me is an issue on any of the repos above.
