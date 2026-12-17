---
layout: default
title: "Forkcast — Privacy Policy"
description: "What information Forkcast handles, where it goes, and what choices you have."
---

[← Forkcast](/forkcast/)

# Privacy Policy

**Forkcast** · Last updated: 2026-12-17

This privacy policy explains what information Forkcast handles, where it goes,
and what choices you have. Forkcast is published by **Jasmine Studios**.

If anything below is unclear, please contact us at [support@jasminestudios.net](mailto:support@jasminestudios.net).

---

## TL;DR

* There are no accounts, no sign-ins and no ads.
* Your meals, meal photos, weights, saved foods, profile and goals live **on your device** and, if you use iCloud, in **your own iCloud account**. Jasmine Studios runs no server for Forkcast and never receives them.
* Meal photos are recognized by **Apple Intelligence** — on your device, or on Apple's **Private Cloud Compute**.
* **Your own API key is optional.** If you add a Claude (Anthropic) or OpenAI key, the meal photos you ask Forkcast to recognize go **directly from your device** to that provider.
* **Apple Health is optional.** Forkcast reads and saves only the data types you allow.
* When you scan a barcode, only the **barcode number** is sent to Open Food Facts.
* The **app** contains **no** analytics, advertising, crash-reporting or tracking SDK. (Our website uses basic Google Analytics — see "Website analytics" below.)
* We do not sell, share, or resell anything.

---

## 1. Your diary on your device and in iCloud

Your meals (foods, amounts, calories, protein, carbs, fat, fiber, sugar,
sodium, notes and meal photos), weights, saved foods, and your profile and goals (sex, birth year,
height, weight, activity level, daily goal and goal weight) are stored **in
the app's private storage on your device**.

If you are signed in to iCloud and iCloud is on for Forkcast, this data is
also kept in **your own private iCloud database** (CloudKit), so it stays in
step across your devices. It is stored in your iCloud account under Apple's
terms; Jasmine Studios cannot read it. You can turn iCloud off for Forkcast in
iPhone Settings › your name › iCloud.

Your settings (such as units and the food recognition choice) are stored on
your device only.

The camera and your photo library are used only when you take or choose a
photo of a meal or a nutrition label.

---

## 2. Recognizing food

| How food is recognized | Where your data goes |
|---|---|
| **Apple Intelligence — on-device** | Stays on your device. |
| **Apple Intelligence — Private Cloud Compute** (on supported devices) | The meal photo is processed on Apple's servers. Apple states that Private Cloud Compute uses this data only to fulfil the request, does not store it, and does not make it accessible to Apple or to us. [About Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) |
| **Claude (Anthropic)** with your own API key | The meal photo is sent **directly from your device** to Anthropic. Anthropic's privacy policy applies. |
| **OpenAI** with your own API key | The meal photo is sent **directly from your device** to OpenAI, with a request not to store it. OpenAI's privacy policy applies. |

With your own key, Forkcast sends the meal photo (resized) and your app
language, and nothing else about you. It is sent only when you ask Forkcast to
recognize a photo. If Apple Intelligence is available, it is used unless you
turn on **Always Use My Key**.

Meals you **describe in words** are estimated by Apple Intelligence on your
device, or matched against the built-in food database. They are not sent to
Anthropic or OpenAI.

**Nutrition labels** are read on your device (Apple's Vision framework). The
photo and its text are not sent anywhere.

Your API key is stored only in this iPhone's Keychain. It isn't synced to
iCloud and is never sent to us — only to the provider it belongs to. Usage is
billed to your account by that provider.

Provider policies:
[Anthropic](https://www.anthropic.com/legal/privacy) ·
[OpenAI](https://openai.com/policies/privacy-policy)

---

## 3. Apple Health (optional)

If you turn on Apple Health in Settings and allow access, Forkcast:

* **saves** each meal's calories, protein, carbs, fat, fiber, sugar and sodium, and the weights you log;
* **reads** your weight, your workouts and their active energy, to show them in Diary and Progress.

Forkcast reads and saves only the types you allow, and you can change this at
any time in the Health app. Health data is never used for advertising or
marketing, and is not shared with anyone. It is not sent to Anthropic or
OpenAI.

---

## 4. Barcode lookup

When you scan a barcode, Forkcast sends **only the barcode number** to
[Open Food Facts](https://world.openfoodfacts.org) to find the product's
nutrition values. Nothing else about you or your diary is sent, beyond what
any web request includes (such as your IP address). The [Open Food Facts
privacy policy](https://world.openfoodfacts.org/privacy) applies to those requests.

---

## 5. Widgets

Forkcast's widgets show a short summary for today — calories eaten and the
goal, protein, carbs and fat, and your logging streak. The app writes this
summary to a shared container on your device (an App Group) that only Forkcast
and its widgets can read. It does not leave your device.

---

## 6. Website analytics

Our website (**jasminestudios.net/forkcast**) uses **Google Analytics** to
measure basic, aggregate visit statistics (page views, approximate region,
referrer). This applies to the website only — **not** to the app — and is
subject to [Google's privacy policy](https://policies.google.com/privacy). You
can block it with any content blocker or by opting out of analytics cookies.

---

## What we don't do

* No accounts, sign-ups or sign-ins.
* No collection of your name, email, phone number, contacts or location.
* No tracking across other apps or websites, and no advertising.
* No selling, renting or sharing of your data.

---

## Children's privacy

Forkcast does not knowingly collect personal information from anyone,
including children.

---

## Your choices

* **Keep recognition on Apple Intelligence** — don't add a key, or remove it in Settings › Food Recognition › Remove Key.
* **Stop Apple Health** — turn it off in Settings › Apple Health, or change access in the Health app. Data already saved to Health stays there.
* **Stop iCloud sync** — iPhone Settings › your name › iCloud.
* **Export your data** — Settings › Export Data saves your meals and weights as CSV files.
* **Delete your data** — Settings › Delete All Data deletes all meals, weights, saved foods and your goals from this iPhone, and from your other devices if iCloud sync is on. Data already saved to Apple Health stays there.
* **Remove the app** — deleting Forkcast removes its data from your device. Data in your iCloud account can be removed in iPhone Settings › your name › iCloud › Manage Account Storage.

---

## Changes to this policy

If we make material changes, we will update the "Last updated" date above and,
when significant, mention it in the app's release notes.

---

## Contact

Jasmine Studios
Email: [support@jasminestudios.net](mailto:support@jasminestudios.net)
