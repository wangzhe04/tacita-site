---
layout: default
title: Tacita Privacy Policy
lang: en
permalink: /privacy/
---

# Tacita Privacy Policy

Effective date: December 22, 2026

## 1. Scope and who is responsible

This policy covers the Tacita app for iPhone and Android ("the app"), including its share extension.

The app is provided by **Zhe Wang**, an individual developer ("the Developer", "we"). For privacy questions or requests, email [tacita.app@gmail.com](mailto:tacita.app@gmail.com). Zhe Wang is responsible for how personal information is handled under this policy, and is the privacy officer or data protection contact where local law asks for one.

## 2. In short

- Your chat database, attachments, rules and saved keys stay on your device. We run no server that receives your chats. If you choose to report an answer, the developer receives the report you review and confirm (section 7).
- **Answers come from the AI provider you configure.** Content goes directly from your device to the provider whose API key you entered, without passing through us.
- **Before anything is sent, the app replaces detected sensitive content with codes (placeholders) or masks it**, and shows you what will be sent. Original values stay on your device and are restored there when the answer arrives.
- **No ads, no analytics, no crash reporting, no tracking.**
- Detection cannot be perfect, and we do not promise that nothing will ever leak. Check the preview before you send.

## 3. What stays on your device

**What is stored.** Conversations, your original text, model replies, the map between codes (placeholders) and original values, your rules and protected items, provider and search-service API keys and connection details, a receipt for each send, local statistics, a search index, and attachments you add (the original file and its extracted text). The free version's daily message count is also kept on the device.

**How it is protected.**
- This data lives in an encrypted database on your device. On iPhone the database key is kept in the Keychain, available only while the device is unlocked and never moved to another device. On Android it is protected by a non-exportable key in the system keystore.
- This data is **excluded** from iCloud backup, Google backup and device-to-device transfer.
- You can turn on an app lock (Face ID, fingerprint or device passcode) and hide the app in the app switcher.
- On iPhone, copied text stays on the local clipboard and expires after two minutes. On Android, Tacita clears its own copy after two minutes when it can access the clipboard. It checks again when you return to the app or reopen it. Android 13 and later also mark the copy as sensitive. By default a copy restores placeholders, but credentials stay masked.
- An image or text shared into the app is stored encrypted until the app picks it up, then deleted. Shared text only goes into a draft; nothing is sent until you send it.

**Attachments and images.** Text extraction and image text recognition (OCR) happen on your device. Only the text you select is sent to a provider; original files, image pixels, and photo location and capture details are not.

## 4. What is sent to the AI provider you choose

**Nothing is sent until you allow it.** Before the app first contacts a provider, a permission screen names the recipient and its address, lists what is sent, and links to its privacy policy where we have one. This happens before your key is checked and before your first message. If you choose "Don't allow", nothing is sent to that provider. Each provider, and each host you enter yourself, needs its own permission. You can withdraw it at any time in Settings › Models and keys; from then on the app sends nothing to that provider. Your choice is kept only on your device.

The provider you connect (for example the built-in OpenAI or DeepSeek templates, or a compatible endpoint you enter) receives:

- **The protected version of your current message**: detected sensitive content replaced with placeholders, masked, or the whole message held back. Today's date is added.
- **Recent history from the same conversation**, protected again under the current rules. Other conversations are never included.
- A fixed note explaining the placeholders to the model, plus tool descriptions when you use web access, "suggest protection" or local actions (section 6).
- **Attachments**: only the extracted, fully checked text you selected, and the file name.
- **Conversation titles (on by default; turn off in Settings › AI providers)**: after the first answer, one extra request with at most the first 600 characters of your first message (protected), without attachments or the answer.
- **Connection checks**: a request for the provider's model list, which includes your API key.

Providers also see connection information such as your IP address, and your API key (used for billing).

**Never sent**: original values of protected content, the placeholder map, original files and images.

How a provider stores and uses what you send, including whether it trains on it, is governed by its own terms. We cannot control that or recall content already sent. Read the provider's privacy policy before connecting. You pay provider fees directly to the provider; they are separate from the app's price.

**Level of protection.** Tacita sends your data to a provider only to provide the features you use: answers, chat titles and connection checks. We never share it for advertising or tracking. Every preset provider publishes a privacy policy that covers how it secures the data it receives and what it uses it for; the permission screen links to that policy. A third party can be a built-in recipient in Tacita, including the search services in section 5 and Cloudflare and Google in section 7, only on the condition that it gives your data the same or equal protection as this policy. If we learn that one does not, we will remove it. We cannot make this check for an address you enter yourself: read the policy of whoever runs it before you allow it.

## 5. Web search and page reading

**Nothing is searched until you agree.** The setting "Web search on for new chats" is on by default, so before your first message in a new chat the app shows a notice about web access. If you decline, your message is sent without web access, and the setting is turned off.

If you agree, web access is on in that chat. While the setting stays on, **later new chats that use the same search source start with web access on and do not ask again**. A different search source asks again. You can turn web access off for a chat from the add menu, or turn off the setting. There are two routes:

- **Search built into the provider** (currently only certain verified models): the provider decides what to search and which pages to open. The app cannot see the queries it actually sends.
- **Web access run by the app**: the model says what it wants to look up, and the app does it on your device. The possible recipients are listed below; the notice shown before you turn it on names the search source used in that conversation.
  - **General search** sends the query, with placeholders and protected content removed. A search is blocked if it contains anything you marked as secret. The query goes to one of the following, which bills it under its own pricing to your account there:
    - the search API of the provider you are connected to (currently DeepSeek, Kimi and Zhipu), using the same key;
    - a search service you added a key for in Settings › Web search (Brave Search, Tavily, Exa; adding one is not offered on iPhone and iPad);
    - DeepSeek's search API, if you saved a DeepSeek key and allowed sending to DeepSeek. **This can happen even when the conversation uses another provider's model**; the notice says so.
    - If none of these is available, no general search is made.
  - **Page reading**: your device connects to the website directly, as a browser would, so the site can see your IP address. Only URLs you wrote in your current message, or URLs that appeared in this turn's results, are read. Only HTTPS is used; no cookies or account details are sent, and local-network or on-device addresses are never contacted. For URLs taken from results, the site's robots.txt is checked first and the page is not read if the site disallows it.
  - **Encyclopedia**: Wikipedia (Wikimedia Foundation). The query is handled the same way as search terms.
  - **Exchange rates**: Frankfurter (reference rates published by the European Central Bank and other central banks). Only currency codes and an optional date are sent.

Page reading, encyclopedia and exchange rates are free and use no key.

Search terms and URLs are kept on the device for at most 7 days (cleared the next time you open the app).

## 6. Other connections

- **Purchases**: the one-time purchase goes through the Apple App Store (Google Play for Android, when available). The store handles payment; we never receive your card details. The app reads the store's purchase record on the device. There is no developer license server and no device identifier is collected.
- **Links**: opened in the system browser only when you tap them, after showing the real domain. The app never loads remote images or link previews on its own.
- **Saving and sharing files**: only when you choose to through the system save or share screens.
- **Pro model download on iPhone**: when you request the model, iOS downloads the files from Apple’s asset hosting. This download does not include your conversations, attachments or provider keys. Analysis runs on your device.
- **Local actions (on by default; turn off in Settings)**: the model may prepare an email, text message, call, calendar event, share or map search as a card under its answer. This also works with web access on, but once an answer has used web content, the app refuses any further action in that answer; you can ask for it in your next message. Addresses and numbers that did not come from you are marked. The model sees placeholders for protected values; the app puts the original values back on your device. While local actions are on, the request also includes descriptions of these actions and your device's local time and time zone offset. Nothing goes to another app until you tap. After that, the content, including original values, is kept by that app (for example, a calendar event may sync to your iCloud or Google account) and is no longer protected by Tacita. Opening email, messages, calls or maps from an answer's menu works the same way. Cards are saved with the chat, and their drafts are sent with later messages in that chat, protected like the rest of the history. The app keeps a local record of which card you handed off, to what kind of app and when.
- **Age check on iPhone**: where the system says the law requires it, the app asks iOS whether you are 18 or over, and iOS asks you. The app uses the answer only to decide whether it can be used. It does not save the age range or send it anywhere, and asks iOS again the next time it starts. Elsewhere the app does not ask on its own; you can run the same check yourself in Settings › Age check; if it finds you are under 18, the app only remembers to check again the next time it opens. Android does not ask.
- **Choosing a contact**: you can pick one email address or phone number in the system contact picker. The app receives only what you pick, with the contact's name. It does not read your address book. If the name on a card (for example "Mom") is one you used yourself, the app keeps that name with the address or number you picked, encrypted on your device, and fills it in next time. These are never sent to a model. You can delete one or all of them in Settings, and recovery packages include them. A contact added to your draft is checked and protected like text you type.
- Diagnostics are generated on your device and you can choose to copy them. An optional connection to the developer for reporting an answer is described in section 7.

If you email us, we receive your email address and message and use them only to reply. Please do not send API keys or private conversations by email.

## 7. In-app reporting

TestFlight 1.0 (8) has no report action. In builds with **Report this answer**, long-press a saved answer, select a reason and edit the protected text. Review the complete report before confirming. It includes the selected answer as edited and protected, your reason, the provider and model labels, the app version, the report format version and a random report ID. Check for any private details that detection missed.

When you confirm, the app sends the previewed report over HTTPS to `reports.tacitachat.com`. Cloudflare processes the request and uses the connection IP address for rate limiting. The Worker sends the report to the developer at `tacita.app@gmail.com`, hosted by Google. The IP address is not included in the report email. The app sends no other messages, attachments, keys or placeholder map with the report. The developer uses the email to review the reported answer. You can request deletion by emailing the developer with the report ID.

To report illegal material, choose “Harmful or illegal content”. Settings › Report unsafe content explains how to report, and how people in Australia can complain to the eSafety Commissioner. A report may mention other people. We have no contact details for them, so we do not tell them about it.

## 8. Encrypted backups and exports

- **Recovery backup**: encrypted with a passphrase you set. It contains conversations, the placeholder map (including original values), rules, **API keys**, receipts and attachments, but not purchase status or the daily count. It is saved only where you choose in the system save screen and is never uploaded automatically. Keep the backup and its passphrase safe.
- **Protected export and sharing**: sensitive content appears only as a category and number, without original values.

## 9. Permissions

- **iPhone**: Face ID (app lock only); App Group (only for the share extension's encrypted handoff). Files are picked with the system file picker, so no photo-library permission is needed.
- **Android**: network access; the app lock uses the system biometric or device credential prompt. Files are picked and saved with the system picker, so no storage permission is needed.
- The app does not request microphone, location, contacts, calendar or notification permissions. Contacts and calendar events go through system screens, which need no such permission.

## 10. Retention and deletion

- Only the developer has access to the project mailbox and checks it at least once a week. Report emails are deleted within 30 days after the report is resolved. You can ask about a report using its ID.
- Conversations, the placeholder map, rules and saved keys: kept until you delete them.
- Receipts and web-request metadata: 90 days. Local statistics: 13 months. Search terms and URLs: at most 7 days.
- You can delete a conversation, all conversations, rules, statistics or a provider connection at any time. Uninstalling the app deletes all data on the device.
- To delete content already sent to a provider, follow that provider's process.

## 11. International processing

The provider you choose may process data outside your country or region (for example, OpenAI in the United States and DeepSeek in mainland China). Data goes directly from your device to the provider you choose, and, when web access is on, to the search services and websites listed in section 5; you decide whether and where it is sent. Using your own key does not by itself prevent international transfers. Cloudflare and Google may also process reports outside your country or region if you choose to submit one. For users in Quebec: before reports could be sent outside Quebec, we assessed how Cloudflare and Google protect them, and we rely on their standard data protection terms.

## 12. Your rights

You can view, change, export and delete your local data directly in the app. For information you send to the developer by email or through an in-app report, you may request access, correction or deletion. You may also complain to your local regulator.

**By region:**
- **Mainland China**: personal information of minors under 14 is sensitive personal information and requires a guardian's consent.
- **United States**: we do not sell personal information or "share" it for cross-context behavioral advertising.
- **Japan, Korea, Taiwan, Hong Kong and Macao**: your rights under local law to access, correct or delete are unaffected; contact us at the email above.
- **United Kingdom**: under the UK GDPR you can ask to access, correct or delete your information, to restrict or object to its use, and to receive a copy.
- **Canada**: you have rights under PIPEDA and, in Quebec, under the Act respecting the protection of personal information in the private sector (Law 25).
- **Australia, New Zealand and Singapore**: you can ask to access or correct your information.

**Complaints.** Email us first. We confirm that we received your complaint within 30 days and tell you what we did about it. If you are not satisfied, you can complain to your regulator, for example the ICO (UK), the Office of the Privacy Commissioner of Canada, the Commission d’accès à l’information (Quebec), the Office of the Australian Information Commissioner, the Office of the Privacy Commissioner (New Zealand) or the Personal Data Protection Commission (Singapore).

**How we handle personal information.** Only the developer handles the emails and reports described above. They are read only to reply or to review the reported answer, and report emails are deleted as described in section 10. Any incident that affects them is recorded, and we tell you and the regulator where the law requires it.

## 13. Children

The app is for ages 18 and over only and is not designed for children. If you believe a child's personal information has been sent to us by email, contact us and we will delete it.

## 14. Security

We use on-device encryption, system key protection and encrypted transport (HTTPS), but no measure is perfectly secure. Detection and protection can miss things, so check the preview before sending.

## 15. Changes

When this policy changes, we update the effective date at the top. Material changes are announced in the app, and we ask for your consent again where the law requires it.

[中文版](../privacy-zh/)
