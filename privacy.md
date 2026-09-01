---
layout: default
title: Privacy Policy
---

# Privacy Policy — Last One Pays

**Last updated: 1 September 2026**

Last One Pays is operated by **Catalyst Growth SG Pte. Ltd.** (Singapore).
This policy describes what the app collects, why, who can see it, and how long
it is kept. It describes the app as it actually behaves.

## The short version

- Your live location is shared **only** with the friends in a meetup you joined,
  and **only while that meetup is running**.
- Sharing stops automatically when the meetup ends. There is no always-on
  tracking.
- Your meetup history, including the route you took, is **kept until you delete
  your account**. We do not delete it on a schedule.
- We do not sell your data, we do not use it for advertising, and we do not
  track you across other apps or websites.

## What we collect

**Account.** When you set up a profile you choose a display name, a unique
@handle and a mascot, and you may add your phone number. Your handle and
display name are how friends recognise you, and they are visible to people you
share a meetup or group with.

**Your password.** Accounts are protected by a password you choose. We never
see it in plain text — it is hashed by our authentication provider (Supabase)
using industry-standard algorithms, and no one at Last One Pays can read it.

**Your phone number.** This is the one piece of data we handle with extra care,
so here is exactly what happens to it:

- It is stored so that friends who already have your number can find you.
- **It is never shown to another user.** Not in search, not in a group, not in
  a meetup. No screen in the app displays anyone else's number.
- Alongside it we store a one-way scrambled version (a SHA-256 hash). Contact
  matching uses only the hash — see *Finding friends* below.
- Giving us your number is optional. The app works without it; you simply
  won't be discoverable that way.

We do not currently verify phone numbers by SMS, which means a number in a
profile is claimed rather than proven. We will add verification before the app
leaves testing.

**Location.** While a meetup is live, the app sends your position to our server
so the other people in that meetup can see how far away everyone is and who
arrives last. The app requests "While Using the App" access only. It does not
collect your location when no meetup is running.

**Meetup content.** The meetups you create or join, the venue and time, the tab
amount and label, and chat messages you send in a meetup. Once voice chat is
enabled, we also record the fact that you joined a voice room — never the audio
itself.

**Purchases.** Ghost Mode is a one-time purchase handled entirely by Apple. We
never see your payment details. We only see whether your Apple account is
entitled to the feature.

**Diagnostics.** Crash reports and basic technical diagnostics, so we can fix
crashes. These are not used to build a profile of you.

## Finding friends

Two ways, and neither one hands your address book to us.

**By handle.** You type someone's @handle and we return their display name,
handle and mascot — nothing else.

**From your contacts.** If you tap "check my contacts", the app reads the phone
numbers on your device, scrambles each one on the phone with a one-way hash,
and sends only those hashes. We compare them against the hashes of numbers our
users have given us, and return the handful that match.

What this means in practice:

- Your contacts are never uploaded. We receive scrambled values we cannot
  reverse into phone numbers.
- We do not store the hashes you send. They are used to answer the one question
  and then discarded.
- You learn only about people whose numbers you already had.
- Contacts access is optional and asked for only when you tap that button. You
  can say no and still use every part of the app.

## Who can see your location

Only the other accepted participants of a meetup you are in, and only while that
meetup has the status *countdown*, *live* or *grace*. This is enforced in the
database itself with row-level security, not merely hidden in the app: a request
for another group's location is rejected by the server.

Joining a meetup requires the meetup's invite code. Knowing or guessing a
meetup's internal identifier is not enough to see anything.

If you use **Ghost Mode**, your position is hidden from the other participants
for the duration of the window. It remains visible to you, and it is still
recorded on the server.

## How long we keep it

| Data | Retention |
|---|---|
| Location points | Kept for as long as your account exists, so past meetups stay replayable. There is no automatic expiry. |
| Meetup records, chat, tab history | Kept while your account exists. |
| Account, handle, phone number | Until you delete your account. |

We are telling you this plainly because it is the most sensitive choice in this
policy. Your location history is a record of where you have been, and we keep
it. If that is not acceptable to you, delete your account — that deletes the
history with it, and it is the only control that does.

## Deleting your account

You can ask us to delete your account and everything associated with it by
emailing **sharveenkumar@gmail.com**. We will delete it within 30 days.
Deleting your account deletes your profile, handle, phone number, meetups,
messages, location history and tab records. Your handle is released and becomes
available to someone else.

## Where your data is stored

On servers in the **United States** — Supabase running on Amazon Web Services in
Northern Virginia (`us-east-1`). If you use the app from outside the United
States, including from the UK, the EU or Singapore, your personal data is
transferred to and stored in the United States.

## Processors we use

| Processor | Purpose |
|---|---|
| Supabase (AWS, United States) | Database, authentication, realtime updates |
| Apple | In-app purchase, crash reports via TestFlight/App Store |
| LiveKit | Voice chat transport, once voice chat is enabled in the app. Audio is carried live and is never recorded or stored. |
| OpenFreeMap | Map imagery. Map tile requests do not carry your account identity. |

## Children

The app is not directed at children under 13, and we do not knowingly collect
personal information from them. If you believe a child has provided us with
personal information, contact us and we will delete it.

## Your rights

Depending on where you live you may have the right to access, correct, export
or delete your personal data, and to object to certain processing. Email
**sharveenkumar@gmail.com** and we will respond within 30 days.

If you are in California, you may request access to or deletion of your personal
information and are entitled not to be discriminated against for exercising
those rights. We do not sell or share personal information as those terms are
defined by the CCPA.

If you are in the UK, the EU or Singapore, note that your data is stored in the
United States and that we retain location history indefinitely rather than on a
schedule. You can withdraw consent at any time by deleting your account; the app
cannot function without location sharing during a meetup.

## Changes

If we change this policy in a way that materially affects you, we will say so
in the app before the change takes effect.

## Contact

Catalyst Growth SG Pte. Ltd., Singapore — **sharveenkumar@gmail.com**
