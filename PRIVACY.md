# Devin Guardian Privacy Policy

**Effective date:** December 28, 2026  
**Last updated:** December 28, 2026

Devin Guardian is a Discord community operations and moderation application. This policy explains what Discord API data the application accesses, why it is used, where it is processed, how long it is kept, and how users can request access, correction, or deletion.

## 1. Scope and operator

This policy applies to the Devin Guardian Discord application (application ID `1356921123714891857`) and its features inside the Discord servers in which it is authorized to operate.

Devin Guardian is operated by its development and moderation team. Users can contact the operator through the private support or moderation channels in the Discord server where the application is installed. Requests involving personal data should not be posted in a public channel.

## 2. Data the application accesses

Depending on the feature being used, Devin Guardian may access:

- **Server and member data:** Discord user IDs, usernames and display names, server nicknames, roles, account creation time, server join and leave events, membership-screening state, moderation state, Discord safety signals, and relevant audit-log information.
- **Message data:** message content, message and channel IDs, author ID, timestamps, edits and deletions, embeds, attachment names, types, sizes and Discord-hosted URLs, components, reactions, and Discord AutoMod results.
- **Interaction data:** slash-command input, buttons, forms, feedback choices, and the identity of the user invoking a staff or community workflow.
- **Operational data:** delivery status, error details, event IDs, timestamps, and other information needed to keep the application reliable and secure.

The application does not request or use Discord presence data such as online status, client platform, or current activity.

## 3. Why the data is used

The application uses the data only to provide the following Discord-server functions:

- Record member joins, departures, profile or role changes, timeouts, kicks, bans, and relevant Discord safety signals for authorized moderators.
- Detect and respond to abusive content, external invite spam, repeated image-based scam patterns, impersonation attempts, and other server-safety incidents.
- Record message edits, deletions, bulk deletions, and Discord AutoMod actions so authorized moderators can investigate incidents.
- Produce private staff reports from moderation logs that are already retained in Discord.
- Run support, documentation, showcase, ambassador, and other community workflows requested by users or staff.
- Produce aggregate community-sentiment summaries from public server channels.
- Let specifically authorized staff members read and search messages from public server channels, including with an AI assistant they connect, to answer questions, support members, and moderate.
- Secure, maintain, troubleshoot, and improve the reliability of the application.

Devin Guardian does not use Discord API data for advertising, data brokerage, eligibility decisions, or sale or licensing to third parties.

## 4. Message-content processing and AI

Message content is processed when necessary for moderation, incident logging, support workflows, documentation assistance, authorized staff reading of public channels, and aggregate sentiment reporting.

For documentation assistance and sentiment reports, a minimized and redacted subset of relevant text may be sent to a configured AI inference service provider acting on the operator's behalf. Author IDs are excluded from sentiment-analysis requests. Discord attachment files are not sent to the AI provider by the sentiment feature, and Discord attachment URLs are not sent as AI training data.

Specifically authorized staff members can connect their own AI assistant to a read-only service of the application. Through it, the assistant can read messages that members posted in **public channels**, meaning channels and public threads that every server member can view. This includes the message text, author name and ID, time, reactions, replies, and attachment names and links. Access is limited to a fixed list of staff accounts, requires a current moderation permission, and is checked on every request. It never includes private channels, private threads, direct messages, moderation log channels, or diagnostic files that the application identifies. Likely secrets are redacted. The assistant cannot post, moderate, or change anything through this service.

Discord message content is **not used to train, fine-tune, or develop machine-learning or AI models**. AI services are used only to generate the requested response or aggregate report, or to help authorized staff read public channels as described above. Staff members who connect an assistant must use one that does not train on this content.

## 5. Storage and retention

Devin Guardian minimizes off-platform storage:

- Recent message snapshots used to attribute edits and deletions are held only in process memory, for no more than 24 hours, and are bounded to 10,000 entries.
- For authorized staff reading, messages from public channels are held only in process memory, for up to 90 days and at most 50,000 messages. They are not written to the application's database or logs. A message is removed from this memory when it is deleted in Discord or when its channel stops being public, and all of them are lost when the application restarts.
- Staff log reports are built in memory and delivered privately through Discord. The generated report file is not written to the bot server.
- Moderation and audit records are normally delivered to access-controlled Discord log channels and remain subject to the server's moderation and retention practices.
- If Discord repeatedly rejects delivery of a log event, a redacted recovery record may be written to a restricted, bounded dead-letter file on the bot host. The file is capped at 10 MiB with one rotated copy and is reviewed and deleted when it is no longer needed for recovery or compliance.
- Minimal operational state, such as report timestamps, message IDs, active Discord safety-signal user IDs, and signal expiry times, may be stored on the bot host. Active signal records are removed when the signal is no longer active.

API data is deleted or anonymized when it is no longer necessary for the approved functionality, when Discord requires deletion, when the application stops operating, or following a valid user request unless retention is required by law or necessary to establish or defend a security or moderation action.

## 6. Data sharing and service providers

Data may be processed by:

- **Discord**, to receive events and deliver bot responses, moderation records, and private reports.
- **The application's hosting provider**, to run the application and its restricted operational storage.
- **A configured AI inference provider**, only for the limited documentation-assistance or aggregate-sentiment purposes described above.
- **The AI assistant that an authorized staff member connects**, only for the messages from public channels that the staff member asks it to read. That assistant's provider processes and retains them under the terms that apply to the staff member's account.

Service providers receive only the data reasonably necessary to perform their function. Devin Guardian does not sell Discord API data, share it with advertising networks or data brokers, or permit service providers to use it for their own purposes.

Data may also be disclosed when required by applicable law, to protect users or the service from an immediate security threat, or when a user expressly directs the operator to do so.

## 7. User choices and requests

Because message and member processing supports server-wide moderation, safety, and audit functions, an individual user cannot opt out of those essential functions while participating in a server where Devin Guardian is active.

Users may request access, correction, or deletion of off-platform data associated with their Discord user ID by contacting the server's moderation team through a private support or moderation channel. The request should include the Discord user ID needed to locate the data. The operator may verify the requester's identity before acting.

Leaving the server stops future collection from that server, except for moderation or security records that remain necessary and permitted under Discord's terms and applicable law.

## 8. Security

The operator uses reasonable administrative and technical safeguards designed to prevent unauthorized access, alteration, disclosure, or loss. These include access-controlled Discord channels, restricted host access, least-privilege bot permissions, redaction of likely secrets, bounded local storage, restricted file permissions, and monitoring of delivery failures.

No system can guarantee absolute security. If an incident materially affects Discord API data, the operator will investigate, remediate, and notify Discord and affected users when required.

## 9. Children

Devin Guardian is not directed to children under 13 or below the minimum age required to use Discord in their jurisdiction.

## 10. Changes to this policy

This policy may be updated when the application's functionality or data practices change. The public page will show the current effective and last-updated dates. Material changes will be communicated through an appropriate Discord server channel or application notice when required.

