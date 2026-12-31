<p align="center"><img src="docs/media/icon.svg" width="92" alt=""></p>

<h1 align="center">Andy</h1>

<h3 align="center">I turned my phone into an AI agent.</h3>

<p align="center">
  Andy lets AI run your Android phone.<br>
  Just ask, and it uses your other apps for you.
</p>

<p align="center">
  <a href="https://github.com/seobi-ai/andy-ai/releases/latest"><img src="docs/media/download-en.png" height="54" alt="Download APK"></a>
</p>

<p align="center"><sub>Free app · No ads · Android 8.0+<br>Needs ChatGPT Plus or Pro, or an API key</sub></p>

<p align="center">English · <a href="docs/README.ko.md">한국어</a> · <a href="docs/README.ja.md">日本語</a> · <a href="docs/README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="https://youtu.be/qUDGVF0Kaw8">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="docs/media/hero-en-tall-still.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/hero-en-still.webp">
      <source media="(max-width: 600px)" srcset="docs/media/hero-en-tall.webp">
      <img src="docs/media/hero-en.webp" width="832" alt="Asked to plan a $60 date in Park Slope, Andy opens Muse, ChatGPT and Claude one after another, types a question into each, reads the answers and combines them into one plan.">
    </picture>
  </a>
</p>

<p align="center"><sub>Andy controls three other AI apps, one after another, and combines their answers.<br>Real recording on a Korean phone, trimmed for length. The app is in English too.</sub></p>

<p align="center"><a href="#get-started">How to install</a> · <a href="https://youtu.be/qUDGVF0Kaw8">Full video</a></p>

## What it can do

The goal is <b>a phone run 100% by AI</b>.

### Controls other apps

Just ask. Andy opens the apps on your phone and works the screen itself, including other AI apps, as in the video above. There is no fixed menu, and it remembers the steps that worked. These are things I actually asked it to do.

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/map-en-still.webp"><img src="docs/media/map-en.webp" width="400" alt="Andy searches Google Maps for brunch, skips the sponsored result, opens a 4.8-star place and checks the weekend hours"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/msg-en-still.webp"><img src="docs/media/msg-en.webp" width="400" alt="Andy sends the message in Telegram."></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/chk-en-still.webp"><img src="docs/media/chk-en.webp" width="400" alt="Andy looks through an app for the daily check-in and collects the points."></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/gift-en-still.webp"><img src="docs/media/gift-en.webp" width="400" alt="Andy finds a gift card in a chat and fills in its code on the redeem page, then leaves the last tap to you."></picture>
</p>

<p align="center"><sub>Also real recordings, some in Korean apps. For the gift card, the last tap and the password were mine.</sub></p>

### Built into Andy

- <b>Auto recording</b>: Starts recording when it hears people talking nearby.
- <b>Auto expense log</b>: Logs a payment when the notification arrives (Korean cards and banks for now).
- <b>Schedule catching</b>: Turns booking notifications into calendar events to add.
- <b>Scheduled tasks</b>: Sends you a reminder or a summary at a set time or place.
- <b>Phone functions</b>: Handles alarms, contacts, location and the flashlight directly.

Auto recording, the expense log and schedule catching are off by default. Get consent before recording others.

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/rec-en-still.webp"><img src="docs/media/rec-en.webp" width="400" alt="Andy starts recording when someone speaks and saves the clip. Off by default."></picture>
</p>

## Get started

1. <b>Install the [APK](https://github.com/seobi-ai/andy-ai/releases/latest) (ARM64).</b> If you're asked to scan the app, choose to install without scanning. If the next window has no install button, expand the small arrow or details. If Play Protect still blocks it, turn app scanning off briefly, install Andy, and turn it back on right away.
2. <b>Connect your AI.</b> Sign in to ChatGPT (Plus or Pro), or add an OpenAI or Claude API key.
3. <b>Turn on “Andy screen control”</b> in accessibility settings. If the switch is grayed out, tap it once, then long-press Andy’s icon → App info → ⋮ → <b>Allow restricted settings</b>.

Then try *“Find a good brunch place near me on Google Maps.”*

## Privacy, safety and cost

- <b>Storage</b>: Andy has no server. Chats and recordings are stored on your phone, and I collect no usage data. Google backup, if on, may include chats, some recordings and saved notifications.
- <b>Your AI</b>: To get things done, Andy sends your request and what it reads for it, like the screen, contacts or location, straight to the AI you connected (ChatGPT or Claude). I can’t see any of it. If you let Andy read other apps’ notifications, some may be sent even if you didn’t ask. You can turn that off. <a href="https://andy-ai.app/apk/privacy/">Privacy policy</a> (in Korean)
- <b>Permissions</b>: Only accessibility (to read and tap the screen) and showing notifications are required.
- <b>Approval</b>: Andy asks before payments, transfers and risky deletions, but not before sending messages. <b>Confirm</b> mode asks before all of these.
- <b>Passwords</b>: Andy never enters passwords or verification codes.
- <b>Stop</b>: Touch the screen and Andy pauses.
- <b>Cost</b>: Andy adds no fee. ChatGPT use counts toward your plan. API keys are billed by usage.

## How it works

Your AI picks the right way to do each part of your request, and Andy keeps going until it is done.

- <b>Phone features</b>: Uses your calendar, contacts, alarms and location directly, without opening an app.
- <b>Connected services</b>: Works with services you link, like Notion or Todoist, without opening their apps.
- <b>Screen control</b>: When a job needs an app, Andy reads the screen through accessibility, with a screenshot if needed, then taps and types.
- <b>Memory</b>: Remembers your preferences and the steps that worked.

After setup, it needs no computer or root.

## Copyright

© 2026 Seobi. All rights reserved.<br>The Andy app, logo, character, and the text and videos on this page belong to Seobi. Anyone can install and use the app for free, but you may not modify or redistribute it without permission. Open-source components in the app keep their own licenses. Names and screens of other apps shown in the videos belong to their owners.

---

<sub>I built Andy for myself because I was worried about where my data goes. It is an independent project inspired by OpenClaw and Hermes Agent, not affiliated with any service mentioned here. Questions and bugs: <a href="https://github.com/seobi-ai/andy-ai/issues">Issues</a>. Website: <a href="https://andy-ai.app/en/">andy-ai.app/en</a></sub>
