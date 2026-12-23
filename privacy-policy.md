# KinoKids Privacy Policy

**Last updated:** December 23, 2026

**Developer:** Tanveer Ahmad
**Contact:** qa.ahmadt@gmail.com

KinoKids is a video app for young children. A parent sets it up, chooses which YouTube channels, playlists and videos the child can watch, and sets daily time limits and bedtime. This policy explains what information the app handles, where it is kept, and what leaves the phone.

---

## 1. The short version

- **No account.** You do not sign up, log in, or give us an email address to use KinoKids. A parent can choose to sign in with Google or add their own YouTube API key in the parent area (Section 4g). Both are optional, stay on the phone, and are never sent to us.
- **Child profiles stay on your phone.** The names, age group and settings you enter are stored only on the device.
- **We do not collect or receive any data.** The developer runs no servers that receive information from the app, and we do not use analytics, advertising or crash-reporting tools.
- **Videos come from YouTube.** Some requests go to YouTube and Google, as described in Section 4. This is the only information that leaves the phone.
- **No ads from us.** YouTube may show ads on videos played inside the app. See Section 6.

---

## 2. Information stored on your device

The app saves the following in its private storage on your phone. Other apps cannot read it on a standard Android phone.

| Information | Why it is stored |
|---|---|
| Child profiles: display name, avatar colour, age group (2–4, 5–8 or 9–12) | To show each child's own list and limits |
| Daily time limit, bedtime start and end | To enforce screen-time and bedtime rules |
| Approved channels, playlists and videos, with their titles and thumbnails | The child's playable library |
| Custom playlists | Groups of approved videos chosen by the parent |
| Watch timers and watch history | To track time watched and show the parent a summary |
| Parent PIN | Stored as a salted hash, not as the PIN itself |
| PIN recovery question and answer | The question you choose or write, and your answer stored as a salted hash (not as the answer itself). Used only to let you reset a forgotten PIN on this phone |
| Temporary unlocks and bonus minutes | When a parent allows extra time or unlocks bedtime, a schedule block or a prayer pause for a short while |
| Selected city (for prayer times) | You pick the city from a list in the app. If no city is picked, the app suggests one that matches the time zone set on your phone. The app does not use your phone's location. |
| App settings and language | To remember your choices |
| Cached search results and video details | To make the app faster and reduce requests to YouTube |
| Optional: the parent's Google account email and a short-lived Google access token | Only if the parent signs in with Google in the parent area. Used to send the parent's YouTube searches to Google (Section 4g) |
| Optional: the parent's own YouTube Data API key | Only if the parent adds one in the parent area. Used to send the parent's YouTube searches to Google (Section 4g) |
| Daily YouTube request counters | To keep the app within its daily YouTube limits |
| Count of wrong PIN and recovery answers | To make the app wait after repeated wrong tries |
| Which child's profile is open | To return to the same profile if the app is closed and reopened |

**Child profiles contain only what the parent types in.** We ask for a first name or nickname. You do not need to enter a full name, date of birth or photo.

---

## 3. What we do not collect

KinoKids does not:

- create user accounts, or ask for a phone number or home address
- ask for an email address. If a parent chooses to sign in with Google, the app receives that account's email from Google, shows it in the parent area, and keeps it only on the phone.
- use cameras, microphones, contacts, photos, or your phone's precise location
- use analytics, advertising, or tracking SDKs
- use an advertising ID (this permission is removed from the app)
- collect crash reports or usage statistics sent to the developer
- sell, rent or share personal information with advertisers or data brokers
- show personalised advertising

---

## 4. Information sent over the internet

The app needs an internet connection for some features. These are the only places data leaves your phone.

**a. YouTube Data API (`www.googleapis.com`).** When a parent searches for videos or adds a channel or playlist, the app asks YouTube for the information needed to show it. These requests include the search words you type, the YouTube channel (or its @handle), playlist or video IDs involved, and one credential: the parent's Google access token or the parent's own API key if one is set up (Section 4g), otherwise the app's YouTube API key. The app does not send the child's name, age, profile, or watch history with these requests.

**b. Thumbnail images (`i.ytimg.com`).** Video thumbnails are loaded from YouTube's image servers. Loading an image sends your phone's IP address and basic device and network details to YouTube, as with any web image.

**c. Video playback (`youtube-nocookie.com`).** Videos play in YouTube's official embedded player. When a video plays, YouTube and Google receive technical information needed to deliver it, such as the IP address, device and browser details, and the video watched. Google's handling of this information is governed by Google's privacy policy (see Section 8). The app does not control it.

**d. Public YouTube pages (`www.youtube.com`).** On Android, the app can load some information straight from YouTube's public web pages, without using the YouTube Data API:

- YouTube's public video feed for an approved channel or playlist, to show its latest videos
- YouTube's oEmbed service, to read the title, thumbnail and channel of a video link you paste or share
- YouTube's public feed and oEmbed service, to find the channel behind an @handle link you paste or share. These requests carry the handle
- YouTube's player script, which the embedded player needs

These requests contain only the channel, playlist or video involved, plus the IP address and device details that any web request sends. They do not include the child's name, age, profile or watch history.

**e. Links you share into the app.** On Android, a parent can share a YouTube link from the YouTube app or a browser to KinoKids. The app reads the link on the phone and asks for the parent PIN before adding anything. The link is looked up as described in Sections 4a and 4d.

**f. Other.** The app does not contact any server run by the developer.

**g. Optional parent Google Sign-In or personal API key.** In the parent area, behind the parent gate and PIN, a parent can choose one of two options for YouTube searches:

- **Sign in with Google.** Sign-in is handled by Google on your phone. The app asks for your basic profile, your email address and read-only access to YouTube (`youtube.readonly`). It receives your email address and an access token. It uses the token only to send YouTube Data API requests to `www.googleapis.com` for you. When the app starts, it may ask Google for a fresh token so you stay signed in. It does not read your YouTube history, subscriptions or playlists, and it never posts or changes anything on YouTube.
- **Your own YouTube API key.** A key you create in Google Cloud Console and paste into the app. The app sends it only with YouTube Data API requests to `www.googleapis.com`.

The email address, token and key are stored only on your phone. They are sent only to Google, and never to the developer or any server the developer runs. Signing out, removing the key, or choosing "Delete all data from this phone" deletes them from the phone. Signing out and deleting all data also ask Google to revoke the token (`oauth2.googleapis.com`). Children cannot open these settings.

---

## 5. Children's privacy

KinoKids is designed for children, and we follow the principles of the U.S. Children's Online Privacy Protection Act (COPPA) and Google Play's Families policy.

- We do not knowingly collect personal information from children.
- Information a parent enters about a child (such as a first name) stays on the parent's device and is not sent to us.
- A child cannot create an account, change settings, or open the parent area. Parent areas are protected by a parent gate and a PIN or password. A forgotten PIN can be reset only by answering the parent's recovery question, or by clearing the app's data in Android settings and setting it up again.
- Parents can delete all of the information described in this policy at any time (Section 7).

If you believe a child has provided personal information to us in some other way, contact us using the details at the top of this policy.

---

## 6. Advertising

KinoKids does not show its own advertising. However, **YouTube may show advertisements on videos played through the embedded YouTube player.** These ads come from YouTube and Google, not from the developer, and they are governed by YouTube's and Google's policies. Parents should be aware of this before letting a child watch a video in the app.

---

## 7. Your choices and how to delete data

- **Delete everything in the app:** Open the parent area, go to the privacy and terms section, and choose **"Delete all data from this phone"**. You will be asked to pass the parent gate and confirm. This removes all child profiles, approved sources, timers, history and settings stored on the device. If a parent signed in with Google, it also signs out and asks Google to revoke the app's access, and it deletes any saved API key.
- **Forgot your PIN:** Tap "Forgot PIN?" on the parent gate and answer your recovery question to set a new PIN. If you cannot answer it, clear the app's storage in Android Settings → Apps → KinoKids → Storage, or uninstall and reinstall KinoKids, then set it up again. This erases everything stored in the app. The developer cannot recover your PIN, because nothing is stored on our side.
- **Uninstall:** Removing the app deletes its stored data from the phone.
- **Android device backups:** KinoKids is set not to include its data in Android device backups, so your child's profiles and history are not copied to your Google account backup.
- **YouTube and Google data:** Any data YouTube or Google keeps about your activity is managed in your Google account settings (myaccount.google.com) or through Google's privacy controls.
- **Google sign-in access:** You can also remove KinoKids' access to your Google account at any time under myaccount.google.com → Security → Third-party apps and services.

---

## 8. Third-party services

KinoKids uses the following third-party services:

- **YouTube API Services:** [YouTube Terms of Service](https://www.youtube.com/t/terms) and [YouTube API Services Terms of Service](https://developers.google.com/youtube/terms/api-services-terms-of-service)
- **Google Privacy Policy:** [policies.google.com/privacy](https://policies.google.com/privacy)
- **Text-to-speech:** The app reads some words aloud using the text-to-speech engine built into your phone. It does not send the text to any other service.

---

## 9. Security

- Data is stored in the app's private storage on your phone.
- The parent PIN and the PIN recovery answer are stored as salted hashes, not as plain text. After several wrong PIN, password or recovery answers, the app makes you wait before trying again. The wait gets longer each time.
- An optional Google access token or personal API key is stored in the app's private storage and is excluded from Android device backups.
- Parent areas are protected by a parent gate. They lock when you leave the app, or after 3 minutes without a touch.
- No system is perfectly secure. Please keep your phone locked with a passcode, and keep it updated.

---

## 10. Changes to this policy

If we change this policy, we will update the "Last updated" date at the top. For significant changes, we will also show a notice in the app.

---

## 11. Contact

For questions about this policy or your data, contact:

**Tanveer Ahmad**
**qa.ahmadt@gmail.com**
