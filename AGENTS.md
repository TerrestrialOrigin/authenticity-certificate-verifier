# Certificate verifier — agent guide

This repo holds the **certificate verifier** for the Open Creator Standard (OCS): it checks certificates of
authenticity submitted to it (a scanned QR code, a certificate number or an uploaded file) against the artist's own
registry and signing key. One shared npm package, the verifier core plus an embeddable web component, is wrapped three
ways:

- a **standalone web app**;
- a **WordPress plugin**, which also hosts the artist's public records, certificate statuses and public key on their own
  domain, so the artist's domain anchors their identity;
- our **hosted service**.

## Ground rules

- **The standard owns the rules.** Record formats, signatures and certificate checks come from
  `@terrestrialorigin/open-creator-standard`. Never reimplement them here. Depend on a published version, never a
  relative path or a lasting `npm link` (a temporary link while debugging is fine).
- **One core, thin wrappers.** Verification logic lives once, in the shared TypeScript package. The app, the WordPress
  plugin and the hosted service only adapt it to their surroundings.
- **Open source.** Everything here is MIT (`LICENSE`), except the WordPress plugin wrapper, which carries its own
  `GPL-2.0-or-later` licence file and plugin header, as the WordPress.org directory requires. MIT code may be bundled
  into the GPL plugin; never the other way round. Every dependency must be MIT-compatible (MIT, ISC, BSD, Apache-2.0
  in the npm core and app; GPL-compatible in the plugin).
- **No logic in PHP.** The WordPress plugin's PHP only does plumbing: routes that serve the artist's identity, records
  and status list with the right headers, uploads from the registry app, settings, and a shortcode or block that embeds
  the web component. Verification, in the public page and in the admin screen alike, runs the npm package in the
  browser. Signing never happens on the WordPress server.
- **Never trust what was submitted.** A file, a printed certificate or a QR code's target is a claim, not evidence.
  Verify against the artist's canonical registry and published key, and say plainly what was and wasn't checked.
- **Network behind a seam, with SSRF checks at fetch time:** HTTPS only, resolve the host and refuse private or
  loopback addresses, cap response size and time.
- **Planning goes through OpenSpec** (`openspec/`, `/opsx:*` commands). No code without a change's artifacts.
- **Shared machine.** Other agents and projects run on this machine. Never kill processes by broad name match, and
  scope any dev server or test run to its own port.

## Packages

None yet: the first OpenSpec change plans them.

## Modern Web Guidance

This project uses [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance) (MWG). Baseline target:
**`widely`** (set in `.mwgrc`, where telemetry is off).

For any task that writes or changes HTML, CSS or browser-side JS/TS (or touches accessibility, Core Web Vitals, forms or
front-end security), before writing code:

1. **Search:** `npx -y modern-web-guidance@latest search "<2–5 word generic query>"`, once per capability.
2. **Retrieve:** `npx -y modern-web-guidance@latest retrieve "<id>[,<id>]"` for the matching guides plus the broader
   discipline guide (`html`, `css`, `js`, `forms`, `accessibility`, `performance` or `security`). Read saved temp files
   in full.
3. **Implement** following the guides, including fallbacks for features above the Baseline target.
4. **Verify** the code against the guides and name them in the summary. A change's `design.md` lists the guide ids
   consulted under Decisions.

**Major rework → ask the user first.** If following a guide would mean rewriting working code outside the task's
scope, replacing a library or UI pattern in use, changing a public API, an unrequested visible redesign, or roughly
doubling the change, stop and ask before doing it. Finish the in-scope work meanwhile.
