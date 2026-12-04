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
| Video studio (FFmpeg, Remotion, XTTS) | PC | **Yes** |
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
| 3 | Video studio: OpenRouter for text/vision; Kokoro/ComfyDeploy voice; Qwen-Image images | Small–medium |
| 4 | Containerize video studio onto Hetzner (FFmpeg/Remotion, one render at a time, at night, memory-capped) | **Large** |
| 5 | Nightly retention cleanup + disk alerts on the server | Small |
| 6 | Optional: nightly backup of "forever" folder to PC or Storage Box | No |

## Still open
1. Make the live (prod) database the master; retire the "copy local DB to prod" step.
2. Where Money Decisions runs now.
3. Measure: server `df -h / && sudo du -sh /var/lib/docker /opt/*`;
   PC size and count of `D:\APPS\video-studio\projects`.
