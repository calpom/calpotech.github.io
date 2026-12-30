# Data Usage and Privacy

**Effective date:** December 29, 2026, for Envision 3.8 and later.

Envision is a vision board app. It's made to be a quiet, private place for your hopes and plans, and we've built it so they stay yours. This page explains, in plain words, what happens to what you put in the app.

## The short version

- **No ads, and no analytics.** Envision has no advertising and no tracking. There are no analytics tools in the app, and we don't measure how you use it.
- **If you don't use AI, we don't collect your data.** We have no accounts, and we can't see your boards. The app only asks our server whether AI is available. That says nothing about who you are, only which kind of use it would be (free board, code, test purchase or neither). If you allow AI, an optional part of Envision, some of what you write is sent out to answer you. See "AI" below.
- **Your boards live on your device and in your own iCloud.** If you use iCloud, Apple keeps a private copy so your boards can appear on your other devices. Only you can see that copy.
- **Photo search uses Unsplash.** When you search for photos, the words you type are sent to Unsplash to find them.

## What you put in the app

Your boards, board names, the words you write, photos, affirmations, goals and steps, target dates, life areas, proof photos, voice notes, and your visualization streak are all stored on your device.

**iCloud.** If you're signed in to iCloud, Envision keeps a copy of all of this in the private iCloud database that belongs to your Apple ID. That's how your boards back up and appear on your iPhone and iPad. Apple stores this copy for you under Apple's own privacy policy. It isn't shared with us, and we can't open it. You can turn iCloud off for Envision at any time in the Settings app.

**A copy of your own.** In the menu you can save a copy of all your boards as a file. That file goes wherever you choose to keep it, and nowhere else.

**Deleting.** When you delete a board, it's removed from your device and from your iCloud, and from your other devices as they sync. "Delete all boards" in the menu removes everything at once. Deleting the app removes what's on that device; your iCloud copy stays until you delete your boards in the app, or remove Envision's data in your iCloud settings.

## Photo search (Unsplash)

Envision finds photos through Unsplash, a free photo library (unsplash.com). When you search, the words you type are sent to Unsplash's service, along with a key that identifies the Envision app (not you). As with any website, Unsplash also receives your device's internet address when photos load. When you use a photo, Envision tells Unsplash that the photo was downloaded, which Unsplash asks every app to do so photographers get credit.

Every photo from Unsplash is credited to its photographer and to Unsplash. Unsplash's handling of these requests is covered by the Unsplash privacy policy: https://unsplash.com/privacy

Photos you pick from your own photo library stay on your device and in your iCloud copy. They're never sent to Unsplash, to us or to the AI.

## AI (optional, off until you allow it)

Envision can use AI to build a board from your own words, suggest affirmations for your photos, suggest small steps for a goal, and find photos like one you picked. The AI is made by Anthropic, a separate company, so what it needs is sent there. It can get things wrong, so check what it gives you. It's for people 18 and over. Nothing below is sent until the app asks and you tap Allow. It asks when you use one of these. You can turn it off any time in menu → use ai, and then nothing more is sent.

**What Anthropic receives.** What you write, as far as your request needs it: your description, the words under your board, affirmations, goals and steps. And photos from the photo search, so the AI can choose between them. Your own photos, your recordings, your board names, your name and your email are never sent. If you type your name or anything else about yourself, that is sent as part of your words. When you ask for affirmations, the app's language goes too. Requests go when you ask for something; if you built the free board and the app couldn't confirm you kept it, it sends that confirmation again by itself later.

**How long Anthropic keeps it.** Anthropic processes these requests for us under its commercial terms. It normally deletes them within 30 days. It can keep them longer if the law requires it, or if they are flagged for breaking its usage policy: up to 2 years for the request and up to 7 years for the safety scores. By default Anthropic doesn't train its models on them. See [how long Anthropic keeps data](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data).

**The Envision server.** Requests go through our own server, which runs on Cloudflare. It checks that they come from the real app, searches Unsplash for photos, and passes your request on. It never stores or logs what you write or the AI's answers. When it searches Unsplash, it sends search words the AI chose, and nothing about who you are. With each request it also receives the following, which Anthropic doesn't get:

- **Apple's signed proof of your purchase,** if you have Premium. The proof isn't kept. Under a scrambled version of the purchase's number, the server keeps how many requests you made, by day and month, and what they cost us. This is deleted after 100 days without a request.
- **Your code,** if your Premium comes from one. It's sent instead of Apple's proof, with a random number the app makes for you. The code isn't kept. The same counts are kept under a scrambled version of the random number, for the same time.
- **A key made by your iPhone or iPad** (Apple's App Attest), which shows that this is the real app. The server keeps its public half and a counter under a scrambled name, and deletes them after 400 days without a request.
- **If you use the free AI board,** (sent when you build it and again when you keep it) a random number the app makes for you and keeps in your device's Keychain, where it stays even if you delete the app. The number isn't kept on the server. Under a scrambled version of it, the server keeps that this device used its free board, how many times it asked, by day, and what that cost us. Because the free board is once per device, this is kept for good. It says nothing about who you are.
- **Your time zone,** so limits start again at your midnight. It isn't kept.

Like any website, the server is reached from your internet address. Cloudflare uses it to deliver the request and to limit abuse, and tells the server which country or region you're connecting from, so it can check that AI is offered there. We store neither. The server also adds up what all requests together cost each month. Nothing in that total says who you are or what you wrote.

We use all this only to answer you, keep to the limits and stop misuse. We don't sell it, use it for advertising or combine it with anything else. What the server keeps has no name or email on it, so we can't look yours up. It's deleted by itself, as described above, except the free board's record, which stays.

## Reminders

Dream reminders and daily reminders are scheduled on your device by iOS. They aren't sent anywhere. You can turn notifications off in the Settings app at any time.

## Voice notes

If you record an affirmation in your own voice, Envision asks to use the microphone, only when you tap record. The recording is saved on your device, and in your private iCloud copy if you use iCloud. It's never sent to us or to anyone else.

## Saving to Photos

If you save a photo or your board to your photo library, Envision asks for permission to add photos. It can only add photos; it can't read your library.

## Purchases

Envision Premium is bought through Apple. Apple handles the payment. We never see your name, email address or payment details. The app checks with Apple whether Premium is active. If you use AI with Premium, Apple's signed proof of your purchase, or your code, also goes to our server, as described above.

## Children

Envision is suitable for all ages, except its AI, which is only for people 18 and over. Without AI, Envision doesn't collect personal information from anyone, including children.

## Changes to this policy

If we change this policy, we'll update this page and its effective date. If a change affects what happens to your data, we'll say so in the app's release notes.

## Contact

Questions about privacy, or anything else? Email calpotech@gmail.com. A real person reads every message.
