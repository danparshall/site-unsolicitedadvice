# 20261217_yubikey_guide

**Date:** 2026-12-17
**Branch:** main
**Surface:** claude-code
**Machine:** Dans-MacBook-Pro
**Session:** Dan (pro, site-unsolicitedadvice, 20261217T1940, opus-5.5) · /Users/dan/.claude/projects/-Users-dan-code-websites-site-unsolicitedadvice/5daad6a9-08f7-4e16-ab58-bf7457f91803.jsonl · —

## Summary

Wrote and published a new guide, "How to set up a YubiKey without locking yourself out" (`_guides/yubikey.md`, live at `/yubikey/`), prompted by non-technical readers' questions about hardware security keys. The guide leads with the fact that adding a key is additive (old sign-in methods keep working until removed), then covers why keys beat SMS and phishing, the two-key rule, a general setup walkthrough, Microsoft's three meanings of "Microsoft password", using one key-protected account to sign in elsewhere, when to remove SMS, and the December 2026 elliptic-curve news.

Dan iterated on the draft in several rounds: the "save passkey on this device" trap (with a cropped Google screenshot), the PIN being password-like and unlocking the key rather than the sites, hot-plugging, the SIM-swap point, and the main-account sign-in trade-off. The draft was then revised against `dotfiles/writing/not-a-claude.md` and `VOICE.md` (bold removed, bullets turned into prose, setup lines and kickers cut, double spacing).

A research subagent checked Google's commitments on "Sign in with Google". Google's help page says it "doesn't use information or activity from Sign in with Google for ads or any other Google product", while its developer docs say "ads or other non-security purposes". This is company policy, not law; the EU Digital Markets Act probably doesn't cover sign-in, though that wasn't confirmed. Apple says it doesn't track which sites you sign in to.

## Topics Explored
- How FIDO2 keys protect against phishing and SIM swaps; PIN versus per-site credential
- Where passkey dialogs hide the external-key option (Google's "Use another device")
- Microsoft: Windows sign-in vs Microsoft account vs work account
- Sign in with Google: privacy promises, concentration risk, lockout risk
- How to phrase the Dec 2026 ECC disclosures for a general audience (drawn from `general-ai-abilities/agent-briefs/20261203_*` and `20261206_*`; not re-researched)

## Provisional Findings
- Google's Sign in with Google promise has two wordings; security use is clearly carved out. No source found on whether individual sign-in events are logged or for how long.
- The "Sign in with Google" email exposure (each site gets the real Gmail address) is separate from Google's promise; the guide mentions it only by contrast with Sign in with Apple's relay addresses.
- The firmware version at which YubiKey FIDO2 gained P-384 support was seen only in one secondary source, so the guide gives no version numbers.
- The Microsoft account menu path is from model knowledge, not checked live.

## Decisions Made
- New guide category `security`.
- Added `images/` and an `img { max-width: 100%; height: auto; }` rule to `fast.css`.
- Linked Canary's "Seeing the future" essay for physical preparedness.
- Excluded `docs` and `RESEARCH_LOG.md` from the Jekyll build so session records aren't served on the site (they remain visible in the public GitHub repo).

## Results
- Published guide: `_guides/yubikey.md` (commit 1e4dff9)

## Open Questions
- Whether the Microsoft menu wording matches the current account.microsoft.com.
- Whether to add an explicit sentence about sites receiving your real email via Sign in with Google.

## Later in the session (2026-12-17 to 2026-12-20)

The same session continued across several compactions and touched three sites.

**YubiKey guide (this repo).**
- Added a passkeys section (device vs hardware key) and a biometrics section.
- Changed "key" to YubiKey/hardware key throughout, and "Yubi" to "Yubico".
- Made all eight edits from a usability reviewer's slide comments (the untracked PDF in the repo root): pronoun fixes, a caption, testing in a private window, where SMS is listed, a shorter encryption note, registering both keys in the same sitting.
- Added a password-manager section ("e.g. 1Password, Bitwarden"), prompted by a reader's question. It says that a YubiKey on the password manager protects only the vault, which is defined in the text; each site needs the key added too; and the second step comes up rarely but is DEFINITELY worth it.
- Tightening pass: main text cut from about 2,800 to about 1,650 words, with detail moved to kramdown footnotes (styled in `fast.css`). The throat-clearing opener was replaced by stating the no-lockout fact directly.
- Commits: 010c26b, a355348.

**Canary Institute.**
- Updated the "Seeing the future" essay (Canada checklist, FEMA water figure, update note) on canaryinstitute.ai and in the Substack draft (post 228598313). Both link to `/yubikey/`; Dan still has to click Update in the Substack editor.
- Built a half-page neighborhood resilience flyer (Claude Design canvas), now six steps, with a QR code to the Substack essay.
- The flyer PDF is at `public/papers/neighborhood-resilience-flyer-2026-12.pdf` on the CI.ai site and listed on the `/pdfs/` leave-behinds page (site-canary-institute commits dbcab7d, 468410a).

**Burnham cash quote check (2026-12-18).**
A subagent searched, then I read the pages myself (copies at `/private/tmp/claude-501/s/979359994720/scratchpad/burnham/`, not durable):
- **The quote is real.** UK PM Andy Burnham (PM since 20 July 2026, per gov.uk) said on an LBC phone-in on 17 Dec 2026: "If it's about you know a few 10s or hundreds of pounds... it's wise. I would guess in any scenario to do that."
  - He was answering a caller scared of AI and cyber attacks, but his own words mention weather and cyber attacks, not AI or banks.
  - Source: https://www.lbc.co.uk/article/brits-hundreds-of-pounds-in-cash-emergencies-burnham-lbc-5Hjdpcz_2/
- **The bank example is separate.** At the G20 (LBC, 16 Dec, quoting Sky News) he gave "where a bank has a situation where people can't withdraw their money" as an example of a dangerous AI incident.
- **Weaker sourcing.** His "No, I'm not saying that... illustrative" reply and the No 10 "no need to withdraw cash" line appear only in the Express Gazette, which credits the Daily Mail. LBC itself just says he "appeared to dissuade" withdrawals.
- **No official figure.** The government gives no cash amount: Be Ready says three days of supplies, with cash "in case electronic payments or ATMs are disrupted" (quoted only via LBC). The Cabinet Office press release doesn't mention cash at all.
- **Viral framing.** The viral "withdraw... in case AI cyber attacks hit banks" merges the two remarks.
- **Related.** LBC reports the November DWP hack was "AI-enabled".

### Open items
- Substack: Dan to click Update on draft 228598313.
- The untracked reviewer PDF (`0cd45aeb-....pdf`) is still in the repo root. I left it untracked because it's someone else's comments and this repo is public.
- Whether to cite the Burnham quote in the essay or flyer (not done).
- From earlier: the awkward water sentence in the essay; kerning in the CI logo's text.
