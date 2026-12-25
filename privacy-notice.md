# Kindred — Privacy Notice

**Status:** v1.1 · _Kindred is published on Google Play by Forge Consultancy._ **Last updated:** 2026-12-24

* * *

## In short — the 30-second version

-   **Kindred is a personal health-records vault for caregivers.** You upload records (lab reports, prescriptions, doctor notes, etc.) for the people you care for, and log day-to-day vital readings (BP, blood sugar), symptoms (fever, cough, pain…) and activities (a run, yoga, a workout) for them.
-   **Your data is stored in India** (Mumbai), on Oracle Cloud.
-   **AI explains your reports.** The line under the **Continue with Google** button says so, and tapping the button is your yes. You can turn AI reading off at any time in Profile. If you made a choice before 4 November 2026, it stays as you set it. Before a report goes to the AI, we remove names, phone numbers, email addresses and ID numbers from its text; photos go as they are. The AI runs on AI models reached through OpenRouter, on servers that may be outside India. See [AI reading of reports](#ai).
-   **You can ask Kindred questions about your family's records**, and make a one-page brief for a doctor visit. The AI sees relations ("your mother") instead of names; photos you send go as they are. We keep the chat, with its photos and files, for 30 days so Kindred remembers what you asked before; **Clear chat** deletes it at once. Each person also has a **notebook** of lasting things you tell Kindred about them (goals, habits, food, likes and dislikes); everyone who looks after them sees it, and any of you can change or delete it in **What Kindred remembers**. See [Asking Kindred and visit briefs](#ask).
-   **Health files you keep on GitHub.** If you connect a GitHub repository, Kindred reads the reports and notes in it where they are. It keeps their text (without names) and what it reads from them, not the files. Disconnect at any time in Profile. See [Health files kept on GitHub](#connected).
-   **You can send reports and ask questions on WhatsApp.** Our reply to a report you send never contains its test values; those stay behind your Kindred sign-in. If you send a photo of a BP or sugar machine, we show the numbers and ask whose they are. An answer to a question you ask there can contain them, as in the app. See [Using Kindred on WhatsApp](#whatsapp).
-   **Phone notifications.** When someone else in your family adds a report, a reading or symptoms, and when a home check (BP, sugar, medicine) set up for a person you look after is due, the Kindred app can tell you. Google delivers only a signal with numbers that identify the item, never names or health values. Your phone then gets the text from Kindred over your signed-in connection. See [Who we share it with](#sharing).
-   **We don’t sell your data, ever.** We don’t share it with advertisers, marketers, or insurers.
-   **You can delete your account and your records at any time.** Deleting hides the item at once. For 24 hours you (or anyone who looks after that person) can undo it, in case of a mistake. Then the files and data are erased for good — not just hidden.
-   **One place to write to:** `kindred.health.app@gmail.com`. We respond to grievance and rights requests within 30 days.

The full notice is below. Read it once. The short version above is what most caregivers need to know.

* * *

## 1. Who we are {#who-we-are}

Kindred is operated by **Forge Consultancy**, a sole proprietorship registered in India (proprietor: Sri Krishan Sharma; 560/2, New Patel Park, Barahi Road, Line Par, Bahadurgarh, Haryana 124507), acting as the **Data Fiduciary** under the Digital Personal Data Protection Act, 2023 (“DPDPA”). Forge Consultancy publishes Kindred on Google Play.

If the business that runs Kindred changes, this notice will be updated and you will be asked to consent again.

For everything in this notice, “we” / “Kindred” means the data fiduciary above. “You” means the person whose personal data is being processed — what DPDPA calls the **Data Principal**.

## 2. What we collect {#data-collected}

We only collect data we actually need to run the app. Today, that means:

**Account data**

-   Your name, email address, and Google profile picture (when you sign in with Google).
-   Your Google account identifier (a unique ID Google issues to us).
-   The language you choose for Kindred and its WhatsApp messages.
-   Your consent choices: that you agreed to this notice, which version, whether AI reading is on, and when — each time you choose or change.

**Health-record data you upload**

-   Files you upload as records — typically lab reports, prescriptions, doctor notes, discharge summaries, imaging reports, and similar documents. These often contain sensitive health information about the patient the record is for.
-   A name, date of birth and sex for each patient you add (e.g., yourself, your parent). Sex is filled in from the relation you pick ("mother" → female) and you can change it; reports use it to choose normal ranges.
-   The relationship you have to that patient (e.g., self, father, mother).

**Vital readings you log**

-   Blood-pressure measurements (systolic, diastolic, pulse) and blood-glucose readings (value, fasting / post-meal context) that you log for a patient.
-   Whether a prescribed medication was taken at the time of a reading (yes / no), if the daily check is configured to track medication.
-   Optional notes you add to a reading.
-   A threshold you set for each patient (e.g., 140/90 for BP) and a flag we compute for each reading indicating whether it crossed the threshold.
-   Who logged the reading and when. Vital readings are intrinsic to the patient; we record which caregiver entered them as metadata, for accountability among co-caregivers.

**Symptoms you log**

-   Symptoms you note for a person (for example fever, headache, stomach pain), picked from a list or in your own words, with an optional temperature and the time they were felt. You can log them on the person's page or by telling Ask Kindred.
-   Who logged them and when. Only the caregiver who logged an entry can delete it.

**Activities you log**

-   Activities you tell Ask Kindred a person did (for example a run, a walk, yoga, a gym workout), each as its own entry: what it was, when, and, if you said them, how long, how far and a few words about it (for example "felt easy"). Only the people who look after that person see these.
-   Runs you log yourself for the **Activity** tab: the distance, the time taken and the day. **Everyone who uses Kindred can see them**, with your first name, and like them. The app says so on the page where you log a run, and Ask Kindred or a connected AI app asks you before your first one.
-   When you finish a level of a Soft challenge in the app (version 1.0.39 or later), that also shows in Activity, with your first name and the level. The app says so on the last day, before you check in. Runs and levels from before this stay private.
-   **Your page** in the app (version 1.0.41 or later) puts what others can already see about you together: your first name, the runs and finished levels above, how many activities you logged and their total time. It opens when someone taps your name in Activity or on the leaderboard. People in the Soft challenge also see your level, day, streak, completed days and medals there. It never shows your surname, phone number, family or health records.
-   Your likes: who liked which entry. The person whose entry you like gets an app notification with your first name; others see only how many likes an entry has.
-   Who logged them and when. Only the caregiver who logged an entry can delete it (ask Kindred to remove it).

**Soft challenges, if you join them**

-   Your level (7 to 75 days), your day, points, streak and total days, the time you chose for the daily check-in reminder, and the day you joined.
-   Each day's check-in: your Yes or No to each of that level's habits (for example "workout 30 minutes", "no outside sugar"), and whether the day counted, used a point or started the level again. A day with no check-in is recorded as missed.
-   Who invited you or whom you invited, and for an invite by link, the WhatsApp number it was sent to until the link is used or expires (then deleted within an hour).
-   **Everyone who is in the Soft challenge sees you on its leaderboard**: your first name, level, day, points, total days and streak, from when you join until you leave or are out. The pages where you join say so. They also see, in **Activity**, each day you complete (for example "day 2 of 7"), and can like it. Someone who is not in the challenge does not see these days. In the evening, the check-in reminder can say how many people have checked in today: a number, never who.
-   Nothing here is about the people you look after, and a challenge invite never gives anyone access to records.

**Documents a clinic sends you, and check-up reminders**

-   A clinic that uses Kindred can send you a prescription or report: its staff take a photo, enter your mobile number and a follow-up (for example "cleaning in 6 months"), and confirm that you agreed (sending it is that confirmation). Kindred keeps the file and your number until you open the link, or for 30 days; if the clinic set a follow-up, until 7 days after the follow-up date if that is later. Your number is used only to send you that message and one reminder when the follow-up is due (after you open the link, that number comes from the clinic's patient list, below); it is not added to any account.
-   A clinic can also send you **only a follow-up**, with no document (for example "next physiotherapy session in 7 days"): its staff enter your mobile number and the follow-up, and confirm that you agreed. Kindred keeps your number until 7 days after the follow-up date (at least 30 days), and uses it only for two WhatsApp messages: one now with the date of your next visit, and one on that date. There is no file and no link.
-   The clinic also keeps your number in **its own patient list** in Kindred, with a name and a date of birth if its staff add them, and what it sent you and when, so it does not have to type your number again. This is the clinic's register, kept for the clinic: it is not linked to any Kindred account. The clinic can remove you from it; ask the clinic, or write to Kindred, and you are removed.
-   **Messages from a clinic in the app.** If you opened a document from a clinic, that clinic appears as a chat in your Kindred app (marked "Clinic"; only the clinic sends there). It shows that clinic's documents and follow-ups, and short ready-made greetings it may send: a festival greeting at most once a week, a notice that it is closed on a day, and a birthday wish on the date of birth its staff saved. These come only in the app, never on WhatsApp or SMS, and hold no health details.
-   When you open the link and add the document, it becomes a record of the person you choose, marked with the clinic's name, and the follow-up becomes a check-up reminder for that person. The clinic can still open the file it sent you, also after you add it, until the date it expires: 30 days after it was sent or, with a follow-up, 7 days after the follow-up date if that is later. If you delete it from Kindred, the clinic can no longer open it there.
-   Check-up reminders that you or a clinic set: what, for whom, when, which clinic, and when Kindred first reminded you.
-   Blood test reminders: which test Kindred reminded you to repeat and for whom, the date of the result it was about, how many reminders went to you and when. The reminder itself is a message in your Ask Kindred chat that shows the last result; it is kept 30 days like the rest of the chat, and deleted with the report or the person.
-   For clinic staff who sign in to Kindred for clinics (the Kindred Clinic app or its web page): name, the username Kindred gave them, their password in a scrambled form that cannot be turned back (scrypt), the key of their authenticator app (encrypted) if they set one up, when they signed in and how many wrong tries in a row, and what they sent (when, the follow-up, and the last 4 digits of the number while the link is open). The clinic's usual visit fee, if it enters one, is the clinic's business data, used only for its own totals.

**Doctor visits**

-   When a recent report has results the AI marks as needing a doctor, Kindred opens one "doctor visit" for that person: the plain-word titles of those results, which reports they came from, the date to see a doctor by, how many reminders Kindred has sent (at most 3), and who said "I'll handle this".
-   How it was closed: by a prescription you said is from that visit, by "Doctor said nothing is needed", or by a newer report where those tests are normal; when, and by whom.

**Caregiver-relationship data**

-   The WhatsApp number of someone you invite to share access to a patient’s records (older invites: their email address).
-   The fact that you have invited them, and whether they accepted.
-   A record of consent attestations (when, by which caregiver, on whose behalf) for invites and revocations, retained as a privacy / DPDPA audit trail.
-   For a one-time join link (sent from your own WhatsApp, see [Who we share it with](#sharing)): which patient it is for, who created it, when it expires, and who used it. We keep only a scrambled fingerprint (hash) of the link, never the link itself. The WhatsApp number you invite is kept with the link only until it is used or expires (to check "This is me", below), then deleted within an hour.

**WhatsApp data** (only if you use Kindred on WhatsApp)

-   Your WhatsApp phone number, linked to your Kindred account after you confirm it.
-   The files you send us on WhatsApp. They are stored like any other record.
-   For each message: its type (file, text, button), when it arrived, and what Kindred did with it. If your first message came from the WhatsApp button on our website, we also note that, and whether it was the button on a lab test guide (never which test). We do **not** store the text of your WhatsApp messages in this log. A question you ask Kindred on WhatsApp, and its answer, are kept in your Ask Kindred chat, the same as in the app (see [Asking Kindred](#ask)).

**AI readings**

-   What the AI finds in a report: its type, date, lab or hospital, a short summary, the test results with their printed ranges, flags that need attention, and questions for the doctor.
-   Each test result, stored separately so that we can show trends over time.

**Questions you ask Kindred**

-   Your chat with Kindred: each question as you typed it, Kindred's answer and the reports it cited, and the AI's working copy of that turn (the question with names replaced by relation labels, and what it looked up in your records). Photos and files you send in it are part of the chat; for one filed as a report or a reading, the record keeps it too. We keep the chat so a follow-up question ("and her sugar?") has context. Our logs record only that a question was asked, how long the answer took, and which reports it cited, never the question or the answer.
-   A short summary of the older part of a long chat, made by the AI, so Kindred keeps the thread of a long conversation without sending all of it again. Private to you, like the chat.
-   Each person's **notebook**: short lines about lasting things you or another caregiver told Kindred about that person in the chat (for example "wants to build muscle", "walks every morning", "does not eat sugar"), in sections (Goals, Habits and routine, Food and diet, Likes and dislikes, Care and doctors, Things to watch), each with its date. We also keep a history of changes: who added, changed or removed a line, and when. Kindred writes a line only from your own words in that message, never from a report, and never with names, links, phone or ID numbers.
-   If you tap **Report this answer** under an AI answer or a report's reading, we keep your report: the reason you chose, your note if you wrote one, and — for an Ask answer or a visit-brief summary — the text of that answer. For a report's reading we keep only which report it was, because the reading is already stored.

**Phone notifications** (Kindred Android app)

-   A push token for each phone where you are signed in to the Kindred app: a random code from Google's Firebase Cloud Messaging that lets us send a notification to that phone. We keep which account it belongs to, the platform (Android) and when it was last used.
-   We do **not** store the notifications. Each one is made when your phone asks for it, in your language, after we check that you still look after that person. It shows the person's first name and what was added, for example "Papa · BP 150/92 · added by Riya", or a report's title and the names of results that need attention, or the symptoms, for example "Papa · fever 101°F, headache". A reminder shows the person's first name and the check, for example "Papa · time for Morning BP"; every caregiver of that person gets it. A reading someone else measured shows who measured it first ("Ruby checked Papa's BP: 132/84") and a **Thank Ruby** button. Tapping it sends a thank-you to Ruby only ("Pooja thanked you for checking Papa's BP"); we keep who thanked whom for which reading, until the reading is deleted. The Sunday summary can name who measured or was active on how many days that week, never the values. A reading within its limits, and symptoms other than chest pain or breathlessness, come without sound. A BP below 90/60 is marked as very low.
-   To send each reminder once, we note which check was reminded on which day (ids and the date only) and delete that note after 7 days.
-   On a locked phone the notification hides its text, unless your phone is set to show all notification content on the lock screen. You can turn Kindred's notifications off in your phone's settings at any time.

**Operational logs**

-   Server logs that record requests to our backend (timestamp, request path, response code, IP address). These exist for security, debugging, and abuse prevention.
-   Sign-in events (timestamp, device type, IP address).
-   App error reports: when something fails in the Kindred app (sign-in, a request to our server, an upload, or the app closing because of an error), the app sends us what failed. A report holds the kind of error, its code and a short error message, the screen or the server address it happened on (with the numbers that identify a person or a report removed), the time, the app version, your phone's make and model, and its Android version. If you are signed in, we also keep which account it came from. A report never holds health data, file names or sign-in tokens; before we store it, we remove anything in the message that looks like an email address, a phone number or a token.

**What we do not collect today**

-   Location, contacts, photos beyond what you upload, microphone audio other than a voice message you choose to send (see [Asking Kindred and visit briefs](#ask)), or any data from other apps.
-   We do not run third-party advertising or analytics SDKs in the app.

## 3. Why we collect it {#purposes}

| What we collect | Why |
| --- | --- |
| Account data | To let you sign in, recognise you across devices, and contact you if needed. |
| Health-record data | To store records on your behalf and show them back to you and the caregivers you authorise. |
| Vital readings | To track day-to-day measurements, show trends to caregivers, and alert co-caregivers when a reading crosses a threshold the family has set. |
| Symptoms | To keep a diary of how a person felt for the next doctor visit (it is shown in the visit brief) and to answer questions about it in Ask Kindred. When chest pain or breathlessness is logged, the app shows a fixed message to call 112 or go to a hospital: a set rule, not a diagnosis. |
| Soft challenges | To run the challenge you joined: count your days and points, remind you to check in, and show one leaderboard to everyone in the challenge (first name, level, days, points and streak only). If you use **WhatsApp** or **Instagram** after a check-in, Kindred makes a picture with your first name, your day or medal and the habits, and your own join link; your phone hands it to that app, and you choose who sees it. Anyone with the link sees your first name before joining. Ask Kindred can read your own progress to answer you; others on your leaderboard go to the AI without names. |
| Activities | To keep a history of what a person did for their health, so Ask Kindred can answer questions such as "when did I run this month?" or "how much yoga this week?". |
| Activity tab | To show everyone on Kindred the runs people log there and the Soft levels they finish, by first name, with likes, and to people in the Soft challenge the days they complete, so people encourage each other; and to show one person's activities on their own page. Never health records, readings or reports. |
| Documents from a clinic | To deliver a document your clinic sent you, and to set the follow-up it asked for. |
| Check-up reminders | To tell you, and the others who look after that person, when a check-up is due. |
| Blood test reminders | To tell you that a blood test with an out-of-range result is due again: your own, and those of the people you look after. Kindred works out the date with a fixed table, not with AI. One message a week at most lists them all, inside the app; the phone notification shows first names only. Each test at most 3 times, until a newer result. This is a reminder, not medical advice. |
| Doctor visits | To remind you, and the others who look after that person, to see a doctor about results that need one, until a prescription or your answer closes it. Never more than 3 reminders for one visit, and never on WhatsApp unless you wrote to Kindred first, or have WhatsApp reminders on (then the Sunday summary can name the open visit). |
| Caregiver-relationship data | To deliver invites, grant access to the records and vitals you’ve chosen to share, and keep an honest audit trail of who agreed to what and when. |
| WhatsApp data | To receive reports you send on WhatsApp, file them under the right family member, and reply to you; to send the reminders and the Sunday summary; and, if you have added nothing yet, the start message (see [Using Kindred on WhatsApp](#whatsapp)). |
| AI readings | To explain a report in plain words, flag results that need attention, and show trends across reports. |
| Questions you ask, visit briefs | To answer questions about your family's records and prepare a one-page brief for a doctor visit. |
| Notebook | So that Kindred remembers what matters to each person (a goal, a habit, a food rule) in the chat of every caregiver who looks after them, and fits its answers to it. |
| Reports of AI answers | To check AI answers that people flag as wrong, harmful or offensive, and to make Kindred's AI answers better. |
| Phone notification tokens | To tell you on your phone when someone else adds a report, a reading or symptoms for a person you look after, and when a home check for them is due. |
| Operational logs | To keep the service secure, diagnose problems, and detect abuse. |
| App error reports | To find and fix what goes wrong in the Kindred app, for example why a sign-in failed on a certain phone. |

We do not use any of this data to advertise other companies' products, for marketing profiling, or sale to third parties. The only promotional message Kindred sends is its own start message on WhatsApp, described in [Using Kindred on WhatsApp](#whatsapp).

## 4. Legal basis for processing {#legal-basis}

We process your personal data on the basis of your **consent** (DPDPA Section 6). When you sign in for the first time, the line right under the **Continue with Google** button says that continuing means you agree to this notice and that an AI service (which may be outside India) reads your reports to explain them, with a link to this notice; tapping the button is your agreement. Nothing is pre-ticked, and Kindred stores or files nothing for you before that. AI reading is on for a new account, and you can turn it off at any time in Profile (see [AI reading of reports](#ai)). Whenever what you agree to changes, Kindred shows you once that the notice was updated, and you tap **Agree and continue**; your AI choice stays as it was. Records you add for the people you care for are added by you, as their caregiver, on their behalf. Operational logs and app error reports are processed on the basis of legitimate uses (security and service operation) under DPDPA Section 7.

You can withdraw consent at any time — see [Your rights](#your-rights). Withdrawal applies going forward and does not affect processing that has already happened.

## 5. Where your data is stored {#storage-location}

-   **Region:** Your data is stored in India. Three kinds of processing can happen outside India, each described in [Who we share it with](#sharing): AI reading of reports (the AI provider's servers), WhatsApp messages (Meta's servers), and test-name matching (TypeSafe's servers). Files you keep on GitHub stay on GitHub's servers (see [Health files kept on GitHub](#connected)).
-   **Backend service and database:** Hosted on Oracle Cloud Infrastructure, Mumbai region (`ap-mumbai-1`). The database is a SQLite file on an encrypted block volume (Oracle encrypts all block volumes by default), and the file itself is encrypted by Kindred with SQLCipher (AES-256), so a copy of the file cannot be read without its key.
-   **Uploaded record files:** During the testing stage, stored on the Kindred server's encrypted disk in Oracle Cloud Mumbai, and served only through short-lived signed links. Before opening to a wider audience, files move to a private Amazon S3 bucket in Mumbai (`ap-south-1`) with customer-managed keys.
-   **Encryption at rest — database:** two layers since 30 September 2026: Oracle volume encryption, and SQLCipher (AES-256) encryption of the database file by the application. The key is stored apart from the file.
-   **Encryption in transit:** All app-to-server and server-to-storage traffic uses TLS.
-   **Backups:** Database backups are encrypted with a separate backup key that the running application never holds, so a backup cannot be decrypted with the database key alone. During the testing stage they are kept on the same server for up to 14 days; before Kindred opens to a wider audience, they will also be copied off the server, encrypted.

## 6. How long we keep your data {#retention}

| Type of data | Retention |
| --- | --- |
| Account data (name, email, profile picture, Google ID) | Until you delete your account. Your account is locked at once and erased 24 hours later (you can undo until then). What remains is an anonymous placeholder with no name, email, Google ID or picture, so that reports you added for people others look after stay with those people. |
| Patient records you uploaded | Until you delete the record, or delete your account. A deleted record is hidden at once and erased 24 hours later, file first (you or another caregiver of that person can undo until then). Deleting a person hides and then erases all of their records the same way. |
| Vital readings you logged | Until the person they belong to is deleted, or you delete your account (if no one else looks after that person). Erased 24 hours after the request, like records. |
| Symptoms you logged | Until you delete the entry (erased at once; if you remove it by chat, after 30 days), the person they belong to is deleted, or you delete your account (if no one else looks after that person). Erased like vital readings. |
| Activity tab | A run: until you remove it (tap it on **your profile**), which erases it at once with its likes (if you remove it by chat, its old values go after 30 days), or delete your account. A completed day or finished level: until you leave the challenge or delete your account. |
| Soft challenges | Until you leave the challenge (erased at once) or delete your account. An invite number: until the link is used or expires. Your join link: until you choose **Stop my invite link** in Challenges or leave. The picture is replaced in the app's own cache and never sent to Kindred. |
| Caregiver invites and acceptance records | Until you remove the caregiver, or delete your account. Consent attestations linked to these events are retained for 3 years after the share ends, as a privacy / DPDPA audit trail. |
| AI readings, the test results taken from them, and the report's text without names | As long as the record they came from. Deleting the record deletes them. The text of a note on GitHub: until the note is deleted there, or you disconnect GitHub. |
| WhatsApp link (your number ↔ your account) | Until you send **STOP**, or until 90 days pass with no message from you, or you delete your account. |
| WhatsApp message log (type, time, outcome; no text) | 30 days, then deleted. |
| Photos and files you send in the chat or on WhatsApp, not filed for a person | 30 days, like the chat, then deleted. Deleted at once with **Clear chat** or your account. A file that never became part of a message: 24 hours. |
| A WhatsApp file waiting for you to say whose report it is, with AI reading off | 24 hours, then deleted if you don't choose. |
| Old values of readings, symptoms and activities you corrected or removed by chat | 30 days, so that a mistake can be put back, then deleted. Deleted at once when the person is deleted. |
| WhatsApp's reference number for a file sent before your number was linked (no file, no file name) | 24 hours, then deleted. Used up at once when your number is linked. |
| A clinic's patient list: your number, a name and date of birth its staff may add, what it sent you and when | Until the clinic removes you, you ask to be removed, or the clinic stops using Kindred. |
| A document a clinic sent you, and your number with it | Until you open the link, or 30 days (or, with a follow-up, 7 days after the follow-up date if that is later); then the file and your number are deleted if the link was not used. Once you add the document, it is a record like any other, and the clinic that sent it can open it only until that same date. |
| Check-up reminders | Until you mark one Done (a repeating one moves to its next date), delete it, or the person is deleted. |
| Blood test reminders | Until the person, or your account, is deleted. |
| Doctor visits | Kept as the person's history after they close, until the person is deleted. |
| One-time join links | Until used, or 7 days, whichever comes first. The record of who created and used it stays with the caregiver audit trail. |
| A person's notebook | Until a caregiver deletes a line (its words leave the history too) or the whole notebook (**Delete all** in **What Kindred remembers**), or the person is deleted. Erased like symptoms. |
| Notebook change history (who, what, when) | Like the notebook: a deleted line's words are removed from it, **Delete all** empties it. |
| Summary of the older part of a chat | Like the chat: 30 days from its last update, deleted with **Clear chat**, with your account, and when a person it covers is deleted. |
| Your chat with Kindred (questions, answers, the AI's working copy) | 30 days from each message, then deleted. Deleted at once when you tap **Clear chat** or delete your account, and when a person or report it used is deleted. Hidden while you can no longer see a person it used, or they turned AI reading off. |
| AI answers you report (your reason, your note, and the answer's text) | 90 days, then deleted. Also deleted with the report it is about, or with your account. |
| Your consent choices (which version of this notice, AI reading yes or no, when) | While your account exists, and 3 years after it is erased, as the record of your consent. They hold no name or email address. |
| Push token for your phone | Until you sign out on that phone, Google tells us the token no longer works (for example, the app was removed), or you delete your account. |
| Server logs (incl. IP address) | 90 days, then deleted. Retained for security and debugging. |
| App error reports | 30 days, then deleted. Also deleted with your account. |
| Sign-in audit logs | 90 days, then deleted. |
| Operational backups | Up to 30 days on a rolling window. Deletion requests propagate to backups within 35 days of the request. |

If a deletion request reaches us via email, we treat it as a formal **right-to-erasure** request under DPDPA and the timelines above apply.

## 7. Who we share it with {#sharing}

We share your data with a small number of service providers (called **Data Processors** under DPDPA), strictly to operate the service:

-   **Google LLC** — for Google Sign-In, when you choose to sign in with Google. Google’s own privacy notice applies to that step.
-   **Google LLC (Google Play)** — when someone opens a join link on an Android phone without the Kindred app, the link can send them to Google Play to install it. The link's one-time code goes to Google Play with it, and Google Play gives the code only to the Kindred app after installation, so the app opens the invite. Google sees the code, not who it is for. The code still works only once, for 7 days.
-   **Google LLC (Firebase Cloud Messaging)** — to deliver notifications to the Kindred app on your phone. Google receives your phone's push token and a message that holds only the kind of item and numbers that identify it (for example "reading 123, person 45"). Never names, values or report content: your phone gets those from Kindred directly.
-   **Clinics that use Kindred** are not given your data. A clinic sees only what it sent: its own patient list (the numbers it sent to and any names its staff added), whether each of its links was opened, the files it sent you until they expire (or until you delete them from Kindred), and totals: how many of its documents were opened, how many of its reminders are waiting, and how many people it sent a new document to after Kindred reminded them ("came back after a reminder"). It never sees your account, your other records, anything you or another clinic added, what Kindred reads in a report, or whose records you added its document to. Kindred never sends you to a clinic's own WhatsApp.
-   **Oracle Cloud Infrastructure (India)** — for hosting the backend service and the database, in their Mumbai region.
-   **Amazon Web Services India** — for hosting uploaded record files in their Mumbai region, once files move to S3 (see [Where your data is stored](#storage-location)).
-   **Another AI app you connect yourself** (for example Claude or ChatGPT) — only if you tap **Allow** on Kindred's page. It can read your family's health records, without names, to answer you there (see [Other AI apps you connect](#ai-apps)).
-   **OpenRouter, Inc. and the AI model provider it routes each request to** — only if you said yes to AI reading, to read reports (see [AI reading of reports](#ai)). They receive report text with names, phone numbers, email addresses and ID numbers removed, plus the patient's age and sex. For photos and scanned PDFs, they receive the image itself, which can show personal details printed on it. Our production setting sends reports only to providers that promise not to keep or train on them. The same providers answer questions you ask Kindred and write visit-brief summaries (see [Asking Kindred and visit briefs](#ask)), and turn a voice message you send in the app or on WhatsApp into text (they receive the recording itself, as it is; see [Asking Kindred and visit briefs](#ask) and [Using Kindred on WhatsApp](#whatsapp)).
-   **TypeSafe (Jev)** — to match printed test names (e.g. "S. Creat") to standard tests. It receives test names and units only. During the testing stage, it also receives the first lines of a report sent on WhatsApp (which include the printed patient name, age and sex) to work out which family member the report is for.
-   **GitHub, Inc.** — only if you connect a GitHub repository (see [Health files kept on GitHub](#connected)). Your files stay on GitHub under GitHub's own terms; Kindred fetches them to read them, and when you open one. GitHub learns which of your files Kindred read.
-   **Meta Platforms (WhatsApp Business Platform)** — if you use Kindred on WhatsApp. Messages and files you send to Kindred, and our replies, pass through Meta's servers, where WhatsApp's end-to-end encryption ends. Meta's own terms and privacy policy apply to WhatsApp.

We also share data with **other caregivers you choose to invite**:

-   When you invite another person (typically a family member) to view a patient’s records, that person becomes a co-caregiver of that patient and can view all of the records you’ve uploaded for that patient. They can also upload new records and log vital readings and symptoms for the same patient. You retain access; the invite adds them, it does not transfer ownership.
-   A share is identified by the recipient’s email address. The recipient must sign in to Kindred with that exact email (via Google Sign-In) before access takes effect. If the share is not claimed within 30 days, it expires automatically.
-   **You can remove an invited caregiver at any time**, including a caregiver who originally invited others. If you are the patient yourself (i.e., you have signed up and claimed your own record), you can revoke any caregiver — including the person who originally added you — without their cooperation. This is a deliberate property: control over who can see your records belongs to you.
-   Removing a caregiver ends their access to that patient’s records and vitals going forward. Records and readings they entered while they had access remain in the patient’s record set.
-   **Invites and shares on WhatsApp.** You invite someone by their WhatsApp number, or share a report with them, through a message that opens in **your own** WhatsApp. Kindred never messages people who have not written to it first. The message holds a one-time link that works for 7 days. The person joins only after signing in (with a code on WhatsApp, or with Google) and choosing their relation to the patient. An older invite by email also names that address; if they sign in with a different account, Kindred shows it hidden in part (for example "v••••@gmail.com") and asks which account to use.
-   **"This is me".** The person a record is about can choose "This is me" when they join. If their own WhatsApp number (or, for an older invite, their Google email) is the one invited, the record becomes theirs at once. Otherwise they join as a relative, and the person who added the record is asked on their phone whether this is that person's own account; only after a Yes does the record become theirs. When the record becomes theirs, anything on the card Kindred made for them at sign-up (reports, readings, checks, symptoms, chats, and the people they invited to it) moves into this record, and that card is deleted. The people already on the record keep their access; the people on their own card get access to the record. The shared message holds the report's title, date, a summary without numbers, and the names of flagged results — never test values.
-   Sharing is per-patient. Inviting someone to see records for one parent does not give them access to records for any other patient.

We do **not** share your data with:

-   Advertisers, ad networks, or marketing analytics services.
-   Insurers, employers, hospitals, doctors, or any other third party — unless you explicitly direct us to (e.g., in future, by sharing a record with someone).
-   Government or law enforcement, unless required by a lawful order. If we receive such an order and are not legally barred from doing so, we will tell the affected user.

We do **not** sell your data. There is no business model that involves selling data, and we have no intention of building one.

## 8. Your rights {#your-rights}

Under DPDPA, you have the following rights as a Data Principal. They apply to you whenever Kindred is processing your personal data.

-   **Right to access** — see what personal data we hold about you and a summary of how it’s being processed.
-   **Right to correction** — fix data that is wrong, incomplete, or out of date.
-   **Right to erasure** — ask us to delete your data. We comply within the timelines in [Retention](#retention), unless we are legally required to keep it.
-   **Right to grievance redressal** — raise a complaint about how we handle your data, and have it addressed within 30 days.
-   **Right to nominate** — name another person who can exercise your rights on your behalf if you die or become incapacitated. (We will support this through the in-app caregiver flow.)
-   **Right to withdraw consent** — at any time, for any processing based on consent. Withdrawal applies going forward.

For data **about a patient you care for** (e.g., your aging parent), the patient is the Data Principal. If the patient is able to use Kindred themselves, they can sign up and claim their record — at which point they can exercise these rights directly. Until then, you exercise these rights as their lawful caregiver.

## 9. How to use these rights {#exercise-rights}

Three ways:

-   **In the app** — for the most common actions (delete a record, delete a person, delete your account, remove a caregiver), use the in-app option. It is faster and produces the same result as a written request. A deletion takes effect at once and becomes permanent after 24 hours; until then it can be undone.
-   **On the web** — to delete your account without installing the app (for example, from a borrowed phone, or after uninstalling), sign in to the Kindred web app and choose **Profile → Delete my account**. This is the same end result as in the app.
-   **By email** — write to **`kindred.health.app@gmail.com`** with a short description of the request. Please mention the email address of your Kindred account so we can verify your identity.

We respond to all requests within 30 days. Most are completed within 7 days.

We will not charge a fee for these requests, unless they are manifestly unfounded or excessive (e.g., the same request repeated many times in a short period) — in which case DPDPA permits a reasonable fee or a refusal.

## 10. Data about children {#childrens-data}

DPDPA defines a child as anyone under 18 (Section 9).

-   If the patient you are adding is a minor, you must be the **parent or legal guardian** of that child, or have explicit authorisation from the parent or legal guardian.
-   We do not process children’s personal data for tracking, behavioural monitoring, or targeted advertising — DPDPA Section 9 prohibits these and we have no use for them anyway.
-   When the child reaches 18, they can sign up and claim their record. From that point on, the rights in [Your rights](#your-rights) belong to them, and they decide who continues to have caregiver access.

## 11. Grievance redressal {#grievance}

If you have a complaint about how we are handling your personal data, write to:

> **Email:** `kindred.health.app@gmail.com` **For the attention of:** Grievance Officer, Kindred (Forge Consultancy) **Response time:** Acknowledgement within 7 working days; resolution within 30 days.

If you are not satisfied with our response, you can complain to the **Data Protection Board of India** under DPDPA Section 13. The Board’s contact details and complaint process will be published on the Government of India’s official channels once the Board is fully constituted.

## 12. AI reading of reports {#ai}

When a report is uploaded (in the app, on the web or on WhatsApp) and you have said yes to AI reading, Kindred asks an AI model to read it and explain it.

-   **What the AI receives.** For a digital PDF: the report's text, after our own code (not an AI) removes the names of the patient and their caregivers, phone numbers, email addresses, Aadhaar and PAN numbers, and labelled IDs. If a name is still found after that step, the report is not sent at all. For a photo or a scanned PDF: the image itself, which can show personal details printed on it. With either, the patient's age and sex, so that ranges can be read correctly. Never the patient's name, your email, or your account details.
-   **Where it runs.** AI models reached through OpenRouter, on the servers of the provider OpenRouter routes each request to, which may be outside India. We may change the model; the protections in this section stay the same. Our production setting allows only providers that promise not to keep or train on the data.
-   **What it returns.** A short summary, the test results as printed, flags that need attention, and questions to ask the doctor. We check every value against the report text before we store it.
-   **The report's text.** Kindred keeps the words of each report, so that Ask Kindred can search them and give you the right value from the right report. Before the text is kept, our own code removes the names we hold for the patient and their caregivers, phone numbers, email addresses and IDs. It can still show the name of the doctor or the lab. For a photo or a scan, the AI writes the words down first; handwriting can be read wrongly. The text is kept on our server, encrypted like your records, and is deleted with the report.
-   **What it does not do.** It does not diagnose, and it does not advise starting or stopping any medicine. Check anything worrying with a doctor.
-   **Choice.** For an account made on or after 4 November 2026, the line under the **Continue with Google** button says that an AI service (which may be outside India) reads your reports to explain them; this section gives the details. Tapping the button agrees to that and to this notice, and AI reading is on. You can turn it off at any time in Profile. If you made a choice before, it stays as you set it. Someone who signed in earlier and never chose is asked the first time they add a report: **Yes** or **Not now**. While AI reading is off (or not chosen yet), reports you add are stored and shown but not read, and nothing goes to the AI. Turning it off stops new readings; readings already made stay with their reports until you delete them.

### Asking Kindred and visit briefs {#ask}

-   **Asking.** In the **Ask Kindred** chat (the green chat button in the app, the Ask page on the web, or a message to the Kindred WhatsApp number, see [Using Kindred on WhatsApp](#whatsapp)) you can ask about any report, test or home log of the people you care for. An AI model answers by looking up your family's records through Kindred, one piece at a time: the list of people (by relation, age and sex), test results and trends, report summaries and findings, prescriptions, home readings, symptoms and reminders. It can see only the people you are a caregiver of.
-   **Voice messages.** The mic button in the app's chat asks once for your phone's microphone permission, and works only if you turned AI reading on. It records from your tap on the mic until you tap send, or ✕ to throw the recording away. Kindred sends the recording, as it is, to an AI model (today Google's Gemini, reached through OpenRouter, on a route that promises not to keep or train on it) that writes down the words. Names in a recording cannot be removed first, as they are from typed questions. Our server never stores or logs the recording, and the app deletes its copy once the words are back. The words become your question, kept like a typed one, and the chat shows them so you can see if Kindred heard you wrong. If you refuse the permission, you can type.
-   **Voice typing on the web and in older versions of the app.** On the web, the mic uses your browser's own voice typing (in Chrome, Google's). App versions up to 1.0.38 use your phone's own speech service to write down your words and to read answers aloud, under Google's own terms on most phones. In both, Kindred gets only the text, never the audio.
-   **Saving a reading by chat.** If you ask ("log my sugar, 89 fasting"), Kindred saves that BP or sugar reading for the person you name, the same as the **Log BP or sugar** button, and tells your family the same way. It saves only numbers you typed in the chat, or numbers from your photo that it showed you first and you answered; never values taken from a report.
-   **Photos and files in the chat.** You can send photos and PDFs in the chat, in the app or on WhatsApp, if you turned AI reading on. The same AI model looks at them: a photo or a scan goes as it is, and can show personal details printed on it; for a digital PDF, only its text goes, with names, phone numbers, email addresses and IDs removed. Nothing is saved to a person's records before it is clear whose it is: from the name on a PDF, or from your answer. A report is then filed like any other; a photo of a BP or sugar machine is saved with its reading. Anything else stays only in the chat.
-   **Correcting and other actions by chat.** If you say something saved is wrong, Kindred changes, moves or removes that entry for you. For a changed or removed reading, symptom or activity it keeps the old value and who changed it for 30 days, so that a mistake can be put back. It can also do what the app's buttons do, such as marking a check-up done, logging a medicine, adding a person or the Soft challenge. For steps that others see or that cannot be undone, it asks you first. Deleting a person, sharing, and account settings are only in the app.
-   **Noting symptoms by chat.** If you tell Ask Kindred how someone feels ("I have fever and headache"), it saves those symptoms in that person's symptom diary, the same as the **Log symptoms** button. It never saves symptoms from a report: if it read a report in the same answer, it asks you to confirm first. Your own words in the diary go through the same name removal as your questions before the AI reads them.
-   **Reminders by chat.** If you ask ("remind us to check Papa's BP every day at 8:30", "HbA1c in 3 months"), Kindred makes, changes, pauses or deletes that reminder, the same as the reminder buttons on the person's page, and at that time everyone who looks after the person gets the notification. If you ask it to remind the family now, it sends that notification to them. It does not change reminders in an answer where it read a report: it asks you to confirm first.
-   **What the AI receives.** Your question, with every name we hold for your family replaced by a relation label (for example "[Mother]") and phone numbers, email addresses and IDs removed. If a name is still found after that step, the question is not sent. It then searches the records of the people you look after: test results, readings, and the text of reports and connected notes, with your family's names removed. That text can show the name of the doctor or the lab. To answer, the AI may look again at a photo or a scan itself, which can show personal details printed on it, as in report reading above. It never gets file names, or the notes you type with a reading.
-   **Each person's notebook.** When you tell Kindred something lasting about a person (a goal, a habit, food, a like or dislike, a care detail, something to watch), it notes it in that person's notebook in one short line and tells you so. A changed goal replaces the old line; "forget that" removes it. Kindred saves only your own words from that message: never anything it read in a report (if it read one in the same answer, it does not save), never names, links, phone or ID numbers, and at most a few lines per message. Everyone who looks after the person sees the notebook in **What Kindred remembers** on the person's page and can add, change or delete a line, or delete it all; each line shows who added it. The Kindred chat of each of them uses it to fit answers to the person. It is kept on our server in its own file, encrypted like your records, and goes to the AI only with the question, like the chat. The notebook has a size limit; when it is full, Kindred merges or removes old lines before adding new ones.
-   **Long chats.** Kindred sends the AI your last 20 messages in a chat. Older messages are folded into a short summary by the same AI, after an answer is sent, so a long chat keeps its thread. The summary is private to you and kept like the chat.
-   **What we keep.** The chat, for 30 days, on our server (encrypted, like your records), so that Kindred remembers the conversation: a follow-up is sent to the AI together with your earlier questions and its earlier answers, still without names. So that the chat opens at once, the app (version 1.0.42 or later) also keeps your last messages of those 30 days, the photos in them and a message still waiting for a network on your phone: the text encrypted, the photos in the app's private storage that other apps cannot open. They go from the phone when you sign out or tap **Clear chat**. Nothing is saved in your browser. **Clear chat** (⋮ in the app, the button on the web) deletes it at once, with the photos and files that were not filed; filed reports and readings stay with their person. An answer you report with **Report this answer** is kept for 90 days to check it. See [How long we keep your data](#retention).
-   **Visit brief.** The brief's numbers come straight from your records and home logs, not from the AI. Only its short summary and the suggested questions for the doctor are written by the AI, in the same way as an answer on the Ask page.
-   **Where it runs, and choice.** The same as report reading above: an AI provider that may be outside India, and only if you turned AI reading on. With it off, the Ask page and the brief's summary say so instead of asking the AI; the rest of the brief still shows.

### Health files kept on GitHub {#connected}

-   **Only if you connect it.** In Profile, **Connect GitHub** opens GitHub, where you install the Kindred GitHub app on the repositories you choose. The app can only read their files; it cannot change them. You sign in to GitHub during that step so Kindred knows the repositories are yours. Kindred keeps only the installation's number and your GitHub user name; it keeps no GitHub password or long-lived key.
-   **What Kindred reads.** The first folder of each file's path names the person it is about (for example `mother-krishna`). Kindred matches the folder to a person you look after by name, without AI; a folder that matches no one, or two people equally, is skipped. In a matched folder, Kindred reads PDF and photo reports with the report reader (see [AI reading of reports](#ai)), and notes (`.md`, `.txt`) with the same AI provider, to add lasting facts to that person's notebook (see [Asking Kindred](#ask)). Other files are not opened. Reading needs AI reading turned on, as for an upload.
-   **What Kindred keeps.** The text of each report and note, with names removed (see [AI reading of reports](#ai)); the report's results and summary; and the notebook lines. The file itself stays on GitHub and is not stored by Kindred. Kindred fetches it from GitHub for a moment when you open the report, when it changes, when an earlier reading failed, or when Ask Kindred needs to look at a photo or a scan again.
-   **Staying up to date.** GitHub tells Kindred when files change, and Kindred checks once a night. A file you delete on GitHub: its report is deleted from Kindred after 24 hours.
-   **Who is told.** Reports read from GitHub do not send notifications to your family.
-   **Disconnecting.** **Disconnect GitHub** in Profile (or uninstalling the app on GitHub) stops all reading, removes the app from your GitHub account, deletes the text of your notes at once, and deletes the reports Kindred read from GitHub, with their text, after 24 hours. Notebook lines stay; you can delete them in **What Kindred remembers**. Your files on GitHub are not touched.
-   **Other people's files.** A repository can hold reports about people other than you. Connect only folders about people you look after and who would expect you to keep their reports in Kindred, as for an upload.

### Other AI apps you connect {#ai-apps}

-   **Only if you connect it.** You can add Kindred to another AI app you use, such as Claude or ChatGPT. That app sends you to a Kindred page, where you sign in and tap **Allow**. The page names the app and the website it returns to. Nothing is shared before you tap **Allow**.
-   **What that app can do.** It can read your family's reports (their text without names, and their results), home readings, symptoms, activities and reminders, to answer your questions there. The one thing it can save is a run you tell it about; that run shows in the **Activity** tab to everyone on Kindred, and it asks you before your first one. Apps you connected before 24 December 2026 cannot do this unless you connect them again. It cannot save anything else, and it cannot change, delete or send anything in Kindred. It sees people as "Mother", "Father" and so on, never their names. People who keep AI reading off for their own records are not read.
-   **Who decides what happens next.** What you read in that app is then held by the company that runs it, under its own privacy policy, not this notice. Kindred does not control what it keeps. Connect only an app you trust with your family's health information.
-   **Stopping it.** **Sign out everywhere** in Profile, or turning AI reading off, stops the app at once. The connection also ends by itself after 30 days; the app must ask you again.
-   **Turning it on needs AI reading.** The connection works only while AI reading is on for your account.

## 13. Using Kindred on WhatsApp {#whatsapp}

-   **Joining.** You message the Kindred WhatsApp number. We reply at once with a one-time link, in Hindi and English. You sign in with Google, type your WhatsApp number, then tap **Yes, it's me** in WhatsApp. Your number is linked only after these steps.
-   **A report sent before you join.** If you send a report before your number is linked, we keep only WhatsApp's reference number for the file and its type (PDF or photo), for 24 hours. We do not download the file, and we do not keep its name. When your number is linked within those 24 hours, Kindred fetches the file from WhatsApp and files it, so you do not have to send it again. After 24 hours the reference number is deleted.
-   **What our replies to a report contain.** The report's title, date and lab, a short summary with all numbers removed, the names of flagged results, and a link. Test values open only after you sign in to Kindred, so they stay out of your chat history.
-   **Asking Kindred on WhatsApp.** A message you type to the Kindred number (not a report) is a question for Ask Kindred, the same as in the app (see [Asking Kindred](#ask)), and only if you turned AI reading on; with it off, the reply says to use the app. The answer is short, and can contain test values and the names of the people you care for, because you asked for them. It goes to your WhatsApp only, through Meta's servers, and stays in your WhatsApp chat history until you delete it there. Under the answer, **Open in Kindred** opens the full chat; the question and answer are kept there for 30 days, like any Ask Kindred chat. Kindred answers only inside the 24 hours after your message.
-   **Voice notes.** A voice note you send to the Kindred number is a question too, only if you turned AI reading on. Kindred downloads it from WhatsApp and sends the recording, as it is, to an AI model (today Google's Gemini, reached through OpenRouter, on a route that promises not to keep or train on it) that writes down the words. Names in a recording cannot be removed first, as they are from typed questions. Kindred then deletes the recording at once: it is never stored or logged. The words written down are your question, kept like a typed one, and the reply starts with "You said: …" so you can see if Kindred heard you wrong.
-   **Reminders and the Sunday summary on WhatsApp.** On for every linked number; turn off **Send reminders on WhatsApp** in Profile, or send **STOP**, at any time. Each check reminder also comes on WhatsApp, with the person's first name and the check ("Krishan · time for Morning BP"). When a blood test that was out of range is due again, one message a week at most names the people (first names), the tests and the dates they were last done, never the value. On Sunday afternoon the week's summary: one line per person: what is new, such as how many BP readings were high, how many reports came, or an open doctor visit; or, in a quiet week, how many of their latest results are outside normal and the month they were last tested. It can also say which day of a Soft challenge you are on, or that someone in your challenge finished. Names, checks, counts and the names of flagged results only, never a reading or test value. It comes every Sunday. Kindred sends them as a WhatsApp template approved by Meta, or as a normal message if you wrote to Kindred in the last 24 hours, with an **Open in Kindred** button.
-   **Consent first.** Kindred files a report you send on WhatsApp only after you have agreed to this notice; until then it replies with a link to agree first. With AI reading off, a report you send is filed but not read, and the reply says so.
-   **Whose report.** With AI reading on, a photo or file goes to your Kindred chat (see [Asking Kindred](#ask)), which asks whose it is when that is not clear, and stays there 30 days. With AI reading off, Kindred asks whose report it is with buttons. If you tap **Someone else**, it keeps the report, asks the person's name and how they are related to you, adds them to your family (the same as **Add someone** in the app) and files the report for them. If you do not answer these buttons within 24 hours, the report is deleted.
-   **Stopping.** Send **STOP** at any time to unlink your number. Records you already sent stay in your account until you delete them.
-   **Changed number.** If WhatsApp tells us your number changed, or your number sends us nothing for 90 days, we unlink it. You join again from your new number.
-   **Language.** Kindred's first reply is in Hindi and English. After you sign in, its messages use your account's language (your phone's language, unless you choose another). Test names and values stay in English.
-   **Messages for a clinic.** If a clinic that uses Kindred sends you a prescription or report, Kindred sends you one WhatsApp message with a link to open it, only after the clinic confirms you agreed. If the clinic set a follow-up, Kindred sends one more WhatsApp message when the follow-up is due, with the clinic's name, the visit date and a new link, whether or not you opened the first one. If you opened it, the new link shows the record you already have (only to the people who look after that person), and the Kindred app reminds you too. No reminder is sent if the clinic removed you from its patient list, or already sent you a newer document. If the clinic sent only a follow-up, Kindred sends one WhatsApp message with the date of your next visit, and one more on that date, both with no link. The messages hold the clinic's name, a date and a link at most, never health details.

-   **The start message.** If you have added no report, reading or challenge yet, the Sunday message is instead one short message on how to start, with the first name of a person you added. WhatsApp counts it as a promotional message. It comes at most 3 Sundays for the same person, and not again until you add someone else. It goes only to people with a connected number and reminders on, who agreed to this notice on or after 5 December 2026. To stop it, tap **Stop promotions** under it, or send **stop promotions**: your reminders, the Sunday summary and your connected number stay as they are. We keep the time you stopped it, with your account. Kindred sends no other promotional message on WhatsApp, and none for anyone else.

## 14. Future changes {#changes}

When a new feature processes your data in a way this notice does not describe, we will:

1.  Update this notice to describe exactly what the feature does, what data it processes, where it runs, and what it returns.
2.  Ask you to consent again, specifically for that processing. You can refuse, and the feature will stay off for your account.

For other changes (e.g., adding a new feature, switching a service provider), we will update this notice and post the change date at the top. Material changes will be communicated by email and through an in-app prompt.

## 15. How to reach us {#contact}

For anything in this notice — questions, rights requests, grievances, corrections — write to:

**`kindred.health.app@gmail.com`**

For everything else (product feedback, bug reports, general questions), use the in-app feedback option once it ships, or the same email above.

* * *

## Appendix — for the developer wiring this in Phase 0.5

_This appendix is **not** part of the user-facing notice. Strip it from the in-app screen._

### Stable section anchors

These anchors are part of the contract. Don’t rename them — Phase 0.5 in-app deep links and any future settings cards will link to them.

-   `#who-we-are`
-   `#data-collected`
-   `#purposes`
-   `#legal-basis`
-   `#storage-location`
-   `#retention`
-   `#sharing`
-   `#your-rights`
-   `#exercise-rights`
-   `#childrens-data`
-   `#grievance`
-   `#ai`
-   `#ask`
-   `#whatsapp`
-   `#changes`
-   `#contact`

### Things that must be true before this notice is shown to any external user

The notice makes promises Kindred has to actually keep. Block Internal Testing publication (and all later tracks) until each of these is true:

1.  **`kindred.health.app@gmail.com` is a monitored inbox.** A 7-day acknowledgement and 30-day resolution SLA is stated; the inbox must reach Ajay reliably and have a triage process. (Tracker: Phase 0.5 r94 grievance contact row.) Phase 0.5 contact is Ajay’s personal Gmail; will swap to `privacy@kindred.in` when `kindred.in` is registered (R238).
2.  **Account deletion actually erases data, including S3 record bytes and all object versions.** _Done for files on the Kindred server (testing stage), 2026-09-30:_ `DELETE /auth/me` erases files and data 24 hours after the request. Still open: all object versions once files move to a versioned S3 bucket. (Tracker: Phase 0.5 r14 DPDPA hard-delete + r95 R12 S3 cascade rows.)
3.  **Per-record deletion erases all S3 versions, not just adds a delete-marker.** (Tracker: Phase 1.5 record-deletion + delete-version row.)
4.  **The in-app privacy notice screen is wired** — first-launch overlay + permanent link from Profile screen. (Tracker: Phase 0.5 r93 in-app privacy screen row.)
5.  **The web-based account deletion mechanism is live** — _done 2026-09-30:_ Profile → Delete my account on the web app (§9). Required by Google Play Policy for any app with account creation, and required for the §9 promise to be honest. (Tracker: Phase 0.5 R236 web-based deletion row.)
6.  **Consent is captured affirmatively** — a tap on a clearly-labelled control with the agreement stated next to it, not a pre-ticked checkbox or implicit consent from continuing to use the app. (DPDPA Section 6.) _Done 2026-09-30:_ consent screen in the app and web app (unticked "I agree"), stored per version; the API refuses everything else until then. _Changed 2026-10-05 (v0.13):_ the agreement line sits under every **Continue with Google** button and the tap is recorded as consent (version, AI choice, source); updates use a one-tap **Agree and continue** screen.
7.  **Patient-controlled creator-revocation is implemented** for Scenario A (when a patient self-claims their record). The §7 promise that “if you are the patient yourself, you can revoke any caregiver — including the person who originally added you — without their cooperation” is currently true for non-creator caregivers but needs to extend to the creator when Scenario A ships. (Tracker: Phase 1 R234 patient-controlled creator-revocation row.)
8.  **Consent for AI reading and for WhatsApp is captured** before any person outside the testing group uses Kindred (§12). Until then, AI reading is on for all testers. (Added in v0.4.) _Done 2026-09-30:_ AI reading is a separate unticked choice, enforced by the server for report reading, Ask and briefs; WhatsApp files nothing before consent.
9.  **Photos and scans are redacted before AI reading**, or the notice keeps saying they are sent as images (§12). OCR with in-code redaction is planned. (Added in v0.4.)

If any of these is not yet true when Internal Testing or any wider track is being considered, do **not** publish. Either complete the row, or revert the notice to “internal use only” and gate publication behind the dependency.

### Decisions deferred to a later notice version

These are honest gaps that will be filled when the corresponding feature lands. Don’t try to address them in this version — they don’t exist yet.

-   **AI processing description** — added in v0.4 (§12). Fresh consent is gating item 8.
-   **Doctor-side data flow** — added if/when a doctor surface ships, with the receiving-doctor’s data fiduciary status clarified.
-   **Cross-border transfers** — v0.4 names the three kinds of processing outside India (§5). A formal transfer section is needed before the notice reaches users outside the testing group.
-   **Significant Data Fiduciary (SDF) obligations** — DPDPA may classify Kindred as an SDF based on volume / sensitivity once external usage scales. If/when designated, add: DPO contact, periodic DPIA cadence, independent audit cadence.

### Things this draft deliberately does not promise

To keep the notice honest and avoid commitments Kindred can’t yet keep:

-   We do **not** promise a hardware security module, dedicated VPC, or single-tenant infrastructure. We use Oracle Cloud (backend) and AWS S3 (files) — both shared-tenant managed services in Mumbai.
-   We do **not** promise zero-knowledge encryption. Kindred’s backend can read uploaded files (this is required for any future AI feature; honesty is better than overclaiming).
-   We do **not** claim to be HIPAA-compliant. HIPAA is a US statute and does not apply. Indian frameworks (DPDPA, and where applicable Telemedicine Practice Guidelines 2020) are what we operate under.
-   We do **not** publish a specific incident-notification SLA in this draft. DPDPA Section 8(6) and Cert-In’s 6-hour reporting will be addressed in the incident-response runbook (Phase 2 tracker row); the in-app notice will reference the runbook once it exists.

### When to bump the version

-   v0.1 → v0.2 _(2026-05-08, applied)_: added Vitals data category; switched backend host narrative from “AWS managed” to Oracle Cloud + AWS S3 split; added SQLCipher encryption-at-rest commitment per ADR 027; added web-based account deletion mechanism per Google Play Policy (R236); clarified patient-controlled caregiver revocation (R227, with R234 for the creator-revocation extension); added gating-list items for r93, R236, R234.
-   v0.2 → v0.3: any further change to data categories, purposes, retention, or sharing before publication. Likely triggers: account-deletion stack (r14+r95+R236) lands, in-app screen (r93) wires up, push-notification content (R237 + r194 + r179-181) ships.
-   v0.3 → v0.4 _(2026-09-29, applied)_: AI reading of reports (§12), WhatsApp (§13), new processors (OpenRouter and model providers, TypeSafe, Meta), processing outside India, testing-stage file storage on the Oracle server, retention for readings and WhatsApp data. Markdown source moved into this repo.
-   v0.4 → v0.5 _(2026-09-30, applied)_: Asking Kindred and visit briefs (§12, #ask), questions not stored, language preference, one-time join links and WhatsApp invites/shares sent from the user's own WhatsApp (§2, §6, §7), language of WhatsApp messages (§13).
-   v0.5 → v0.6 _(2026-09-30, applied)_: deletion now hides at once, can be undone for 24 hours, then erases for good (In short, §6, §9); account deletion leaves an anonymous placeholder; web deletion is Profile → Delete my account instead of a planned URL.
-   v0.6 → v0.7 _(2026-09-30, applied)_: "Report this answer" on AI output (Google Play AI-generated content policy): what a report keeps and for how long (In short, §2, §3, §6, #ask).
-   v0.7 → v0.8 _(2026-09-30, applied)_: consent screen with an explicit "I agree" and a separate AI choice that is off unless ticked (§2, §4, §6, §12, #ask, §13); consent records and their retention; launch gates 6 and 8 done.
-   v0.8 → v0.9 _(2026-09-30, applied)_: database encryption (SQLCipher, AES-256) is live; backups use a separate key; testing-stage backups stay on the server for up to 14 days (§5).
-   v0.9 → v0.10 _(2026-10-01, applied)_: phone notifications (In short, §2, §3, §6, §7): push tokens, Google Firebase Cloud Messaging as a processor that sees ids only, what a notification shows, lock-screen behaviour, retention.
-   v0.10 → v0.11 _(2026-10-05, applied)_: app error reports (§2 Operational logs, §3, §4, §6): what a report holds, what it never holds, scrubbing, 30-day retention, legitimate-use basis.
-   v0.11 → v0.12 _(2026-10-05, applied)_: invites name the invited email address, and a masked form is shown to someone who opens the link with another account (§7); a join link's one-time code passes through Google Play when the app is installed from it (§7).
-   v0.12 → v0.13 _(2026-10-05, applied)_: signing in with Google is the agreement, stated under the button (§4, launch gate 6); AI reading is on for new accounts and can be turned off in Profile, earlier choices stay (§12); updates are agreed with one tap.
-   v0.13 → v0.14 _(2026-10-05, applied)_: the Ask Kindred chat is kept 30 days so follow-up questions have context; Clear chat, account deletion and deleting a person or report delete it (In short, §2, §6, #ask).
-   v0.14, edit _(2026-10-05)_: phone notifications also remind every caregiver when a home check is due; readings within limits come without sound; the 7-day reminder note (In short, §2, §3). No new data, purpose of a new kind or processor, so nobody is asked to agree again.
-   v0.14 → v0.15 _(2026-10-07)_: AI reading is a separate choice, asked before the first report, no longer on for new accounts at sign-in; the AI provider is named (Anthropic's Claude via OpenRouter); patients' sex is stored, filled from the relation (In short, §2, §7, §12). Everyone is asked to agree again; earlier AI choices stay.
-   v0.15, edit _(2026-10-08)_: the mic in Ask Kindred uses your phone's voice typing; Kindred gets only the text (#ask). No new data for Kindred, so nobody is asked to agree again.
-   v0.15, edit _(2026-10-08)_: Ask Kindred can save a BP or sugar reading you type (#ask). Same data, purpose and processors as the Log button and the chat, so nobody is asked to agree again.
-   v0.15 → v0.16 _(2026-10-08)_: symptom diary (In short, §2, §3, §6, §7, #ask): what is kept, why, for how long, and that Ask Kindred can save and read it. Everyone is asked to agree again with one tap; earlier AI choices stay.
-   v0.16, edit _(2026-10-08)_: phone notifications also tell the family when symptoms are logged (with sound for chest pain or breathlessness); a BP below 90/60 is very low (In short, §2, §3). No new data, purpose of a new kind or processor, so nobody is asked to agree again.
-   v0.16, edit _(2026-10-08)_: the web app's chat has the mic too; it uses the browser's voice typing and Kindred gets only the text (#ask). No new data for Kindred, so nobody is asked to agree again.
-   v0.16, edit _(2026-10-09)_: the WhatsApp message log notes when a first message came from the website's button, or a lab test guide's, never which test (§2). Kept 30 days like the rest of the log. No new purpose of a new kind or processor, so nobody is asked to agree again.
-   v0.16, edit _(2026-10-11)_: Kindred for clinics (§2, §3, §6, §7, §13): documents a clinic sends a patient (file and number kept until the link is used or 30 days), one WhatsApp message to the patient when the clinic confirms they agreed, check-up reminders, Book taps counted per clinic. Nothing changes for someone who never opens a clinic link, and a document joins a record only when the person opens the link and chooses to add it, so nobody is asked to agree again.
-   v0.16, edit _(2026-10-11, later)_: the Kindred Clinic app for clinic staff; **Book** removed (Kindred no longer counts taps or opens a clinic's WhatsApp); clinics see one more total, "came back after a reminder" (a count, never who). Clinics still get totals only, so nobody is asked to agree again.
-   v0.16, edit _(2026-10-20)_: Ask Kindred can make, change and stop reminders, and remind the family now (#ask). It uses the reminders you could already set on a person's page, for the same family, so nobody is asked to agree again.
-   v0.16 → v1.0 _(2026-10-27, applied)_: Kindred's operator and Data Fiduciary is now **Forge Consultancy** (§1), the organisation that publishes it on Google Play; the address to write to is `kindred.health.app@gmail.com` (In short, §9, §11, §15). Because the Data Fiduciary changes, everyone is asked to agree again.
-   v1.0, edit _(2026-10-28)_: clinic staff sign in with a username, a password and an authenticator-app code, no longer with Google; Kindred keeps their username, a scrambled password, an encrypted authenticator key and sign-in tries, and no longer their email address or Google account identifier (§2). Only clinic staff are affected, so nobody is asked to agree again.
-   v1.0, edit _(2026-10-29)_: doctor visits. A recent report with results that need a doctor opens one visit per person, with at most 3 reminders, closed by a prescription you confirm, by "nothing needed", or by a normal retest (§2). It uses the same reports and the same AI reading you already agreed to, so nobody is asked to agree again.
-   v1.0, edit _(2026-10-29)_: the AI is described by how it is reached (OpenRouter) and by its protections, no longer by one model maker's name, because Kindred may use different models over time (In short, §7, AI reading of reports). What is sent, what is removed first, and the no-keeping, no-training setting are unchanged.
-   v1.0 → v1.1 _(2026-11-01)_: each person's notebook (In short, §2, §3, §6, #ask): what Kindred notes and from what, who sees it and can change or delete it, its change history, how long it is kept; summaries of the older part of long chats. Everyone is asked to agree again with one tap; earlier AI choices stay.
-   v1.0, edit _(2026-10-31)_: the app's mic listens inside the chat, after asking once for the microphone permission (refused, it opens the phone's voice typing as before), and answers can be read aloud by the phone's own voice (#ask). Kindred still gets only the text, never the audio, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-01, later)_: documents a clinic sends (§2, §7, §13): with a follow-up, the file and number are kept until 7 days after the follow-up date (not only 30 days), and a patient who never opened the link gets one WhatsApp reminder when it is due. Only people who never opened a clinic link are affected, and they have no account, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-01, later still)_: a clinic's own patient list (§2, §7, §9): the numbers it sent documents to, a name its staff may add, and what it sent and when, kept for the clinic until it removes the patient, the patient asks, or the clinic leaves; a clinic sees whether each of its links was opened; tapping Send is the clinic's confirmation that the patient agreed. It concerns what clinics keep about people they already treat, not Kindred accounts, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-01, evening)_: clinic chats in the app (§2): a clinic whose document you opened appears as a chat with its documents, follow-ups and ready-made greetings (festival greetings at most weekly, closed-day notices, a birthday wish); a clinic's patient list may hold a date of birth. App only, no health details, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-04)_: a quicker WhatsApp start (§13, §6): the first reply is the sign-up link in Hindi and English (no language question); a report sent before the number is linked is kept only as WhatsApp's reference number for 24 hours (no file, no name) and filed once the number is linked; **Someone else** asks the person's name and relation in WhatsApp and adds them. AI at sign-in (In short, §12): for accounts made from today, the line under **Continue with Google** states AI reading, and the tap turns it on (off any time in Profile). Earlier accounts keep their choice, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-11)_: follow-up reminders from a clinic (§2, §13): the one WhatsApp reminder when a follow-up is due now goes to patients who opened the clinic's link too, to the number already in that clinic's patient list; not to anyone the clinic removed, nor after a newer document from it. Same message, same number and the same purpose the clinic set, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-11, later)_: a follow-up with no document (§2, §13): a clinic can send only a follow-up; the patient's number is kept until 7 days after it (at least 30 days) for two WhatsApp messages with the visit date, one now and one on the date, with no file and no link. The same kind of number, kept for the same purpose and time as a clinic document with a follow-up, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-15, later)_: Asking Kindred on WhatsApp (In short, §2, §12, §13): a typed WhatsApp message is a question for Ask Kindred; the short answer can hold test values and family names; the turn is kept in the Ask Kindred chat for 30 days. Replies to a report sent on WhatsApp still hold no values. Only people who choose to ask on WhatsApp, with AI reading on, are affected; the same AI provider and Meta process it as before, for the same Ask purpose, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-15, Sunday summary)_: check reminders and the Sunday summary on WhatsApp (§3, §13), only for people who turn on **Send reminders on WhatsApp**; names, checks and counts, never values. The summary can name an open doctor visit on WhatsApp for them. Only people who turn the switch on are affected, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-15, voice notes)_: voice notes on WhatsApp (§7, §12, §13): the recording goes to the AI provider to be written down, then is deleted at once; the words are kept as the question. Same processor (OpenRouter and the provider it routes to) and the same Ask purpose, only for people who send a voice note with AI reading on, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-15, shout-outs)_: reading notifications name who measured and carry a Thank button; the thank-you goes only to that person; who thanked whom is kept with the reading; the Sunday summary counts who measured or was active (§2). Data about the family's own actions, shown only to the family, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-16)_: WhatsApp reminders start on for every linked number (§13), including numbers linked before today; off in Profile or with **STOP**. Same reminders the person set, the same names, checks and counts with no values, through the same processor (Meta), so nobody is asked to agree again.
-   v1.1, edit _(2026-11-28)_: invites go by WhatsApp number (§2, §7); the number is kept with the join link until it is used or expires; "This is me" for everyone, with the record's creator confirming when the number does not match; a person's own card is merged into the record they claim (§7). Same purpose (sharing a family member's records), the number is deleted once used, and nothing new is sent to anyone else, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-28, challenges)_: Soft challenges (§2, §3, §6): only for people who join one; your own check-ins and points, shown to the people in your challenge by first name; no health records involved and no access given. Only people who choose to join are affected, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-29, GitHub)_: health files kept on GitHub (In short, §5, §7, #connected): only for people who connect a repository; Kindred reads matched folders in place with the same report reader and AI provider, keeps only what it reads, and fetches a file from GitHub when it is opened; GitHub is named as a processor. Only people who choose to connect are affected, and connecting is the choice, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-05, Sunday message)_: the Sunday summary comes every week, a quiet week too (counts and the month of the last test, §13); one start message on WhatsApp for someone who has added nothing yet (§3, §13), at most 3 Sundays, with **Stop promotions**. The start message is a new purpose, so it goes only to people who agree to the notice on or after this date; nobody who agreed earlier gets it on WhatsApp, so nobody is asked to agree again.
-   v1.1, edit _(2026-11-30, share my progress)_: a picture and a personal join link for Soft challenges (§3, §6). Nothing is shared until the person taps WhatsApp or Instagram; people invited by name are not shown to people who join by the link; no health records. Only people who choose to share are affected, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-09, other AI apps)_: you can connect Kindred to another AI app such as Claude or ChatGPT (§7, #ai-apps). It reads without names, cannot write, and needs your **Allow** each time you connect, so only people who choose it are affected and nobody is asked to agree again.
-   v1.1, edit _(2026-12-22, report text)_: Kindred keeps the text of each report and connected note, with names removed, so that Ask Kindred can search the reports themselves (In short, §6, §12, #ask, #connected, #ai-apps); Ask Kindred may look again at a photo or a scan. Before, for GitHub files, it kept only the results and summary. Same purpose, same AI provider, same server.
-   v1.1, edit _(2026-12-23, one chat)_: the app has one Kindred chat again, in place of one per person (§2, §3, #ask). Your earlier messages are joined into it. Same data, same purpose, same AI provider; it stays private to you and is kept 30 days, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-23, voice messages)_: the mic in the app's chat records a voice message, and the recording goes to the AI provider to be written down, as WhatsApp voice notes already do; it is never stored (§2, §7, #ask). Before, the phone's own speech service did this and Kindred got only the text. Answers are no longer read aloud. Same processor and the same Ask purpose, only for people who send a voice message with AI reading on, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-23, blood test reminders)_: one message a week for everyone you look after, in place of one per person (§2, §3, §6, §13); it is a message in your own chat and shows the last result there, never in the notification or on WhatsApp; "Stop reminding" is gone, each test is reminded 3 times at most. Same data, same people, same purpose, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-23, clinic sign-in)_: clinic staff sign in with the username and password Kindred gave them, with no authenticator code for now, and stay signed in until 1 year after the last use (§2). Kindred keeps no new data, and nothing changes for families, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-23, files a clinic sent)_: in the Kindred Clinic app, a clinic can open the prescriptions and reports it sent, until they expire, also after the patient has added them to Kindred (§2, §6, §7). They are the clinic’s own documents, which it already had. It sees nothing else of the patient’s, and deleting the document in Kindred ends it, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-24, Activity tab)_: a timeline of runs and finished Soft levels that everyone on Kindred sees by first name, with likes (§2, §3, §6, #ai-apps); a connected AI app can log your run there. No health records. It holds only what a person logs or finishes after the app has told them who sees it; everything from before stays private, so nobody is asked to agree again.
-   v1.1, edit _(2026-12-24, one leaderboard)_: everyone in the Soft challenge is on one leaderboard and sees each other's first name, level, days, points and streak; before, only the people in your own invites did (§2, §3, §6). People who were in the challenge before get one app notification that says so, and can leave the challenge at any time in **Challenges**, which erases it. If you like an entry in Activity, its owner is told your first name (§2). No health records.
-   v1.1, edit _(2026-12-24, your page and completed days)_: a tap on a name in Activity or on the leaderboard opens that person's page, with only what the person who taps could already see (§2, §3). The days you complete in the Soft challenge show in Activity to the people in the challenge, who already see your level and day on the leaderboard (§2, §3, §6). No health records, and nobody new sees anything about you, so nobody is asked to agree again. In the app, the choices this notice calls "in Profile" are now under **Settings** on your profile.
-   v1.1, edit _(2026-12-24, photos in the chat)_: photos and files you send in the chat or on WhatsApp go to the same AI model that answers you, and stay in the chat for 30 days; numbers from a photo are saved only after you saw them and answered; saved entries can be corrected by chat, with the old value kept 30 days (In short, §2, §6, §13, #ask). Same AI provider, same purpose, only with AI reading on, so nobody is asked to agree again.
-   v1.0 → v1.1, v1.2 …: any further changes; communicated via email + in-app prompt.
