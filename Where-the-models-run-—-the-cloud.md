*Tools · [Русский](%D0%93%D0%B4%D0%B5-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D1%8E%D1%82-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8-%E2%80%94-%D0%BE%D0%B1%D0%BB%D0%B0%D0%BA%D0%BE) · [Contents](Home)*

«Settings» → «Where the models run». Projects, the montage and finished videos **always stay on this computer** — only where the models shoot and the writer writes changes. You can switch at any time, without restarting the studio.

**This computer**Your own NVIDIA card from 16 GB. Free; the weights download here.

**Cloud**The studio rents a GPU server itself and pays from your account at the provider. No card of your own needed.

**Own server**The address and token of a server you started yourself — at any provider.

### Getting started in the cloud

1. **Provider and key.** Pick RunPod (Vast.ai is coming soon), top up your account there, paste the API key — the studio shows the balance.
2. **Graphics card.** Prices and availability are the provider’s at this minute. Pick any; the recommended one is the default.
3. **Models.** Tick the sets: they download to the server’s disk (the writer always).
4. **Deploy.** Disk → server → start → models → engine: ~10 minutes, you can leave the page.
5. **Shoot as usual.** A stopped server starts by itself for a shoot; with no jobs it turns off.

### Providers

RunPod is available now. Vast.ai (“soon”) comes after a test against the live service.

### What it costs

- **An hour of the server** — the card’s price while the server is on. The current run’s sum is in the header.
- **The disk with the models** — monthly until you delete it (≈ $5–14 for 70 GB).
- **Example:** a 1080p scene on an RTX PRO 6000 — ~1 min 15 s, ≈ $0.03–0.06; a one-minute clip of 24 scenes — ≈ $0.7–1.3.

### More

#### Provider key

«Where to get a key» opens the account settings. The key is kept on this computer only, encrypted by Windows, and goes only to the provider — never to the server (RunPod gives the server a key of its own, for that server only).

#### Graphics card

Cards from 24 GB with fp8 and a server with 64 GB of RAM are shown — the H3 weights are made for them. **Recommended: RTX PRO 6000 (96 GB)**: H3 and its text encoder fit together, scenes go without reloading the models. 24–32 GB cards cost less per hour but are slower. If the card is taken meanwhile, the studio waits for a free one up to 15 minutes (it can be cancelled).

#### Another data center

The disk with the models lives in one data center (on Vast, on one machine). If its cards run out — «Deploy in another data center»: the server and disk are deleted, a new one is deployed where the card is free; the models download again (~10 min).

#### Fast disk

After each start the server copies the weights from the network disk to its own (under a minute) — the first scene starts in seconds, not in 3 minutes.

#### Turn off when idle

After the chosen time without a shoot the server stops: the hour no longer runs, the models stay on the disk. 2 minutes before, the header shows «Keep on».

#### The header chip

«☁ RTX PRO 6000 · 0:27 · ≈ $1.12» — the card, the time and the sum since the last start. «Stop» stops it, «To PC» shoots on this computer (the studio asks whether to stop the server). While a server exists, the PC mode shows «Cloud is on · To cloud».

#### Delete everything in the cloud

The server and its disk are deleted at the provider — nothing more to pay. To shoot in the cloud again, deploy again.

#### Own server

The `ghcr.io/inikolax/remiqora-video-worker` image on any machine with NVIDIA: the `REMOTE_TOKEN` variable, port 8188, models in `/workspace/models`. The address must be https (http only for this computer and the local network).
