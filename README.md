# Project Aegis (`AEGIS//LAB`)

    Aegis is my self-hosted AI homelab and workshop — local models, shared memory, custom electronics,
    and 3D-printed builds.

    - **Build log & full lab map:** https://projectaegis.dev
    - **Agent-readable docs:** https://projectaegis.dev/llms.txt (`llms-full.txt` for a single-file
    blueprint)
    - **YouTube:** https://www.youtube.com/@aegisbuilds
    - **Discord:** https://discord.gg/2EHAGH8WZG
    - **Contact:** contact@projectaegis.dev

    ## How the lab works

    **Cloud AI builds the lab. Local AI runs it.**

    I use Claude and Gemini to help design the architecture, write and debug code, model 3D parts, and
    run test harnesses against my local models. Day-to-day, the lab runs on local GPUs at home (Intel
    Arc Pro B65 32 GB + NVIDIA RTX 3060 12 GB) so voice, shared memory, research runs, and camera
    events stay inside my network.

    I'm learning as I go and documenting what works, what breaks, and how it gets fixed.

    ## What's coming to this repo

    Code is published here **one piece at a time** once it's working well enough to be worth copying,
    cleaned up with placeholder configs, and checked for licences and leaks.

    Planned pieces:
    1. **ESP32-S3-BOX-3B voice firmware** — custom C firmware on ESP-IDF over LiveKit WebRTC (first up
    once re-tested end-to-end).
    2. **`memshift` router & context distillation proxy** — Python FastAPI proxy sitting in front of
    Brain and Talker.
    3. **Shared memory & overnight Janitor tooling** — Obsidian vault + ChromaDB indexing and filing
    scripts.
    4. **Local research runner** — SearXNG + code-verified quote checking.
    5. **Camera watchdog funnel** — Frigate + Home Assistant + Talker/Brain escalation once built.

    Star or watch this repo to catch releases as each piece lands.

    ## Licence

    My own code here is released under the [MIT License](LICENSE) unless a piece notes otherwise for
    third-party components.
