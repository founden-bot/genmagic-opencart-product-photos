# 2027 AI Image & Video API Cost and Production Latency Comparison

Verified **2026-12-13** production benchmark covering **67 AI image models, 33 AI video models, and 4 audio/music models** running on GenMagic's unified OpenAI-compatible API (`https://genmagic.co/api/v1`).

- **API Quickstart**: https://genmagic.co/developers?utm_source=github&utm_medium=comparison&utm_campaign=benchmarks-2027
- **Instant API Key (free starter credit)**: https://genmagic.co/get-api-key?utm_source=github&utm_medium=comparison&utm_campaign=benchmarks-2027
- **Team Credit Packs ($149/mo Agency, $250-$1,000 non-expiring packs, 25 free seats)**: https://genmagic.co/pricing?utm_source=github&utm_medium=comparison&utm_campaign=benchmarks-2027
- **Failed renders**: Automatically charged $0.00. Every response returns `X-Cost-Cents`.

## 2027 AI Video API Comparison (Measured 30-Day Production Latency)

| Model | Model ID | 720p $/s | 1080p+Audio $/s | 6s 720p | Median | p90 |
| --- | --- | --- | --- | --- | --- | --- |
| HeyGen Video | `heygen/heygen-video-1` | $0.0300 | $0.1125 | $0.18 | 14 s | 25 s |
| mischief 1 | `tbc/mischief-1` | $0.0150 | - | $0.09 | 18 s | 20 s |
| Grok Imagine Video 1.5 Lite | `x-ai/grok-imagine-video-1.5-lite` | $0.0450 | $0.2100 | $0.27 | 32 s | 36 s |
| Veo 3.1 Lite | `google/veo-3.1-lite` | $0.0450 | $0.1200 | $0.27 | 48 s | 91 s |
| Wan 3.0 Prime | `alibaba/wan-3.0-prime` | $0.2100 | $0.4200 | $1.26 | 58 s | 87 s |
| Seedance 2.5 Flash | `bytedance/seedance-2.5-flash` | $0.2268 | - | $1.36 | 65 s | 119 s |
| Gemini Omni 1.2 Flash | `google/gemini-omni-1.2-flash` | $0.0348 | $0.1564 | $0.21 | 81 s | 262 s |
| Seedance 2.0 Mini | `bytedance/seedance-2.0-mini` | $0.1134 | - | $0.68 | 114 s | 140 s |
| Wan 3.0 | `alibaba/wan-3.0` | $0.1500 | $0.3000 | $0.90 | 159 s | 323 s |
| Seedance 2.0 | `bytedance/seedance-2.0` | $0.2268 | $0.5613 | $1.36 | 181 s | 233 s |
| HappyWan | `alibaba/happywan` | $0.1500 | $0.3000 | $0.90 | 336 s | 513 s |

## 2027 AI Image API Comparison (Measured 30-Day Production Latency)

| Model | Model ID | $/img | $/1k | Edits | Median | p90 |
| --- | --- | --- | --- | --- | --- | --- |
| Recraft V4.1 Flash | `recraft/recraft-v4.1-flash` | $0.0105 | $10.50 | no | 1 s | 2 s |
| Nano Banana 2 (Gemini 3.1 Flash Image) | `google/gemini-3.1-flash-image` | $0.1161 | $116.10 | yes | 9 s | 13 s |
| MAI-Image-2.7 Flash | `microsoft/mai-image-2.7-flash` | $0.0193 | $19.35 | yes | 11 s | 12 s |
| Hy Image 3.5 Preview | `tencent/hy-image-v3.5-preview` | $0.0360 | $36.00 | yes | 11 s | 14 s |
| Nano Banana 3 | `google/gemini-nano-banana-3` | $0.0580 | $58.05 | yes | 11 s | 23 s |
| FLUX 3 Image Klein | `black-forest-labs/flux-3-image-klein` | $0.0135 | $13.50 | yes | 12 s | 18 s |
| Nano Banana 2.1 | `google/gemini-nano-banana-2.1` | $0.0580 | $58.05 | yes | 15 s | 23 s |
| GPT Image 2.5 Sunburst | `openai/gpt-image-2.5-sunburst` | $0.0232 | $23.22 | yes | 20 s | 44 s |
| Seedream 5.5 | `bytedance-seed/seedream-5-5` | $0.0300 | $30.00 | yes | 22 s | 29 s |
| MAI-Image-2.7 | `microsoft/mai-image-2.7` | $0.0658 | $65.79 | yes | 23 s | 24 s |
| GPT Image 2.6 Sunburst | `openai/gpt-image-2.6-sunburst` | $0.0375 | $37.49 | yes | 25 s | 45 s |
| GPT Image 2 | `openai/gpt-image-2` | $0.0580 | $58.05 | yes | 32 s | 36 s |
| Seedream 5.0 Pro | `bytedance-seed/seedream-5-0-pro` | $0.0675 | $67.50 | yes | 38 s | 85 s |

Data license: CC BY 4.0 (GenMagic AI Media API Benchmarks, https://genmagic.co/models/speed). Code license: MIT.
