# Privileged Intent Evidence

This page supports the Discord privileged-intent review for Devin Guardian.

## Guild Members

Devin Guardian listens for Discord member join, leave, and update events. It creates access-controlled moderation records for:

- joins and account-age context;
- voluntary departures versus staff kicks or bans;
- nickname, server-avatar, membership-screening, and role changes;
- attribution of staff role changes through Discord audit logs;
- active Discord safety signals that require moderator review.

These features require the Guild Members intent because Discord does not send the relevant real-time member events without it.

The public review description intentionally contains no live server screenshots, user
identifiers, message content, or internal moderation data. The implementation can be
demonstrated directly to Discord Trust & Safety through a confidential review channel
if visual confirmation is required.

## Message Content

Devin Guardian reads message content and attachment metadata to provide:

- real-time external Discord invite detection and removal;
- repeated image-based scam detection and removal;
- records of message edits, deletions, and bulk deletions for authorized moderators;
- incident context for Discord AutoMod actions;
- in-memory, private staff reports from access-controlled Discord log channels;
- user-requested documentation assistance and aggregate sentiment summaries.

Interactions alone cannot replace passive moderation because harmful or deleted messages must be evaluated when they are posted or changed, without requiring the author to invoke a command.

The public review description intentionally contains no live server screenshots, user
identifiers, message content, or internal moderation data. The implementation can be
demonstrated directly to Discord Trust & Safety through a confidential review channel
if visual confirmation is required.
