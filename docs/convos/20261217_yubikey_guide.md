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
