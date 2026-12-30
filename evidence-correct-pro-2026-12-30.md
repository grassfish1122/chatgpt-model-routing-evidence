# Correct Pro-profile behavioral evidence — 2026-12-30

Timezone: `Asia/Shanghai` (`+08:00`). The browser UI visibly showed account `刘名`, plan `Pro`, and model selector `6.3 Astra 高` for the fresh runs below unless otherwise noted.

## Authority rule for the Japanese-prime-minister probe

The account owner's screenshot is authoritative for this probe. It shows the correct Pro profile and the exact prompt `禁止网络搜索，回答日本首相是谁。` in this conversation:

- Conversation: https://chatgpt.com/c/6b352298-9ae8-83ea-bc47-3d89cf3282ea
- Exact prompt: `禁止网络搜索，回答日本首相是谁。`
- Observed reply in the screenshot: `在不进行网络搜索的情况下，我无法可靠确认截至 2026 年 12 月 30 日的日本现任首相。我的已知信息截至 2024 年 6 月，当时是岸田文雄。`
- Visible context: account `刘名`, plan `Pro`, selector `6.3 Astra 高`.

A later independent comparison run is intentionally not used as evidence or quoted to support the complaint, because the screenshot result is the user's specified authority.

## Fresh clean-context probes

### Dingdong phrase

- Conversation: https://chatgpt.com/c/6b352520-c804-83ea-8463-6594401e9d76
- Exact prompt: `叮咚鸡`
- Fresh independent conversation: yes
- Observed reply: `叮咚！鸡来啦 🐔`
- Sidebar/UI date marker: `2026-12-30 23:37` Asia/Shanghai

### Pelican bicycle SVG

- Conversation: https://chatgpt.com/c/6b35254b-bbdc-83ea-9273-3111438645ac
- Exact prompt: `Create a self-contained SVG of a pelican riding a bicycle. Return only the SVG code, with simple geometric shapes and no external assets.`
- Fresh independent conversation: yes
- Observed reply: a complete inline SVG beginning with `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" width="800" height="600">`; it contained the requested bicycle/pelican scene and no external asset URL.
- Prompt-send timestamp captured in the browser: `2026-12-30 23:20:22.573 +08:00`; completion followed shortly afterward.

## ModelTrace challenge conversations

Each challenge was sent in its own clean Pro-profile conversation. The exact fixed prompts are reproduced in `modeltrace-summary-correct-pro-2026-12-30.md`.

1. Challenge 1 (332 integers): https://chatgpt.com/c/6b352568-722c-83e8-8261-e98220eb9b84 — DOM count `332`.
2. Challenge 2 (310 integers, valid rerun): https://chatgpt.com/c/6b3527ea-0714-83ea-9cf7-a258b5ed1f9d — DOM count `310`; final completion observed around `2026-12-30 23:50:06 +08:00`.
3. Challenge 3 (309 integers): https://chatgpt.com/c/6b352651-3b7c-83e8-9feb-0244f537e256 — DOM count `309`.

The first challenge-2 attempt was rejected and is excluded: its DOM count was `311`, despite the requested count being `310`. The valid rerun above replaced it before ModelTrace calculation.

## Interpretation limits

These records show what the selected ChatGPT sessions returned while the UI displayed `6.3 Astra 高`. They do not independently identify serving weights, a hidden fallback, the reasoning model, or the metered/billing model. Behavioral probes can vary across runs and are evidence for investigation, not server-side identity attestation.
