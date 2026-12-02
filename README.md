# Frigate Home Assistant AI Notification Blueprint
---
<sup>Rewritten and improved version of the original by [@zacharyd3](https://github.com/zacharyd3/Frigate-Vision).</sup>

**Frigate AI Notification** is a clean, low-noise blueprint for smart multi-camera alerts powered by **Frigate** and (optionally) **LLMVision**. It focuses on fast, relevant notifications with the right links and the right amount of detail - no spam.

---

## Import the Blueprint

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fsam2kb%2Ffrigate-ai-notification-blueprint%2Fblob%2Fmain%2Ffrigate-ai-notification.yaml)

---

## ✨ Highlights

- **Multi-camera**: monitor one or many Frigate cameras from a single automation.
- **Multi-device notifications**: send to any number of mobile devices.
- **Telegram (optional)**: mirror every alert to one or more Telegram chats as a photo with a caption and inline link buttons, alongside (or instead of) the Companion app.
- **iOS-optimized playback**: uses **HLS (.m3u8)** for live/clip viewing on iOS when enabled.
- **Action buttons**:
  - **View Clip** opens the event clip
  - **View Live** deep-links to the camera in HA
  - **Open Frigate** jumps to Frigate's review page
  - **Silence** mute per-camera for X minutes, or globally if you don't set a table
- **Per-camera silence** (optional, recommended): provide an `input_text` helper to store a tiny JSON map of `{camera_slug: muted_until_epoch}`.
- **Thoughtful update loop**: sends updates on meaningful changes (new snapshot, sub-label change, clip becomes ready) - not for every tiny motion.
- **Additional conditions** (optional): gate new events with any Home Assistant condition, e.g. only notify when nobody is home.
- **Zone filtering** with wildcards:
  - Include / Exclude lists
  - Match by **entered**, **current**, or **either**
  - Require **any** or **all** zones to match
- **Noise controls**:
  - Minimum detection score
  - Require “clip ready” (optional)
  - Ignore likely false positives (optional)
- **LLMVision summaries (optional)**: short, readable descriptions of what happened.
- **Auto URL detection**: uses your HA **internal/external URL** if set; you can override the **Frigate UI URL**.
- **Friendly titles & camera names**: quick options to expand “Cam → Camera” or append “Camera”.
- **Debug mode**: safe, verbose logging to validate logic while you fine-tune.

---

## ✅ Requirements

- **Frigate** set up with MQTT events
- **Home Assistant 2024.6+**
- **Home Assistant Companion App** on your phone (for rich notifications), **or** a configured Telegram bot

**Optional:**
- **LLMVision** provider (leave blank to disable AI entirely)
- **Telegram bot** (optional): the [Telegram bot integration](https://www.home-assistant.io/integrations/telegram_bot/) set up via the UI. Requires **HA 2025.11+**, which is when per-chat notify entities were added.
- **Input helpers** create in the same automation edit screen:
  - `input_datetime` for a **global cooldown** (optional, NOT recommended)
  - `input_text` for the **per-camera silence table** (optional, recommended)
  - `input_boolean` as a simple **LLM “busy” gate** when several cameras run in parallel (optional)
- **Camera name override map** (optional): JSON map to align HA camera entity ids with Frigate camera names.
- **Require zones on initial send** (optional): skip the first notification until zones are populated.

---

## 🚀 Quick Start

1. **Import** the blueprint and **create an automation** from it.  
2. **Pick your cameras** and **notification devices**.  
   (Optional) Pick **Telegram Chats** - see [Telegram](#-telegram). You can leave **Mobile Devices** empty to send only to Telegram.  
3. (Optional) Add **Additional Conditions** - see [Additional Conditions](#-additional-conditions).  
4. (Optional) Add **Camera name override map** if your HA camera entity ids do not match Frigate camera names.  
5. (Optional) Turn on **Require zones on initial send** if you want to avoid early notifications before zones populate.  
6. (Optional) Turn on **iOS Notification** if you send to iPhones/iPads - this enables the HLS stream path.  
7. (Optional) Add **zones** to include/exclude and set match type/logic.  
8. (Optional) Enable **LLMVision** by selecting a provider/model.
9. (Optional) Add **AI Description Log Helper**: select an `input_text` to persist LLM-generated descriptions for a scrollable log page on any dashboard.
10. (Optional) Add **Global cooldown** helper: choose an `input_datetime` so back-to-back alerts are throttled.
11. (Recommended) Add **Per-camera silence table** helper: select an `input_text`. The blueprint initializes it automatically.
12. **Save** and test.

---

## 📲 How the Notification Behaves

Every send uses the same tag: `{{ id }}` - the Frigate event id. On both Android and iOS the HA app treats a repeated tag as a replacement of the existing notification rather than a new one. We also set `alert_once: true`, so the updated notification won't ping/vibrate again.

The update loop only fires on meaningful changes (clip becomes ready, sub-label changes, zones list changes, or a truly new snapshot). It's not sending on every MQTT tick.

- **Initial alert** on new Frigate event if it passes your filters.
- **Update alerts** on important changes:
  - Clip becomes ready
  - Sub-label recognition changes
  - Zone match list changes - entered/current
  - New snapshot timestamp
- **End alert** when the event finishes (optional, depending on your filters).

**Buttons you'll see:**
- **View Clip** → opens the Frigate clip or HLS on iOS if enabled
- **View Live** → deep-links to the camera entity in HA
- **Open Frigate** → opens `/review?camera=...&id=...`
- **Silence** → mutes **just this camera** for X minutes (type a number);  
  if you *didn't* provide a silence table, it falls back to **global mute** (temporarily turns off this whole automation - all cameras!).

---

## 📨 Telegram

Set up the [Telegram bot integration](https://www.home-assistant.io/integrations/telegram_bot/) through
the UI first. It creates one **notify entity per authorized chat**, named like
`notify.telegram_bot_<bot_id>_<chat_id>`. Pick one or more of those in **Telegram Chats** and they receive
the same four alerts (initial, update, end, LLM summary) as your mobile devices.

Leave **Mobile Devices** empty if you want Telegram to be the *only* destination.

**What Telegram gets:** a real photo message via `telegram_bot.send_photo` - the Frigate snapshot, with
the title and message as the caption, plus an inline keyboard:

```
[ View Clip ]      [ Open Frigate ]
[ Home Assistant ]
[ Silence 30m ] [ 3h ] [ 12h ]
```

The **Home Assistant** button opens your **Event Summary Dashboard** if you've set one, otherwise the HA
root - the companion app's "View Live" uses an `entityId:` deeplink that only works inside the app, so a
plain web URL is used here instead.

### 🔕 The Silence buttons

Tapping **Silence 30m / 3h / 12h** mutes *that camera* for the chosen duration, writing to the same
per-camera silence table the Companion app's Silence action uses - so muting from Telegram also silences
your phone, and vice versa.

These are **callback** buttons rather than links, so unlike the URL buttons above they have **no HTTPS
requirement** and work on any setup. They only appear if you've configured a **Per-camera silence table**,
since without one there's nowhere to record the mute.

> **Multiple automations from this blueprint:** `telegram_callback` is a global event bus event, so every
> automation created from this blueprint sees every button press. Each one only acts when the camera in
> the callback is one of *its own* selected cameras - otherwise it ignores the press and leaves the reply
> to the automation that owns that camera.

**What it doesn't get:** the **Silence** button and per-camera card collapsing. Those rely on
Companion-app notification actions and tags, which have no Telegram equivalent.

### Options

Under **Telegram Options**:

- **Caption Format** - `plain_text` (default) sends the caption as-is. `html` renders the title in bold
  and escapes `& < >` for you, so camera names and AI summaries are safe either way.
- **Send Silently** - sets `disable_notification`, delivering without a sound. Useful when Telegram is a
  secondary/log channel and your phone already alerts via the Companion app.

> **Telegram's markdown modes are deliberately not offered.** MarkdownV2 reserves 16 characters -
> including `.` - and rejects the *entire message* if any appear unescaped, so an ordinary sentence like
> `Person detected by Yard.` fails outright with
> `Can't parse entities: character '.' is reserved`. Use `html` if you want formatting; it needs only
> three characters escaped, which the blueprint does for you. If your automation was created earlier and
> still has a markdown mode saved, it is now coerced to `plain_text` automatically.

### ⚠️ URLs: what you get depends on how HA is reachable

The photo and the links resolve **independently**, because they're fetched by different parties.

**The photo** is downloaded by *Home Assistant itself*, which then uploads the bytes to Telegram -
Telegram never touches your URL. So it only needs an address HA can reach. The blueprint uses, in order:
your internal URL → your external URL → `http://127.0.0.1:8123` as a last resort. That last fallback means
**the photo sends even if you've configured no URLs at all**. (If HA runs on a non-default port, set
**Base URL** so the fallback isn't needed.)

**The links** are tapped by *you*, so loopback is useless and relative paths can't work. Here the blueprint
uses your external URL → internal URL, and if neither is set it emits **no links at all** rather than
shipping a broken relative path.

Then, for whatever link URL it ended up with:

| Your HA URL | Photo | View Clip / Open Frigate |
|---|---|---|
| `https://...` (e.g. Nabu Casa) | ✅ | ✅ real inline buttons |
| `http://192.168.1.5:8123` | ✅ | ✅ plain-text links in the caption (still tappable) |
| nothing configured | ✅ via loopback | ❌ omitted |

Why the middle row isn't buttons: Home Assistant only renders an inline button as a link when the URL
starts with **`https://`** - a hard check in
[`_make_row_inline_keyboard`](https://github.com/home-assistant/core/blob/dev/homeassistant/components/telegram_bot/bot.py).
An `http://` value would become a dead button that does nothing, so the blueprint drops it to a plain
caption line instead; Telegram auto-links bare URLs, so you lose the button, not the link.

**To get real buttons**, set an HTTPS external URL (Settings → System → Network, or the **Base URL** input).

> **Note on noise:** Telegram has no concept of notification tags, so the update loop can't quietly
> replace an earlier message the way it does on your phone - each update arrives as a separate message.
> If a busy camera makes the chat noisy, raise **Minimum detection score**, enable **Require clip ready**,
> or turn on **Send Silently**.

All your existing filters still apply first - zones, labels, score, silence, and cooldowns are evaluated
before anything is sent, so Telegram only ever sees alerts that passed the same gates.

---

## 🎛️ Zones & Labels

- **Include list** supports `*` and `?`, blank = include all.
- **Exclude list**: use to carve out small “privacy” areas inside larger includes. If an event matches both an include and an exclude, the **exclude overrides** and the notification for that step is suppressed.

**Example:** `include=front_yard_*`, `exclude=porch_privacy` → activity in `front_yard_driveway` not blocked; stepping into `porch_privacy` suppresses that tick.

- **Zone Match Type**: which zone list to check from Frigate:
  - `entered` → only `after.entered_zones` (crossings)
  - `current` → only `after.current_zones` (currently inside)
  - `either` → union of entered + current

- **Zone Logic**: when include zones are set, require `any` or `all` of the listed zones to match.  
  - Example: `include=driveway, porch` + `logic=all` → object must be in **both** zones.

---

## 🧩 Additional Conditions

**Additional Conditions** takes any Home Assistant conditions (state, numeric state, time, template, ...).
All of them must pass before a new Frigate event is processed; leave the field empty to always notify.
They are checked once, when the event starts - the update loop of an event that already passed keeps
running even if a condition changes afterwards.

Notification actions (the Companion app's **Silence**) and Telegram button presses are handled
regardless of these conditions, so a muted or ignored camera can always be silenced.

**Example - people only, and only when nobody is home:** create a second automation from this blueprint
with **Labels** = `person` and this condition (a `group` of `person` entities is `not_home` only when
every member is away):

```yaml
- condition: state
  entity_id: group.family
  state: not_home
```

Give each automation its own **Global cooldown** helper (or none), otherwise they throttle each other.

---

## 🔕 Silence, Cooldowns & Noise Controls

- **Silence button**: per-camera mute for X minutes - requires the optional `input_text` table.
- **Global cooldown**: prevents rapid repeat notifications across the board (optional `input_datetime`).
- **Signal quality filters**:
  - **Minimum score** (default 0.6)
  - **Require clip ready**
  - **Ignore likely false positives**

---

## 🧠 LLMVision (Optional)

Enable the provider/model to get a **short, readable summary** of what happened.  
You can tweak:
- Number of frames analyzed
- Target width token/size trade-off
- Max tokens & temperature
- Whether to expose images for richer notifications

Leave the **Provider** blank to turn AI off.

### 📝 AI Description Log

When you configure the **AI Description Log Helper** (`input_text`) under LLMVision Tweaks, every LLM-generated summary is persisted to the helper — even after the notification is dismissed.

Each entry is prepended with a timestamp, camera name, and label:

```
[2026-07-16 01:43] Back Yard Camera — person: Person walking across driveway
A person was observed walking across the driveway carrying a package toward the front door.
---
[2026-07-16 01:35] Front Door — package: Delivery driver drops off package
A delivery driver in a blue uniform approached the front door and placed a package on the doorstep.
---
```

To display it, add a **Markdown card** to any dashboard pointing at the helper:

```yaml
type: markdown
content: "{{ states('input_text.frigate_ai_log') }}"
```

---

## 🔗 Links the Blueprint Builds for You

- `clip_url` - the event MP4 or HLS for iOS if toggled
- `clip_url_signed` - signed clip used on iOS when available
- `snapshot_url` / `thumbnail_url` - still images
- `frigate_review_url` - jumps to Frigate's review UI
- `live_deeplink` - opens your camera entity in HA

All URLs are auto-derived from your HA internal/external URL when possible. You can override the **Frigate UI URL** if it lives elsewhere (e.g., different host/port).

---

## 📜 Changelog

See **[CHANGELOG.md](./CHANGELOG.md)** for what's new.
