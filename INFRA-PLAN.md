# Infrastructure plan — less reliance on the home PC

_Status: planning only. No code or server changes made yet. Dated 2026-12-04._

## Goal
Hetzner + ComfyDeploy run everything. The home PC is never in the production chain;
at most it holds an optional backup copy.

## Current state
| Project | Runs on | Depends on PC? |
|---|---|---|
| Stock AI Pro (api.stockai-pro.com) | Hetzner (its jobs too) | No |
| Storefront website + checkout | Hetzner | No |
| Storefront scheduled jobs (13) | PC Task Scheduler | **Yes** |
| Video studio app | PC | Kept as-is, non-critical; Claude Code does the actual production |
| Money Decisions | **unknown — current host to confirm** | ? |

Server: Hetzner CPX32 `ubuntu-8gb-hel1-1`, Helsinki, 95.216.208.174, 4 vCPU, 8 GB RAM
(~3.5 GB free), ~75 GB disk, $12.59/month, ~20 TB traffic included.
Fixed price: load can slow or crash things, but cannot raise the bill.

## Decisions made
- **No Gemini.** Free tier = 20 requests/day vs ~90–150 needed. Replace with OpenRouter
  (1,000 free-model requests/day after a one-time $10 credit). Voice → Kokoro (CPU) or a
  ComfyDeploy TTS. Images → Qwen-Image on ComfyDeploy.
- **Retention policy (approved):**

| Keep | How long |
|---|---|
| Recipes (scripts, prompts, seeds, project JSON) | Forever |
| Generated clips (cut library) | Forever |
| Final videos of top 5–10% performers | Forever |
| Brand assets, performance data | Forever |
| Other final videos | 90 days (copies live on YouTube/socials) |
| Working files (frames, temp audio, drafts) | 7 days |
| Rejected renders | Delete immediately |

  Forever data ≈ 15 GB/year at 10 videos/day → fits on Hetzner.
- **Safety valve:** alert at 70% disk; at 85% auto-delete working files first; never finals.
- **PC role:** optional nightly pull of the "forever" folder (or a Hetzner Storage Box,
  ~€4/month per 1 TB). If the PC is off, nothing waits.
- **Rule:** every job runs on exactly one machine — disable on PC the moment it's added on the server.

## Steps
| # | Step | Code change |
|---|---|---|
| 0 | Disable the 7 Gemini jobs on the PC (Replenish, RetryRejected, GenerateBlogPost, TranslateContent, DiscoverBlueprints, BlueprintPrompts, PresetGenerate); check Google billing | No |
| 1 | Server crontab: reconcile-orders, cleanup-bespoke, buffer-check, winners → `curl 127.0.0.1:3007/api/cron/<name>` with `X-Cron-Token`; disable same on PC | No |
| 2 | Storefront: shared AI function → OpenRouter (translate, product-vision, verify-design, detect-text-bbox) | Small |
| 3 | Video studio stays as-is (no porting). Its stored videos go under the retention policy (keep recipes/clips/winners, prune the rest) | No |
| 4 | ~~Containerize video studio~~ — not needed. Production: Claude Code produces videos (ComfyDeploy for GPU, FFmpeg/Remotion in the session or on Hetzner at night) | — |
| 5 | Nightly retention cleanup + disk alerts on the server | Small |
| 6 | Optional: nightly backup of "forever" folder to PC or Storage Box | No |

## After setup — Capability UI ("compass")
Claude Code already produces better results than video studio's own pipelines. Video studio stays as a base; Next we put a **simple UI on
top of capabilities that already exist**, so routine runs don't need a Claude session (cheaper).

**Principle:** we don't build new generation logic in the UI. Each proven capability becomes a
**recipe** (a runnable script + a parameter file). The UI only shows the recipe's choices and runs it.

**Steps**
1. **Inventory** what Claude Code can already produce (reels, edits, lip sync, music, images,
   avatar) — where the scripts/workflows live, inputs, outputs, cost per run.
2. **Turn each into a recipe:** one command + JSON parameters (ComfyDeploy deployment, model,
   voice, length, style…). Saved in GitHub, outputs follow the retention policy.
3. **Compass UI** — possibly built on top of video studio (reuse its app/UI shell), admin-only:
   - Start screen: *what do you want to make?* — virtual avatar, reel, edit a video, music,
     product promo, marketing assets.
   - Each choice opens only the inputs that recipe uses (upload an image **or** have AI generate it, script, voice…).
   - Every setting shows: the **recommended** option, the alternatives, and a **note on its impact**
     (quality, cost per run, speed) — e.g. the lip-sync trade-offs we learned.
   - Buttons: **Run now**, **Schedule**, **Regenerate with changed settings**.
4. **Scheduler:** recipes on a schedule run on Hetzner + ComfyDeploy, no Claude needed.
5. **Claude Code stays for new capabilities** and fixes; the UI is for repeat runs.

**First target: virtual avatar of the owner explaining topics** → a new YouTube channel
(and likely Instagram). Check and turn into a recipe: Claude Code's native reel creation
(the old video-studio reel section never worked well).

**Video studio rules:** keep it while it does no harm — it never blocks the storefront or
server jobs, it holds no Gemini keys in active use, and its storage follows the retention policy.

## Still open
1. Make the live (prod) database the master; retire the "copy local DB to prod" step.
2. Where Money Decisions runs now.
3. Measure: server `df -h / && sudo du -sh /var/lib/docker /opt/*`;
   PC size and count of `D:\APPS\video-studio\projects`.
