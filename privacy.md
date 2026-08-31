---
layout: default
title: Privacy Policy
---

# Privacy Policy — Last One Pays

**Last updated: 31 August 2026**

Last One Pays is operated by **Catalyst Growth SG Pte. Ltd.** (Singapore).
This policy describes what the app collects, why, who can see it, and how long
it is kept. It describes the app as it actually behaves.

## The short version

- Your live location is shared **only** with the friends in a meetup you joined,
  and **only while that meetup is running**.
- Sharing stops automatically when the meetup ends. There is no always-on
  tracking.
- Location history is deleted automatically after 7 days.
- We do not sell your data, we do not use it for advertising, and we do not
  track you across other apps or websites.

## What we collect

**Account.** If you sign in with Apple, we receive a stable identifier for you
and, if you choose to share it, your name and email address. Apple's Hide My
Email is supported; if you use it we never see your real address.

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
| Location points | Deleted 7 days after the meetup ends; in all cases within 14 days of being recorded. Deletion runs automatically as a scheduled job. |
| Meetup records, chat, tab history | Kept while your account exists, so your history works. |
| Account | Until you delete it. |

## Deleting your account

You can ask us to delete your account and everything associated with it by
emailing **sharveenkumar@gmail.com** from the address on the account. We will
delete it within 30 days. Deleting your account deletes your meetups, messages,
location history and tab records.

## Where your data is stored

On servers in **Singapore**, operated by Supabase (Amazon Web Services,
ap-southeast-1). If you use the app from outside Singapore, your data is
transferred there.

## Processors we use

| Processor | Purpose |
|---|---|
| Supabase (AWS Singapore) | Database, authentication, realtime updates |
| Apple | Sign in with Apple, in-app purchase, crash reports via TestFlight/App Store |
| LiveKit | Voice chat transport, once voice chat is enabled in the app. Audio is carried live and is never recorded or stored. |
| OpenFreeMap | Map imagery. Map tile requests do not carry your account identity. |

## Children

The app is not directed at children under 13, and we do not knowingly collect
personal information from them. If you believe a child has provided us with
personal information, contact us and we will delete it.

## Your rights

Depending on where you live you may have the right to access, correct, export
or delete your personal data, and to object to certain processing. Email
**sharveenkumar@gmail.com** and we will respond within 30 days. Under
Singapore's Personal Data Protection Act, you may also withdraw consent for our
collection and use of your data; note that the app cannot function without
location sharing during a meetup.

## Changes

If we change this policy in a way that materially affects you, we will say so
in the app before the change takes effect.

## Contact

Catalyst Growth SG Pte. Ltd., Singapore — **sharveenkumar@gmail.com**
