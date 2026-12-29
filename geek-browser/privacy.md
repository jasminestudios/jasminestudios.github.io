# Privacy Policy

**Geek Browser** · Last updated: 2026-12-29

This privacy policy explains what information Geek Browser handles, where it
goes, and what choices you have. Geek Browser is published by **Jasmine Studios**.

If anything below is unclear, please contact us at [support@jasminestudios.net](mailto:support@jasminestudios.net).

---

## TL;DR

* Geek Browser has **no account** and **no server of ours**. We never see your browsing.
* The **app** contains **no** analytics or tracking SDK. (Our marketing website uses basic Google Analytics — see "Website analytics" below.)
* History, bookmarks, tabs and AI's memory files stay **on your iPad**. Settings can sync through **your own iCloud account** if you turn that on.
* AI sends **your question, the page you are on (its text and a picture of it) and your AI memory notes** to the AI provider **you** chose: Apple Intelligence on Apple's Private Cloud Compute, or a provider whose API key you added. To do a task it can also **read your open tabs and search your browsing history**.
* **The app asks first.** Nothing goes to an AI provider until you have allowed that provider by name, and you can take it back.
* **Passwords are never sent to any AI provider.** Sign-in happens in the page with iCloud Keychain; AI stops at sign-in pages and hands you the tab.
* We do not sell, share, or resell anything.

---

## What information Geek Browser handles

### 1. Browsing data you create

History, bookmarks, open tabs, settings, per-site settings, saved commands
and key bindings are stored on your device. If you turn on iCloud sync, your
settings (or only the per-site ones, as you choose) sync through your own
iCloud account; Jasmine Studios has no access to it. Bookmarks, history and
open tabs stay on each device.

As you type in the address bar, what you type is sent to the search engine
you chose (Google or DuckDuckGo) for its suggestions. You can turn this off
in Settings › Search with "Show web search results".

Websites you visit see what any browser tells them (your IP address, the
user agent, cookies they set). Geek Browser ships a content blocker, on by
default, that removes common ad and tracker requests; you can turn it off
per site (`:adblock off`, or the ··· menu) or globally in Settings › Privacy.

The app counts how you use its features to show you in Settings › About.
Those counts stay on the iPad and are never sent.

### 2. AI (optional, only when you ask)

Nothing is sent until you ask AI something or give it a task. Before the
first time a provider is used, the app names it, lists what it will be sent,
and asks. The request contains:

* your question or instruction,
* the text and structure of the page you are on (and of the ✦ working tab while a task runs),
* a picture of that page, for models that see images,
* your standing preferences and the notes for the current site from the memory files (the daily log is **not** included).

To do a task, AI can also:

* read your open tabs: their titles, addresses and text,
* search your browsing history on the device; what it finds becomes part of the request.

You can turn off sending the page's text or its picture with each question in
Settings › AI › Advanced. During a task AI can still read the page.

**Who receives it.** The provider you chose in Settings › AI:

* **Apple Intelligence** — no key and no account. Requests are processed on Apple's Private Cloud Compute under [Apple's privacy terms](https://www.apple.com/legal/privacy/). Requires iPadOS 27 on a device with Apple Intelligence.
* **Claude (Anthropic), OpenAI, Gemini (Google) or DeepSeek** — with **your own API key**, sent directly from the app to that provider under their privacy terms. Your key is kept in the device Keychain and is not synced to iCloud.
* **A chat website**, if you set AI to open in the browser — your question, and any page text that goes with it, is entered on that site, under its own privacy terms.

Other providers can step in, and the app asks about each of them too:

* **Fallback provider** — if the first provider cannot finish a task, the one set in Settings › AI › Advanced continues it, with what the task has read so far. With Apple Intelligence and no fallback set, the first provider you saved a key for stands by.
* **Screenshots** — if your main model cannot see images, a screenshot may go to another model (Apple Intelligence, or a provider you have a key for) to be described in words. Only the picture is sent to it, not your question. Choose the model, or none, in Settings › AI › Advanced.
* **Memory notes** — if you let AI tidy its memory notes, Apple Intelligence does that on Private Cloud Compute.

Jasmine Studios is not in the path of any of these requests and never
receives them.

In Guard mode, AI asks before a consequential action: leaving the site,
submitting a form, purchasing, posting, opening tabs or saving a command.
It does not ask if you chose Full access. AI never receives passwords or
passkeys.

Memory files are plain markdown in the app's Documents folder on the
device. You can open, edit, or delete them at any time.

### 3. Site packs and extensions

Site packs and extensions give a website its own keys and features. The app
downloads the list of packs, the packs you use and updates from our website
(jasminestudios.net). These are ordinary file downloads: they carry no
account, no identifier and not the address of the page you are on. Our
website's host sees your IP address, as any website does. Packs and
extensions contain no JavaScript, and the app checks the signature of
everything it downloads this way. They work on the page on your device.

### 4. Website analytics

Our marketing website (**jasminestudios.net/geek-browser**) uses **Google
Analytics** to measure basic, aggregate visit statistics (page views,
approximate region, referrer). This applies to the website only — **not**
to the app — and is subject to
[Google's privacy policy](https://policies.google.com/privacy). You can
block it with any content blocker or by opting out of analytics cookies.

---

## What we do not do

* We do not have user accounts, sign-ups, or sign-ins.
* We do not collect your name, email, phone number, or contacts.
* We do not see, store, or log your browsing history or the pages you visit.
* We do not track you across other apps or websites.
* We do not sell, rent, or share your data.
* We do not show advertising.
* We do not use any third-party analytics, attribution, or A/B-testing SDK **in the app** (our website uses basic Google Analytics — see §4).

---

## Children's privacy

Geek Browser is rated 17+ because it is an unrestricted web browser. It does
not knowingly collect personal information from anyone, including children.

---

## Your choices

* **Clear browsing data** — Settings › Privacy lets you clear history, cookies and website data.
* **Take back permission for AI** — Settings › Privacy › "Ask again before sending pages to AI". Nothing is sent until you allow it again.
* **Stop using AI** — Simply don't ask it anything, or turn off "Enable AI" in Settings › AI; the browser works fully without it.
* **Remove an API key** — Settings › AI › your provider › Remove.
* **Delete memory files** — Settings › AI › Memory, or delete the files in the app's Documents folder via the Files app.
* **Stop using iCloud sync** — Turn off "Synchronize settings via iCloud" in the app's Settings › iCloud.
* **Remove the app** — Long-press the icon → Delete App. This removes the on-device data. iCloud-stored data remains in your account until you remove it via Settings → Apple ID → iCloud → Manage Storage.

---

## Changes to this policy

If we make material changes, we will update the "Last updated" date at the
top and, when significant, surface a note inside the app on next launch.

---

## Contact

Jasmine Studios · [support@jasminestudios.net](mailto:support@jasminestudios.net)
