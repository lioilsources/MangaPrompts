# ROADMAP — MangaPrompts

Tsumiki: Flutter builder promptů pro AI obrázky + Telegram Mini App (web přes `tgbot/` FastAPI/aiogram → ComfyUI na SPARKu), karty restyle/hair/animate.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: udržované
- Poslední commit 2026-11-22
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Telegram release: rotace Cloudflare Access tokenu a xAI klíče před prvním veřejným deployem (`docs/telegram-release.md` §0)
- [ ] Telegram release: prod a dev bot u BotFathera, doména `app.ol1n.com`, Main Mini App, menu button, media preview, Apps Center (20 nezaškrtnutých kroků, ruční) (`docs/telegram-release.md`)
- [ ] Kadeřník: gate „účes projde na obou enginech“ → plnit katalog jen přeživšími; do té doby karta skrytá (`Prompts/04-PLAN-kadernik.md` §5) (neověřeno proti kódu)
- [ ] Restyle: E2E scénáře 1–10 v Telegramu, prioritně 7 (shozené ComfyUI) a 3 (zůstatek); povolit `comfyui.service` na SPARKu, ať restyle přežije reboot (`docs/restyle-rollout-results.md` §6)
- [ ] Restyle: selhání `_watch_job` se zavřenou appkou uživatel nezjistí (`docs/restyle-rollout-results.md`)
- [ ] Telegram Stars platby jako podmínka featuringu (později, volitelně) (`docs/telegram-release.md`)
- [ ] Plány 01/02/05 (3D viewer, repose, kadeřník v Ol1nLLM) jsou implementované v Ol1nLLM, čekají na ověření na zařízení (`Prompts/01`, `02`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
