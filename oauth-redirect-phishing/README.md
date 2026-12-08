# OAuth Redirect Phishing

Indicators from Island Security Research's investigation into phishing that uses
genuine Microsoft and Google authorization URLs to redirect users to attacker-registered
addresses.

Companion to [The Link Says Microsoft. The Destination Does Not.](https://www.island.io/blog/the-link-says-microsoft-the-destination-does-not)

## Dataset

[`client-ids-2026-11.csv`](client-ids-2026-11.csv) holds 291 distinct OAuth
client IDs. The blog post explains how each group was found.

| Column | Description |
| --- | --- |
| `client_id` | Microsoft Entra application ID or Google OAuth client ID |
| `tier` | `A` and `B` stronger evidence, `C` candidates. The 31 `A` and `C` rows with status `consent UI observed` are listed in addition to the 212 suspected registrations counted in the blog post. Other groups: `public` (historical IDs from earlier reporting), `google-twin` (Google client IDs), `fingerprint` (matched by a kit URL marker), `chain` (inner apps in a redirect chain), `recheck` (identified in early November) |
| `snapshot_status` | Result of the status check. `live (sign-in page)` means Microsoft's sign-in page still loaded for the ID, not that the phishing page was reachable. Other `live` values record a different check for that group. `gone` and `AADSTS` values mean Microsoft returned an error for the ID |
| `status_checked` | Month of the status check (`2026-11`) |

## Handling

Indicators are a dated snapshot and go stale as new apps are registered. Validate an
ID against your own application traffic before enforcing a control, and treat `C`
rows as leads for review. A listed ID is not evidence that any account was compromised.

The dataset excludes target addresses, personalized URLs, publisher tenant identities
and victim data.
