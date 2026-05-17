# Privacy Policy

**Last updated: May 17, 2026**

This Privacy Policy explains what data Push Button Marketing ("the App," "we," "us") collects, how we use it, and the choices you have. We are a small team operating Push Button Marketing as a mobile app and related services.

## What we collect

We collect only what we need to make the App work.

### Account information
- **Email address and password** if you create an account.
- **Apple-issued ID** if you sign in with Apple. Apple sends us a stable identifier and, optionally, your name and email (which may be a private relay address Apple manages for you).
- **Anonymous identifier** if you use the App without creating an account. This is a randomly generated ID stored on your device and in our authentication provider so we can keep your work between sessions.

### Content you create
- The brand profile you enter (business name, industry, services, audience, tone, goals, optional website).
- Weekly plans, campaigns, content angles, emails, customer profiles, keyword strategies, and competitor entries you generate.
- Chat conversations with the in-app advisors.
- Workspace membership and role.

### Usage data
- Counts of generated items per metric (used to enforce the free-tier limit). We do not retain prompts, AI responses, or content in our analytics layer — only the count and timestamps.
- Crash reports if you opt in (we ship crash reporting in a later release; until then we do not collect this).

### What we do NOT collect
- We do not access your contacts, photos, microphone, camera, location, or calendar.
- We do not track your activity across other apps or websites.
- We do not sell your data. We do not run third-party advertising in the App.

## How we use it

- To run the App for you (saving your work, generating outputs, syncing between devices).
- To enforce free-tier limits and Pro entitlements.
- To respond to support requests if you contact us.
- To improve the product in aggregate (e.g., "how many users hit the campaign limit"). We do not read your content for this.

We do not use your content to train AI models. AI generation requests are sent to our model provider (Anthropic) on a no-training basis under their API terms.

## How we share it

We do not sell or trade your data. Limited sharing happens with the providers we use to run the App:

| Provider | What they receive | Why |
| --- | --- | --- |
| Supabase | Account, content, usage counters | Authentication, database, storage |
| Anthropic | The prompt + your brand context for each generation | AI generation |
| RevenueCat (when subscriptions are live) | A pseudonymous ID and your purchase status | Subscription management |
| Apple | Sign-In identity (only if you use Apple Sign In) | Authentication |

Each provider has its own privacy policy. We do not pass your data to anyone else.

## Where it is stored

Data is stored in Supabase's managed Postgres database. Backups and infrastructure are operated by Supabase. The App caches a copy of your most recent work on your device (AsyncStorage) so the App is responsive offline.

## Workspaces

If you join or are invited to a workspace, members of that workspace can see the work saved inside it (brand profile, plans, campaigns, content, emails, etc.) — except your chat conversations, which are private to you within a workspace. Workspace owners can remove members at any time. Removing a member does not delete their personal workspace.

## Your choices

- **Export your data.** Settings → Your data → Export as PDF. This produces a single document with everything saved in your active workspace.
- **Delete your account.** Settings → Danger zone → Delete account. This wipes your account, every workspace you own, and all saved work permanently. Workspaces you joined as a member continue without you. We cannot restore deleted accounts.
- **Sign out.** Settings → Sign out. Your work is retained; sign back in to access it.
- **Anonymous use.** You can use the App without creating an account. Your work is stored under an anonymous identifier and survives a sign-up upgrade.

## Children

The App is not directed to children under 13. We do not knowingly collect information from anyone under 13.

## Changes

We will post any changes to this policy on this page and update the "Last updated" date. Material changes will be surfaced in the App.

## Contact

Questions about this policy: hello@pushbuttonmarketing.app
