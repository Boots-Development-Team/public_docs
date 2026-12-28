# Privacy Policy

**Effective date: December 28, 2026**

This policy explains what information is collected when you use this Discord bot (referred to as "the bot"), why it is collected, and what you can ask us to do with it. It applies to the bot's stored data and to the AI features it provides.

If you do not agree with this policy, please do not use the bot.

## 1. Who operates the bot

The bot is operated by its developer. The developer is the sole data controller for the information described in this policy.

**Contact:** r3tr00_ on Discord (`889871287453888532`)

## 2. What information we collect

We only collect what the bot needs in order to run, to moderate, and to power the features you use.

### Information Discord provides to us
When you interact with the bot, Discord supplies us with identifiers and metadata such as your user ID, username, server ID, channel ID, and the IDs of the messages you send. The bot does not receive your IP address or your email address.

### Information you deliberately give the bot
If you use these features, the content you provide is stored:

- **Quotes** — the message text you attach to a quote
- **Reminders** — the reminder text and the time you set
- **To-dos** — the task text you save
- **Server tags** — the text content of tags created
- **AFK status** — the reason you give for being away
- **AI conversations and memories** — the messages you send to the AI features, summaries the bot generates to keep long conversations coherent, and long-term notes the bot records about you

### Moderation information
The bot reads moderation channels to help track staff actions. This can include the name of the moderator, the person or account being actioned, the reason given, the punishment applied, and any notes or proof attached when a claim is reviewed. These records contain whatever free text staff wrote, and are treated as sensitive.

In addition, the bot's automated moderation reviews messages in monitored servers for scams, phishing and other rule-breaking content. When a message is flagged, an encrypted snippet of the flagged message is kept with the review record so staff can investigate it before deciding on a report.

### Activity information
To operate statistics and moderation tools, the bot records activity metadata. This includes which commands were used, reaction, voice and typing activity, join and leave events, nickname changes, role changes, message activity such as whether a message had attachments or embeds, and automod matches.

Activity records themselves capture identifiers, timestamps and event types. Message text is handled separately, as described in the next section.

### Invite used when you join a server
When you join a server where the bot has permission to read the server's invites, the bot works out which invite link was used by comparing invite use counts before and after you joined. It stores the invite code (or the server's vanity URL), the ID of the member who created the invite, the time you joined, and how sure it is: exact, ambiguous or unknown. If more than one invite could have been used, or the bot cannot tell, it records "ambiguous" or "unknown" and does not guess or assign an invite. Where the bot lacks the permission to read invites, nothing is recorded for that server.

### How quickly you first act after joining
The bot works out how long it took from your most recent join to your first message, command, reaction and voice join in each server. This is calculated from the activity records described above when it is needed. It is not stored as a separate record.

### Moderation profile: message text, replies, mentions and writing style
Taking part in a community server where the bot is used includes this moderation tracking. It is not opt-in. It covers messages members post in those servers. It does not cover direct messages, or messages sent by bots, webhooks or Discord itself. For each message, the bot records:

- **Message text:** the text of the message, stored encrypted. If you edit or delete a message, the bot also keeps the original text as it was before the edit or deletion, so staff can see what was said.

- **Reply and mention relationships:** which message and member a message replied to, and which members or roles it mentioned, with the server, channel and time.
- **Writing-style information:** numerical measurements computed from the message text when it is received. They include how often common words are used; punctuation, capitalisation and emoji habits; word and message length; common abbreviations and informal spellings; and a non-reversible fingerprint of character patterns. These measurements are combined into a writing-style profile for each member.

Stored message text is decrypted only temporarily, in memory, when it is needed for moderation review, an investigation, alt-account analysis, safety detection or preparing training data. Decrypted text is not written to storage.

During a safety review or investigation, authorised staff may also view messages directly from Discord in the servers where the bot is present, including messages the bot never stored (for example, ones sent before it joined). These are only fetched when they are linked to a case or review, every view is recorded in the access log, and they are not stored unless staff add them to a safety case as evidence.

This information forms part of a long-term moderation profile. It is used to help staff identify when one person operates several accounts (alt accounts) or evades a ban, and it feeds the advisory risk and alt-account analysis described below. If you leave the community servers or stop posting in them, no new information of this kind is collected about you.

### Attachments, links, threads and other message details
For messages in monitored servers, the bot also records:

- **Attachments:** the file name, type and size, and a digital fingerprint (hash) of the file. The bot does not keep the file itself.
- **Links and embeds** that appear in messages.
- **Thread and forum posts.**
- **AutoMod events**, meaning when Discord's AutoMod acts on a message.
- **How a member joined a server**, as described in the invite section above.

### Safety detection
The bot automatically analyses messages and conversations in monitored servers to detect safety risks. This includes patterns across a whole conversation and between pairs of members. The risks it looks for are grooming and other risks to minors, sexual harassment and sexual content, threats and violence, self-harm, sharing of personal information, extremism, scams and harassment.

To better protect minors, the bot uses age signals that members share, such as a stated age or an age role.

The bot also checks images attached to messages in monitored servers. An image is downloaded from Discord's servers into memory, scored by a classifier for sexual content, and discarded straight away. For smaller images it may also read any text inside the image (English and Spanish) and check that text for scams, personal information and sexual content. Only scores, labels and the file's fingerprint are kept. The image and the text read from it are never stored, shown to staff in alerts, or used for training.

Links in messages are checked against public lists of malicious sites, against lists of IP-logging services, and for lookalikes of Discord, Roblox and Steam addresses. Short links are followed from the bot's server, never from your device, to find where they lead. Invite links are looked up with Discord to see which server they point to. No member information is sent to the sites or lists involved.

The results are alerts for human staff to review. The bot does not take any automatic action based on them. They are estimates and can be wrong. Where a conversation has been flagged, NVIDIA-hosted AI models may be used to review it, as described in section 5.

### Safety cases and evidence
When a safety concern is raised, relevant records (for example messages, moderation records and the details described in this section) may be copied into a protected safety case. Safety cases use tamper-evident fingerprints so changes can be detected, and every access is recorded in an access log.

### Roblox account links
If you link a Roblox account, the bot stores that link and any verification status associated with it, along with moderation history tied to the Roblox account.

For a Roblox account that you have linked and verified, the bot also keeps a cached copy of the account's public Roblox profile: the account creation date, previous usernames, the groups the account belongs to with its rank in each, and a badge count (up to 100). This data comes only from Roblox's public, unauthenticated web APIs. The bot does not read the account's friends list, game activity or online presence, and it does not fetch this data for accounts that are not linked and verified. The copy is refreshed at least every 7 days, and again when a staff background check is run on you.

### Usage counters
If you use the AI features, the bot keeps a per-day count of how many AI messages you have used, so that daily limits can be enforced.

### Risk scoring
To support staff investigations, the bot computes advisory risk and anomaly scores for members from the records described above. These scores are estimates derived from activity metadata, moderation history, and the moderation profile described above. The inputs can include the numeric invite, join-timing and Roblox profile values described in this section, such as how many of an inviter's earlier invitees were later banned or kicked, or the age of a linked Roblox account. They are accompanied by a numerical summary of the inputs used, and are never used to take an action automatically.

The bot also looks for patterns across accounts to protect members: it compares new members with accounts that were banned or locked out to spot people returning on new accounts, watches for coordinated raids (bursts of joins, copied messages, mass mentions), notices when contact between an adult and a minor grows over time, and works out how closely each member is connected to accounts already flagged by staff, through replies, invites and shared Roblox groups. It stores the resulting scores and matches, not new message content. Like the other scores, these are estimates that only alert human staff; they never lead to automatic action.

## 3. How we use your information

We use collected information to:

- Provide the features you request, such as reminders, to-dos, quotes, tags and AI replies
- Enforce daily usage limits and prevent abuse of AI features
- Support moderation, including reviewing moderation claims and maintaining records of staff actions
- Detect safety risks, especially to minors, and keep evidence when a safety concern is raised
- Report concerns where someone's safety is at risk, as described in section 5
- Detect alt accounts and ban evasion, by comparing activity patterns, reply and mention relationships, writing style, the invite accounts joined with, how quickly accounts first acted after joining, and public Roblox profile data (account age, previous usernames and group overlap with blacklisted groups) between accounts
- Produce statistics about activity
- Protect the operation and security of the bot
- Comply with valid legal obligations and Discord's platform rules

We do not use your information for advertising or profiling for advertising. Automated and AI-generated output — such as moderation flags, background checks, investigations and risk scores — is advisory: it is reviewed by staff, and moderation actions that affect you are carried out by staff, never by an automated system alone.

**Training.** Stored server message text, moderation decisions and moderation records may be used to train and evaluate the bot's own safety-detection models. Training data is pseudonymized (user IDs are replaced), encrypted in transit and at rest, and processed on hardware controlled by the bot's operator. It is deleted after each training run, and only the trained model is kept. Public research datasets are also used. Your AI conversations with the bot's AI features are **not** used for training. The writing-style profile is only used to compare accounts during moderation investigations and alt-account checks.

Where required by applicable law, we rely on your consent for features you opt into and on our legitimate interests in operating, moderating and securing the bot. The moderation tracking described in section 2 is part of participating in the community under the Terms of Service and this policy, and relies on our legitimate interest in moderating the community. It does not rely on consent. You can stop it at any time by leaving the community servers or no longer posting in them.

Safety detection, safety cases and evidence, and reporting rely on our legitimate interests in protecting members, especially minors, and on legal obligations where they apply.

## 4. Encryption

Content that could contain your words — stored message text (including the original text of edited and deleted messages), AI conversations and memories, quotes, reminders, to-dos, tag content, AFK reasons, moderation reasons and notes, flagged message snippets used for moderation review, command parameters, and matched automod content — is encrypted with industry-standard authenticated encryption before it is stored.

Identifiers, timestamps, counters, event types, scores, status values and numerical moderation-profile measurements are **not** encrypted, because they are needed for lookups and comparisons. Encrypted content is decrypted only temporarily, in memory, when it is needed.

Encryption keys are kept separately from the stored data and access to them is limited to the developer. If the keys are lost, encrypted content cannot be recovered.

## 5. Who else can see your information

- **Discord.** The bot operates on Discord and receives the information Discord provides in order to function. Your use of the bot is also subject to Discord's own Privacy Policy and Terms of Service.
- **NVIDIA.** AI features are provided using AI models hosted by NVIDIA. When you use an AI feature, the messages you send, any attachments you ask the bot to describe, and — for the investigation and background-check tools — summaries of stored records, message text of the members being investigated, and public data may be transmitted to that provider so the feature can work. NVIDIA-hosted models may also be used to review conversations flagged by safety detection, in which case the flagged conversation may be sent to that provider. When staff use the AI-assisted investigation tool, safety case material (including uploaded evidence), records of the members being investigated, and the content of public web pages and documents linked in the case may also be sent to that provider. Images are only sent after they pass a check for sexual content; images that may contain sexual content are never sent. This information is sent for the purpose of completing your request or the safety review only, and may be processed on servers located outside your country.
- **Search.** Web-search tools run through a search service operated for the bot, which forwards queries to public search engines to return results. Queries are sent only when a search feature is used and are not used for profiling.
- **GitHub.** Encrypted backups are stored with GitHub as a service provider, as described in section 6.
- **Safety reporting.** Where there is a risk to a child or to someone's safety, or where the law requires it, we may report concerns and share relevant evidence with Discord Trust & Safety, Roblox, child-protection organisations and law enforcement. Child sexual abuse material is never kept; it is reported through the proper channels.
- **Service providers and legal authorities.** We may disclose information if we believe in good faith that it is required by law, necessary to protect the safety of the bot, its users, or the public, or necessary to comply with a valid legal process.

We do not sell your information. We do not share it for anyone else's marketing.

## 6. Data retention

We keep information for as long as the bot is operating and the information is needed for the purpose it was collected, and we review the information we hold periodically so it is not kept longer than needed.

- Activity records, AI conversations, AI memories, quotes, reminders, to-dos, tags, and moderation records are retained until you or a server administrator request deletion.
- Per-day AI usage counters accumulate one entry per day you use the AI features; entries are kept only while needed to enforce daily limits and are pruned as they age.
- Moderation records and the moderation profile (stored message text including the original text of edited and deleted messages, reply and mention relationships, and writing-style information) have **no fixed retention period**. They are kept for as long as needed to maintain the community's moderation record, using these criteria:
  - they are kept while you participate in the community, and afterwards as part of the community's moderation history;
  - they are deleted when you make a valid deletion request under section 7, unless we are legally required to keep them.
- Safety case evidence has no fixed retention period: it is kept until a developer deletes the case. Cases on hold cannot be deleted. A short record that a case existed, who deleted it and why is kept after deletion. Records of people who are subject to a safety case can be placed on hold. See section 7 for what that means for deletion requests.
- Attachment files are not kept, only the metadata and fingerprint described in section 2.
- Training data is deleted after each training run. Only the trained model is kept.
- Invite attribution records (invite code, inviter, join time and confidence) are kept for 12 months from the join and then deleted automatically.
- The cached public Roblox profile is refreshed on a schedule while the account stays linked, and is deleted 90 days after you unlink the account.
- Join-to-first-action timing is calculated on demand from activity records, so it is kept exactly as long as those records are kept and has no separate retention period.
- The bot takes a backup of its database every day. Each backup is a full copy of the database. Backups are encrypted, kept for up to 14 days and stored with GitHub as a service provider. Access to backups is limited to the developer.

Because backups are retained, information deleted on request may still be present in backups until they age out, which takes up to 14 days. Backups are not restored for ordinary operation.

## 7. Your choices and rights

Depending on where you live, you may have rights to access, correct, export, or delete personal information we hold about you, and to object to or restrict certain processing.

You can exercise these rights by contacting us. In particular you may ask us to:

- Provide a copy of the information we hold about you
- Correct information that is inaccurate
- Delete information we hold about you
- Delete information held for you within a server, where you have the authority to request that

If you are the subject of a staff background check or investigation carried out with the bot, you can exercise these same rights for the information compiled about you.

To request deletion of information tied to a specific Discord account, provide the account's user ID and state clearly that you want the data deleted. If you are not the account holder, we will ask you to demonstrate that you are a server administrator for that account before acting.

Requests to see or delete your information also cover your moderation profile: your stored message text, reply and mention relationships where you were the author or the member replied to or mentioned, and your writing-style information. They also cover your invite attribution records (as the member who joined or as the inviter) and your cached public Roblox profile.

You may object to the moderation tracking described in section 2 by contacting us, and we will consider your objection. Because this tracking is part of participating in the community, you can also stop it yourself by leaving the community servers or no longer posting in them. Information already collected is then kept under the criteria in section 6 unless you ask us to delete it.

**Held data.** Records of people who are subject to a safety case can be placed on hold. We do not delete held data on request while the hold is still needed to protect people's safety, or to establish, exercise or defend legal claims. This is allowed under Article 17(3)(e) of the GDPR. Once the hold is no longer needed, a deletion request can be carried out.

Deletion is carried out by the operator rather than automatically, and is limited to information associated with a single account. It does not remove records that are the operator's own actions, such as entries the operator made as a moderator.

We will verify requests before acting on them. We will acknowledge requests promptly and complete them as soon as reasonably practicable. We may decline a request where we are legally required to retain the information.

## 8. How we protect information

- Sensitive content is encrypted at rest as described in section 4.
- Access to stored data, encryption keys and configuration is limited to the developer.
- The bot's internal automated tooling is restricted from accessing secrets, credentials, logs and backups.
- Where the bot's automated tooling queries stored data, encrypted fields are withheld from the result rather than being exposed.

No method of transmission or storage is completely secure. We take reasonable steps to protect data, but we cannot guarantee absolute security.

## 9. Children

The bot is not directed at children under 13, and we do not knowingly collect information from children under 13. Discord sets its own minimum age requirement for using its platform, and users are responsible for complying with it. If you believe a child under 13 has provided information to the bot, contact us and we will delete it. Many members of the communities where the bot is used are teenagers, which is why safety detection places particular weight on protecting minors, as described in section 2.

## 10. Changes to this policy

We may update this policy as the bot changes. The effective date at the top of this page shows when it was last changed. If a change materially affects how information is used, we will make that apparent through the bot's normal channels.

## 11. Contact

Questions, requests and complaints about this policy or about your information can be sent to:

**r3tr00_ on Discord — `889871287453888532`**