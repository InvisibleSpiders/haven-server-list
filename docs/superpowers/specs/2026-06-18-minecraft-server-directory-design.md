# Minecraft Server Directory Design

## Overview

Build a trust-first marketplace where Minecraft server owners can advertise servers and players can find active, relevant servers to join. The public experience prioritizes accurate status, strong filters, fair discovery, and clear separation between sponsored placement and organic ranking.

The full v1 platform includes:

- Public server directory with dense filters.
- Server profile pages with voting, reviews, status, and owner content.
- Owner accounts, server ownership verification, listing management, and Votifier setup.
- Automated Minecraft server pinging with strict offline hiding and archival.
- Hybrid voting that supports anonymous vote rewards while giving accounts stronger trust.
- Trust-based review/comment moderation.
- Sponsored premium carousel plus bundled premium profile/customization perks.
- Admin tools for moderation, listing review, abuse review, and ownership disputes.

## Product Principles

1. The directory should show servers players can actually join.
2. Sponsored visibility must be obvious and separate from organic ranking.
3. Owners should have enough tools to present their servers well, but profile freedom should scale with trust and premium status.
4. Voting should be low-friction for players while still resistant to abuse.
5. Server ownership and risky edits should be verifiable and auditable.
6. Archived servers should not be deleted, but they should not pollute the public directory.

## Public Directory

The main discovery page uses a dense directory layout with compact rows and a strong filter panel. This supports fast comparison while still letting each server show a little personality.

Each server row includes:

- Server icon or compact banner.
- Server name and short tagline.
- Online/offline state.
- Current and maximum player count.
- Supported versions.
- Region/location.
- Server type and tags.
- Vote count or vote momentum.
- Rating summary.
- Uptime indicator.
- Quick actions: view profile, copy/join address, vote, save if signed in.
- A short "why this matched" hint when filters are active.

The top of the directory includes a clearly labeled sponsored carousel. Sponsored servers do not receive hidden priority in the organic list.

## Filters

V1 filters should support:

- Region/location: global, continent, country, or coarse hosting region.
- Server type: Survival, SMP, Creative, Factions, Skyblock, Minigames, Anarchy, Hardcore, Roleplay, PvP, PvE, Economy, Modded, Vanilla, Network, and custom approved tags.
- Supported versions: exact versions and version ranges.
- Minecraft edition: Java, Bedrock, or cross-play.
- Online status.
- Player count range.
- Language.
- Whitelist status.
- PvP rules.
- Monetization style, such as free-to-play, cosmetic store, paid ranks, or no paid perks.
- Modded/vanilla.
- Offline-mode/cracked status as an internal policy flag. V1 should hide this as a public filter unless admins explicitly allow those listings.
- Rating range.
- Uptime range.
- New servers.
- Established servers.
- Premium/sponsored visibility only when explicitly requested.

Filters should be URL-addressable so players can share filtered views.

## Ranking

The default organic ranking uses a discovery mix rather than pure popularity. The score should consider:

- Current online status.
- Match quality for active filters and search.
- Vote momentum, not only lifetime votes.
- Review quality and rating confidence.
- Uptime and recent reliability.
- Listing freshness.
- Server age on the platform.
- Report history and moderation status.
- New-server discovery boost with strict limits.

When a player applies clear filters, relevance should outrank general popularity. Offline, hidden, and archived servers do not appear in normal results.

Ranking should be explainable at a high level but not expose exact weights that would make gaming easy.

## Server Profiles

Each server has a profile page with:

- Name, icon, banner, tagline, and join address.
- Live online status and player count.
- Supported versions and edition.
- Server type, tags, rules summary, region, and language.
- Long description.
- Screenshots or gallery.
- Community links.
- Vote action and reward notes.
- Rating and reviews.
- Owner replies to reviews.
- Status history summary.
- Last verified and last pinged timestamps.
- Owner announcements if enabled.

Profile customization is tiered:

1. New servers use a structured profile with fixed sections.
2. Established servers can unlock light customization based on platform history and trust.
3. High customization is reserved for premium subscribers as part of the bundled premium plan.

Required trust and status information stays visible on all profile tiers.

## Accounts

Visitors can browse without an account.

Accounts unlock:

- Saved servers.
- Ratings and review comments.
- Vote history.
- Profile identity.
- More trusted vote signals over time.
- Owner tools if the user owns or manages servers.

Owner accounts require:

- Account creation.
- Email verification.
- Minecraft server-control proof before full listing control.

Server-control proof can use one or more methods:

- Temporary verification token in the server MOTD.
- DNS TXT record.
- Other supported endpoint or plugin-based proof in later versions.

Owners can invite additional managers after ownership is verified. Manager roles should be permissioned and auditable.

## Listing Publication

Listing publication uses a hybrid review model.

New owners, unverified owners, suspicious submissions, ownership-sensitive changes, and risky profile edits enter the review queue. Trusted owners can publish ordinary low-risk edits immediately.

Examples of risky changes:

- Server IP or hostname changes.
- Ownership transfer.
- Votifier endpoint changes.
- External link changes.
- Major category/tag changes.
- Profile content flagged by automated moderation.
- Sudden premium placement changes on a previously suspicious listing.

Admins can force review, suspend listings, revoke customization, remove premium placement, or require re-verification.

## Automated Ping And Archival

The platform pings every listed server on a schedule and records status checks. State transitions are strict because the directory should prioritize joinable servers.

Suggested public lifecycle states:

- `online`: recent successful ping.
- `degraded`: intermittent failures or abnormal responses.
- `offline`: repeated failed checks.
- `hidden_offline`: sustained outage; hidden from normal public results.
- `recovery_watch`: still being checked during the recovery window.
- `archived`: no longer checked frequently and not visible publicly until owner action.

Behavior:

1. Ping visible servers every 5 minutes.
2. Mark a server `offline` after 3 consecutive failed checks.
3. Move a server to `hidden_offline` after 30 minutes of sustained failed checks.
4. Continue periodic recovery checks every 30 minutes for up to 3 days.
5. Restore automatically if the server recovers during the recovery window, with a temporary reliability penalty if needed.
6. Fully archive after 72 hours without a successful recovery check.
7. Require owner reactivation and any needed re-verification to return from full archive.

Status checks should record reason categories:

- Timeout.
- DNS failure.
- Connection refused.
- Protocol mismatch.
- Malformed response.
- Rate limit or internal worker failure.
- Unknown error.

Archived servers are not deleted. Owners can see archived listings, edit/fix them, and request reactivation.

## Voting And Votifier

Voting is hybrid.

Visitors can vote without an account by entering a Minecraft username. Logged-in users can also vote, save history, and build trust. The platform applies cooldowns and abuse checks using:

- Server ID.
- Minecraft username.
- IP/device signals.
- Account ID when available.
- Vote frequency.
- Behavior patterns.

Votifier setup uses a guided wizard. Owners enter:

- Host.
- Port.
- Public key.
- Optional token/service settings if needed.

Before enabling delivery, the platform sends a test vote. The owner should see whether the test succeeded and what to check if it failed.

Vote flow:

1. Visitor opens vote page.
2. Visitor enters Minecraft username.
3. Platform checks cooldowns and abuse signals.
4. Platform records the vote.
5. Ranking signals update.
6. Platform sends the vote payload to the configured Votifier endpoint.
7. Visitor sees success or a clear reward-delivery warning.

If Votifier delivery fails, the website vote can still count, but the visitor should be told that server-side reward delivery may be delayed or unavailable. V1 should show concise delivery success/failure status to owners, but advanced retry diagnostics can wait.

## Premium

V1 uses a bundled premium subscription.

Premium includes:

- Eligibility for the sponsored carousel.
- High profile customization.
- Enhanced profile media or sections.
- Better owner analytics.
- Premium badge or label where appropriate.
- Additional owner tools that do not compromise ranking fairness.

Premium placement must be clearly labeled. Premium does not silently override organic ranking.

## Reviews And Comments

Ratings and review comments require an account.

Moderation is trust-based:

- Established accounts can publish immediately unless automated checks flag the content.
- New, suspicious, or low-trust accounts require review before public display.
- Owners can reply publicly, but owner replies are labeled.
- Users can report reviews.
- Admins can hide, restore, or remove reviews and comments.

Review trust should consider account age, vote history, prior moderation history, report patterns, and suspicious bursts.

## Admin Tools

V1 admin tools include:

- Pending listing queue.
- Risky edit queue.
- Review/comment moderation queue.
- Report queue.
- Vote-abuse review.
- Server ownership dispute handling.
- Offline and archived server monitoring.
- Premium placement management.
- User suspension.
- Listing suspension.
- Customization entitlement management.
- Audit logs.

Admin actions should be explicit and logged because ownership, payment, ranking, and moderation disputes can affect real server communities.

## Data Model

Core entities:

- `User`
- `OwnerProfile`
- `ServerListing`
- `ServerVerification`
- `ServerStatusCheck`
- `ServerStatusState`
- `Vote`
- `VotifierConfig`
- `Review`
- `ReviewReport`
- `SavedServer`
- `PremiumSubscription`
- `SponsoredPlacement`
- `CustomizationEntitlement`
- `ModerationCase`
- `AuditLog`

Server listings should separate structured filtering fields from profile presentation fields. This keeps search reliable and moderation manageable.

## Main Pages

Public pages:

- Server directory.
- Server profile.
- Vote page.
- Vote confirmation/failure page.
- Login/signup.
- Saved servers.
- Account profile.

Owner pages:

- Owner dashboard.
- Create listing wizard.
- Server verification flow.
- Profile editor.
- Votifier setup wizard with test vote.
- Status history.
- Vote stats.
- Review management and owner replies.
- Premium subscription page.
- Archived listing and reactivation flow.

Admin pages:

- Moderation dashboard.
- Pending listing review.
- Risky edit review.
- Reports.
- Vote abuse.
- Ownership disputes.
- Offline/archive monitor.
- Premium placements.
- User/listing actions.
- Audit log.

## Failure Handling

Ping failures should be recorded with specific reason categories and timestamps. Public copy should stay simple, while owner/admin views can show more detail.

Votifier failures should not silently fail. Visitors should know when reward delivery may not have succeeded, and owners should see concise setup/status messages.

Suspicious behavior should create moderation signals rather than silently blocking everything. This applies to voting spikes, review spikes, repeated failed verification, sudden listing edits, malicious links, impersonation, and premium abuse.

## V1 Scope

Full v1 includes:

- Public server directory.
- Dense filter system.
- Dense directory layout with compact server personality.
- Server profiles.
- Visitor browsing without account.
- User accounts.
- Saved servers.
- Owner accounts.
- Email verification.
- Minecraft server-control verification.
- Hybrid listing review.
- Automated ping and strict archive lifecycle.
- Voting with anonymous username support.
- Guided Votifier setup with test vote.
- Account-required ratings and reviews.
- Trust-based review moderation.
- Sponsored carousel.
- Bundled premium subscription.
- Customization tiers.
- Owner dashboard.
- Admin moderation tools.

Out of scope for v1:

- Fully advanced Votifier diagnostics and retry inspection.
- A marketplace for buying individual add-ons.
- Highly flexible profile page builders for non-premium servers.
- Native mobile apps.
- Real-time chat or forums.
- Complex cross-server reward integrations beyond Votifier vote delivery.

## Implementation Notes

- Exact ranking weights should be private configuration, with public explanations limited to high-level factors.
- Payment provider selection should happen during implementation planning.
- The platform should be designed so filter fields and server tags can evolve without database rewrites.
