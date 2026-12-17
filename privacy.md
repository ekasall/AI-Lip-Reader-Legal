---
title: Privacy Policy — AI Lip Reader
permalink: /privacy/
---

# Privacy Policy

**Last updated: December 17, 2026**

AI Lip Reader ("we", "our", or "the app") is operated by Kirpi Entertainment. This policy explains what data the app collects, why, who it is shared with, and the choices you have.

## Summary

- You don't create an account. The app makes an anonymous ID for you automatically; we never ask for your name, email or phone number.
- When you read a video, the **sound is removed on your phone** and only the picture is uploaded. The video is **deleted right after it has been read**.
- The app finds the speaker's face only to cut out the mouth area. **Faces are never identified, recognized or stored.**
- OpenAI receives **only the text guesses** (and translations you ask for), never the video.
- There are **no ads, no tracking and no analytics** in the app.
- You can delete everything at any time in **Settings → Delete All My Data**.

## Information We Collect

### Your anonymous ID
When you first read a video, the app signs you in anonymously with Google Firebase Authentication. This creates a random ID that is used only to keep your readings separate from other people's and to count your free video. It is not linked to your name, email, phone number or Apple ID.

### Videos you choose or record
When you start a lip reading:
1. On your phone, the app removes the audio track and re-encodes the video to at most 720p.
2. The silent video is uploaded to Google Firebase Storage.
3. Our lip-reading service on Google Cloud reads it. It locates the face in each frame only to crop the mouth area, which an AI model turns into likely sentences. No face template or face data is kept, and faces are never used to identify anyone.
4. The video is **deleted from our servers as soon as it has been read**, whether reading succeeded or not.

Only upload videos you have the right to use (see our [Terms of Use](../terms/)).

### Your readings
For each video we store the result: the likely sentences with a confidence level, the model's raw guesses, the video's length, the date, and the status (for example "done" or "failed"). If you turn on **Translate Readings**, translations into your chosen language are stored with the reading. Readings are kept until you delete them.

### Usage limits
We store how many free videos you have used and count your readings per day to apply the fair-use limit for subscribers.

### Subscriptions
Purchases are handled by Apple. We use RevenueCat to check whether your anonymous ID has an active subscription. We never see your payment details.

### App integrity
We use Firebase App Check, which asks Apple's App Attest service to confirm requests come from the genuine app on a real device. This doesn't identify you.

### Data kept only on your device
A small preview image of each video, your language and translation settings, and whether you have given permission for AI processing are stored only on your phone and are never sent to us.

### Notifications
If you allow notifications, iOS may give the app a push token. We do not currently store it. If we start sending "your reading is ready" notifications, the token will be stored with your anonymous ID only for that purpose, and this policy will be updated.

### Support emails
If you email us (for example with "Report a Problem With This Result"), we receive your email address and what you write, plus the reading's ID if you include it. We use this only to answer you.

### Technical logs
Our servers keep short technical logs (for example your anonymous ID, the reading's ID, processing times and errors), without videos or transcripts, for up to 30 days to fix problems and prevent abuse.

## Third-Party Services

### Google Firebase and Google Cloud
We use Firebase Authentication, Cloud Firestore, Cloud Storage, Cloud Functions, App Check and Google Cloud Run (operated by Google LLC) to run the app and the lip-reading service. Data is stored and processed in the United States. Google's privacy policy: https://policies.google.com/privacy

### OpenAI
We send the lip-reading model's text guesses to the OpenAI API to choose the most sensible sentences, and the finished sentences when you ask for a translation. **No video, image or audio is sent to OpenAI.** Under OpenAI's API terms, this data is not used to train their models. OpenAI may keep it for up to 30 days to monitor for abuse, then deletes it. OpenAI's privacy policy: https://openai.com/policies/privacy-policy

### RevenueCat
RevenueCat checks and manages in-app subscriptions. It receives your anonymous ID, device information and your purchase history. RevenueCat's privacy policy: https://www.revenuecat.com/privacy

### Apple
Purchases, subscriptions and App Attest are handled by Apple under Apple's privacy policy: https://www.apple.com/legal/privacy

## How Long We Keep Data

- **Videos:** deleted right after they have been read.
- **Readings and translations:** until you delete them, or until you delete all your data.
- **Free-video count and anonymous ID:** until you delete all your data.
- **Technical logs:** up to 30 days.
- **OpenAI:** up to 30 days (see above).

## Deleting Your Data

- **One reading:** swipe left on it, long-press it, or open it and tap the trash icon.
- **Everything:** **Settings → Delete All My Data** permanently deletes your readings, translations, any video still on our servers, your free-video count and your anonymous ID. Subscriptions stay linked to your Apple ID; tap **Restore Purchases** afterwards to get them back.
- **Withdraw permission:** turn off **Settings → AI Processing**. No new videos are uploaded until you turn it on again.

You can also ask us to delete your data by emailing support@kirpientertainment.com.

## Your Rights

Depending on where you live (for example under the GDPR in Europe or the CCPA in California), you may have the right to access, correct, delete or export your personal data, and to object to or restrict certain processing. To exercise these rights, use the in-app options above or contact us. Because we don't know who you are, we may ask for your reading IDs (shown in "Report a Problem" emails) to find your data. We do not sell or share your personal information for advertising.

## Children's Privacy

The app is not directed at children under 13, and we do not knowingly collect personal information from children under 13. If you believe a child has used the app, contact us and we will delete the data.

## Security

Data is sent over encrypted connections and stored with Google, protected by access rules so that only your anonymous ID can read or delete your readings. Our lip-reading service can only be called by our own backend.

## Changes to This Policy

We may update this policy from time to time. Changes will be posted on this page with an updated date.

## Contact

Questions about this policy: support@kirpientertainment.com
