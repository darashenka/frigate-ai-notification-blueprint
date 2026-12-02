# Changelog

All notable changes to this project will be documented here.

## [0.4.1] - 2026-12-02
- Add an optional `Additional Conditions` input (condition selector, default empty). All conditions must pass before a new Frigate event is processed, e.g. only notify when nobody is home. Companion-app notification actions and Telegram callbacks bypass it, so the Silence buttons keep working. Existing automations are unchanged.
- Set `continue_on_error: true` on every `telegram_bot.send_photo` step. A Telegram failure (for example a 404 for a Frigate thumbnail that is not ready yet) no longer aborts the run, so the update loop, the cooldown helper and the LLMVision summary still run.

## [0.4.0] - 2026-08-25
- Add Telegram support via a new `Telegram Chats` input. Select the per-chat notify entities created by the Telegram bot integration (`notify.telegram_bot_<bot_id>_<chat_id>`) and each alert is sent with `telegram_bot.send_photo`: the Frigate snapshot, title and message as the caption, and inline `View Clip` / `Open Frigate` buttons. Applies to initial, update, final, and LLM summary notifications. Requires Home Assistant 2025.11+ (when Telegram notify entities were added).
- Add `Telegram Options` section: `Caption Format` (`plain_text` or `html`) and `Send Silently` (`disable_notification`).
- Drop Telegram's `markdown` / `markdownv2` caption formats. MarkdownV2 reserves 16 characters including `.` and rejects the whole message if any are unescaped, so a normal sentence like "Person detected by Yard." failed with `Can't parse entities: character '.' is reserved and must be escaped`. `html` mode is offered instead and the blueprint escapes `& < >` itself, also rendering the title in bold. Any automation with a markdown mode still saved is coerced to `plain_text`, since Home Assistant does not re-validate stored input values against a narrowed selector.
- Add a `Home Assistant` inline button pointing at the Event Summary Dashboard when configured, else the HA root. Link buttons are laid out two per row.
- Add Telegram `Silence 30m / 3h / 12h` buttons that mute the camera from the chat, writing to the same per-camera silence table as the Companion app's Silence action, so muting in one place silences both. These are callback buttons rather than links, so they carry no HTTPS requirement and work on any setup; they are only shown when a silence table is configured. Handled by a new `telegram_callback` event trigger, which replies via `telegram_bot.answer_callback_query` so the button doesn't spin until the query expires.
- Because `telegram_callback` is a global bus event, every automation created from this blueprint receives every press; each acts only when the callback's camera is one of its own selected cameras, and stops unconditionally afterwards so a callback can never fall through into the MQTT notification path with an empty payload.
- Resolve the Telegram photo URL and the Telegram link URLs separately, since they are fetched by different parties. The photo is downloaded by Home Assistant itself, so it uses internal URL → external URL → `http://127.0.0.1:8123`, which means the photo still sends when no URL is configured at all (previously a relative path was passed straight through and failed with "Request URL is missing an 'http://' or 'https://' protocol"). Links are tapped by the user, so they use external URL → internal URL and are omitted entirely when neither is absolute, rather than emitting an unusable relative path.
- Inline buttons are only emitted for `https://` URLs, because Home Assistant's `_make_row_inline_keyboard` only treats those as links - an `http://` or relative URL would render a dead button. Plain-`http://` links are appended to the caption as text instead, which Telegram auto-links.
- Telegram always links the MP4 clip, never the iOS HLS `master.m3u8` stream, which Telegram cannot play.
- Telegram calls are skipped entirely when no chat is selected, rather than letting `telegram_bot` fall back to "the bot's first allowed chat" and message somewhere the user never chose.
- `Mobile Devices` is now optional (defaults to empty), so a Telegram-only setup is possible.
- Fix `initial_sent` / `update_sent` being assigned inside a `repeat` sequence, where the value was scoped to the iteration and never reached the steps that depend on it. This left the auto per-camera cooldown and the announced-score dedupe inert; both now also work when only Telegram is configured.

## [0.3.9] - 2026-07-16
- Add optional AI Description Log Helper (`input_text`) under LLMVision Tweaks. When configured, every LLM-generated summary is persisted to the helper with timestamp, camera, and label. Display it on any dashboard with a markdown card for a scrollable event log.

## [0.3.8] - 2026-06-08
- Add `Suppress Known Faces` input (Quality Filters): comma-separated list of recognized face names to silence. Matches against Frigate's `sub_label` from native face recognition. Applies to initial, update, final, and LLM notifications.

## [0.3.7] - 2026-06-08
- Fix notification tap/action URLs to be absolute on all platforms (Android requires absolute URLs; iOS was tolerant of relative paths).
- Add `effective_base_url` that falls back through `base_url` → `local_url` so `video_ios`, `clip_url`, `snapshot_url`, and `thumbnail_url` are never left relative.
- Fix `silence_table_enabled` always evaluating as truthy when no per-camera silence table was configured, which caused the auto-cooldown to attempt writes against a nonexistent entity.
- Fix LLM notification channel mismatch: LLM summary used `{{ camera }}_notifications` while initial/update/final used `{{ camera_name }} Notifications`, preventing Android from replacing the camera card with the LLM summary.
- Raise default `max_tokens` from 20 to 100 and expand slider range to 4000; modern models (GPT-5, etc.) need higher limits to avoid truncated summaries.

## [0.3.6] - 2026-02-10
- Add optional requirement for zones to be present before the initial notification.

## [0.3.5] - 2026-02-10
- Fix mobile notification action - use HA-recommended default handling for missing trigger payloads.

## [0.3.4] - 2026-02-10
- Add optional camera override map to match Frigate camera names when HA entity ids differ.

## [0.3.3] - 2025-10-27
- Reduce auto per-camera cooldown to 25 seconds so LLMVision summaries are not skipped by the generated silence window.

## [0.3.2] - 2025-10-06
- Trigger notification updates only if detection score improves by more than 2% - reduces update spam

## [0.3.1] - 2025-10-05
- Hardcoded 30s per-camera cooldown after a push - writes to silence table if set.
- Notification tags: initial + updates use `tag: camera` to collapse per camera; final END uses `tag: id` to retain one card per event.

## [0.3.0] - 2025-10-05
### Added
- **iOS HLS live view**: when *iOS Notification* is enabled, notifications use the `.m3u8` stream where possible. Falls back to snapshot if a signed clip URL isn't available.
- **“View Live” action**: opens the camera entity in the HA app (`entityId:camera.<slug>`). Included on initial, update, end, and LLMVision notifications.
- **Per-camera “Silence” action**:
  - Tap **Silence** and (optionally) enter minutes (default 5, min 1, max 120).
  - Uses an **Input Text** helper to store a JSON map `{camera_slug: silent_until_ts}`.
  - If the helper isn't configured, falls back to a **global mute** (temporarily turns off this automation).
- **Optional Input Text** setting: *Per-Camera Silence Table (input_text)*.

### Changed
- **Update spam trimmed**:
  - Update notifications now fire only when **clip becomes ready**, **sub-label changes**, or **the zone match set changes**.
  - Pure snapshot churn is ignored for stationary objects.
- **Exclude zones take precedence** over includes at every step (initial, updates, end). Useful for carving out “privacy” pockets inside broad include areas.
- **Zone matcher hardened**: correct wildcard handling, proper escaping of regex metacharacters, and consistent anchoring strategy.
- **Signed clip URLs** preferred for iOS attachments when an external base URL is available.
- **Silence table auto-init**: gracefully treats empty/unknown/unavailable helper values as `{}`.
- **Debug logs cleaned up**: clearer one-liners showing `camera_silenced`, zone decisions, and update reasons.

### Fixed
- iOS attachments sometimes linked to MP4 before ready; now correctly fall back to snapshot or HLS.
- Rare template errors when the silence helper contained non-JSON or was empty.
- Mobile app notify service slugification handles punctuation/apostrophes reliably.
- Update loop now cleanly exits on `end` and won't echo redundant updates.

---

## [0.2.1] - 2025-09-29
- **Exclude Zones**: list of zones that always suppress notifications, even if also included.
- MQTT trigger filters to `type: new`; updates are handled inside an internal loop.
- Quality check prefers the best of `top_score` or `score`.
- iOS live view toggle moved under Notification Customization; falls back to thumbnail when no external URL.
- Optional cooldown `input_datetime` for cross-update throttling; timestamp written once per notification.
- Expanded debug logging.

## [0.2.0] - 2025-09-28
- Zone-based filtering (includes/excludes with wildcards), match type (`entered`/`current`/`either`), and logic (`any`/`all`).
- Multi-camera support in a single automation; `mode: parallel (max 25)`.
- Optional LLMVision integration (leave Provider blank to disable).
- Signal quality filters (`min_score`, `require_clip`, `require_not_false_positive`).
- Auto-detection of HA base URLs; optional explicit Frigate UI URL.
- iOS live view uses signed clip URLs when enabled.

---

Changes prior to 0.2.0 are available in the git history of the original blueprint by [@zacharyd3](https://github.com/zacharyd3/Frigate-Vision).
