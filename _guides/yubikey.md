---
title: How to set up a YubiKey without locking yourself out
category: security
summary: Adding a YubiKey gives you a new way in, and the old ones keep working. Setup, the two-YubiKey rule, and when to delete SMS codes.
---

<p class="abstract">
A YubiKey (or other hardware "security key"; I'm not affiliated with Yubico but they have a good reputation) is the best protection most people can get for their online accounts.  The setup instructions are scattered across every website you use, and most of them skip the fact that makes the whole thing much less scary, so I'll start with that.
</p>

### Adding a YubiKey doesn't remove anything

When you add a YubiKey to an account, you're adding a new way to sign in.  Your password, your text-message codes and your authenticator app all keep working as before, until you go back and remove them yourself.  It's like getting a second key cut for the same front door.

So you can't lock yourself out by adding a YubiKey.  The risky step is removing the old methods, and you'll do that on purpose, weeks from now, once you trust the YubiKey.

### Why bother?

Most break-ins don't take any real hacking.  Someone sends you to a fake website that looks like the real one, you type your password and your code into it, and they use them on the real site a few seconds later.  Text-message (SMS) codes have an extra problem: criminals can talk your phone company into moving your number to their SIM card, and after that your codes go to them.  A SIM-swap attack can happen even if **you** make no mistakes at all, someone just needs to know your phone number!

A YubiKey stops both.  It checks the web address itself, so on `micros0ft-login.com` it won't answer at all, however convincing the page looks (you don't have to spot the fake).  The YubiKey is a physical object, so someone on the internet can't copy it; they'd need it in their hand plus your PIN.  And there's no code to type or read aloud, so a scammer on the phone has nothing to talk you out of.

### Passkeys on your phone or laptop vs. on a hardware key

A "passkey" can live in two places: on your phone or computer (often synced through your Google, Apple or password-manager account), or on a hardware key like a YubiKey.  Both kinds stop fake websites, because a passkey only works on the real site's address.

The difference is what happens when someone gets into the device.  A passkey on your laptop is only as safe as your laptop.  If malware gets in, or someone steals the laptop and gets past the lock screen, or someone takes over the account that syncs your passkeys, they can use your passkeys too.  AI models are now finding security holes in every major operating system, so I don't assume ANY computer or phone is safe.

A hardware key keeps its secrets on a separate chip that won't hand them over, not even to the computer it's plugged into, and it does nothing until a person physically touches it.  Malware can't copy the secrets off it, and an attacker on the other side of the world can't press the button.  (Malware could still misuse a session you've already signed into, so keep your devices updated anyway.)  That's why this guide puts your passkeys on the YubiKey.

### Why not use your fingerprint?

Some hardware keys (and most phones) let you unlock with a fingerprint instead of a PIN.  Your fingerprint never leaves the hardware key, so websites never see it, but it's still a poor secret.  You leave copies on every glass you touch, many countries take them at the border, and in 2015 hackers stole the fingerprints of 5.6 million people from the US Office of Personnel Management, which keeps the files on security-clearance applicants.  If someone steals your YubiKey, a PIN is something they have to guess, but your fingerprint is something they might be able to copy.  You can't change your fingerprints once they leak, and someone can press your finger to a sensor while you're asleep or held down.  Facial recognition is only marginally better.

As the saying goes in security circles, biometrics are a username, not a password: they say who you are, but they can't keep a secret.  So get the regular YubiKey and use a PIN.

### Always have two YubiKeys

Register at least two YubiKeys on every account (a third if you're prone to losing things).  One lives on your keyring, the other somewhere safe at home, like a desk drawer.

If you register only one YubiKey and lose it, you fall back on whatever other sign-in methods are still on the account.  Once you've removed those (see below), losing your only YubiKey can mean losing the account permanently, because many services have no way to let you back in.  I still think that's the right trade.  Permanent lockout is rare, and a second YubiKey makes it rarer, while people get robbed through phished passwords and hijacked phone numbers all the time; that's going to get much, *much* worse in the coming months.

So when you add a YubiKey to an account, add both of them right then.  If you tell yourself you'll add the spare later, you won't.

### Setting it up on an account

Every website words this differently, but the steps are nearly always the same.

1. Sign in to the account normally, on a computer.
2. Find the security settings.  Look for "Security", "Sign-in & security", "2-step verification", or "Login settings".
3. Look for an option called "Security key", "Passkey", or "Add a new way to sign in".

   Be careful here.  When you choose "passkey", most sites (and Windows, and phones) steer you toward saving it on the computer or phone you're using right now, and that's the big obvious button.  The option for your YubiKey is usually smaller, greyer, and vaguely worded: "Use another device", "Use a security key", "External security key", or tucked under "More options".  On Google, for example, the big blue "Create a passkey" button saves it to this computer, and the pale "Use another device" button next to it is the one you want.

   ![Google's "Create a passkey for your Google Account" pop-up. A large blue "Create a passkey" button saves the passkey to this computer; beside it, a pale "Use another device" button is the option for a hardware security key.](/images/google-passkey-use-another-device.png)

   *Google's pop-up.  "Use another device" puts the passkey on your YubiKey, which is what you want.*

   This matters because a passkey saved on your laptop turns your laptop into the thing that unlocks your accounts.  Anyone who steals your laptop and gets past its lock screen gets your accounts too.  A passkey on the YubiKey stays on the YubiKey.  If you click the big button by mistake and end up with a passkey on your laptop, delete it from the account's list and add the YubiKey instead.
4. Plug in the YubiKey (or tap it to your phone, if it's an NFC model) when asked, and touch the metal contact when it blinks.
5. If asked, set or enter the YubiKey's PIN.  The name is misleading: it doesn't have to be a number, and it can mix letters, numbers and symbols like a password.

   The PIN unlocks the YubiKey itself.  You set it once, it's stored on the YubiKey, and websites never see it.  Once unlocked, the YubiKey uses the real secret, a super-strong password it makes up for each website, which never leaves it and which you never see or type.  So the PIN only has to stop someone who has physically stolen your YubiKey, and the YubiKey enforces that by locking itself after a handful of wrong guesses (resetting it wipes it).  That's why the PIN can be something memorable.  Use the SAME PIN on both YubiKeys, since the bigger danger is forgetting the PIN on the spare you touch once a year.
6. Give the YubiKey a name, like "Keyring key" or "Home key".
7. Repeat steps 3 through 6 with your second YubiKey.
8. Check and test it.  The account's list of security keys should now show both names, "Keyring key" and "Home key" (that's why you named them).  Then open a private window (Incognito in Chrome, Private Browsing in Safari or Firefox), sign in with the first YubiKey, and close the window.  Open a fresh private window and do it again with the second.  A private window starts out logged out and doesn't share your computer's "remember me", so a site can't skip asking for the YubiKey.  Just signing out and back in often isn't a real test, because many sites remember your computer.  Do this on each account before moving on.

You can plug and unplug the YubiKey whenever you like.  There are no files on it to corrupt and no "eject" step, because your computer treats it as a simple input device, a lot like a keyboard with one key.  If you pull it out in the middle of setup, that attempt fails, and you plug it back in and try again.

Start with your email account.  Almost every other site sends its "reset your password" link to your email, so whoever controls your email can get into nearly everything else.  Then do your bank, your password manager if you use one, and anything with money or medical records.

### Let your main account do the work

You don't have to put a YubiKey on every site you've ever signed up for.  For most people the simplest safe setup is to protect one main account (usually Google, Microsoft or Apple) with the YubiKeys, and then use the "Sign in with Google" (or Microsoft, or Apple) button everywhere else that offers it.  Every one of those sites is then protected by your YubiKey, and there's one fewer password to reuse or forget.

This puts a lot of eggs in one basket, but your eggs are mostly there already, since your email can reset the password on nearly every other site anyway.  The new risk is getting locked out of the main account, because then you're locked out of everything that signs in through it.  That's one more reason for two YubiKeys and printed recovery codes.

I HATE giving Google a list of every site I use, and I do it anyway, because with AI-assisted hacking getting cheaper by the month, a stolen password is the bigger danger.  For what it's worth, Google does promise in writing that it "doesn't use information or activity from Sign in with Google for ads or any other Google product" ([Google's help page](https://support.google.com/accounts/answer/12921417)).  Google still knows which sites you've linked (you can see the list under "Third-party connections" in your Google Account), and that promise is company policy rather than law.  Apple goes further and says it "does not track what apps or websites you sign in to or when" ([Apple's page](https://www.apple.com/legal/privacy/data/en/sign-in-with-apple/)), and Sign in with Apple can give each site a made-up email address instead of your real one.

### What about my password manager?

A YubiKey and a password manager (e.g. 1Password, Bitwarden) are two separate locks, and they don't pass anything to each other.  A YubiKey only protects the accounts you've registered it on.  Putting it on your password manager protects the password manager's vault, so nobody can open the vault without it.  It doesn't protect your bank, or any other site, until you register the YubiKey there too.

On a site where you have registered it, signing in takes two steps.  The password manager fills in the password, as it always has.  Then the site asks you to touch the YubiKey, which talks to the site directly; the password manager isn't part of that step.

Removing text-message codes takes away one way in, but the password is still there.  It's still the first lock, and many sites use it for "forgot my password" recovery too.  So strong, different passwords still matter.  Most password managers can list your weak, reused and leaked passwords (1Password calls this Watchtower), and they can make new ones for you.  Fix the important accounts first; the forum you joined in 2011 can wait.

A reasonable order:

1. A YubiKey on your email and on your password manager.
2. A YubiKey on your bank and other money accounts.
3. Remove text-message codes from those accounts.
4. Fix weak or reused passwords as you go.

One caution: most password managers will also offer to save passkeys for you.  Those live in your vault and on your devices, not on the YubiKey, so they have the same problem as a passkey saved on your laptop.  For anything important, pick the security-key option instead.

### Microsoft

Microsoft makes this confusing, because three different things can all get called "your Microsoft password":

- Your Windows sign-in, the PIN or password that unlocks this computer.  Setting up a YubiKey for Windows sign-in (or "Windows Hello") protects that one computer and does nothing for your email.
- Your Microsoft account, the online account behind Outlook.com, Hotmail, OneDrive and Xbox.  This is the one that protects personal Outlook email.
- A work or school account.  If your Outlook email comes through an employer, their IT department runs that account and decides what's allowed, so ask them.

For a personal Outlook or Hotmail address, go to account.microsoft.com, sign in, open "Security", then look for "Advanced security options" or "Manage how I sign in", and choose "Add a new way to sign in or verify" and then "Use a security key".  Microsoft rearranges these menus often, so the wording may be a bit different; you're looking for the page that lists the account's sign-in methods.

If you set up your YubiKey "on Windows" before and aren't sure which of these you did, check that list on account.microsoft.com.  If your YubiKeys aren't on it, your email isn't protected by them yet.

### Living with it for a while

Use the YubiKeys for a few weeks, on your computer, your phone, and whatever else you sign in from.  Try the spare YubiKey from home now and then to make sure it works.  The old methods will keep working this whole time, which is expected.

### Then remove the weak methods, starting with SMS

Once you trust the YubiKeys, go back into each account's security settings and remove the weaker sign-in options, text-message codes first.  These are on the same page where you added the YubiKeys: for Google, that's "Security" in your Google Account, under "How you sign in to Google"; for Microsoft, the sign-in methods page described above.  As long as SMS is still listed, someone who hijacks your phone number can use it to get in, and the YubiKey doesn't help you at all.

Before you remove anything from an account, make sure both YubiKeys are registered on it and both have been tested.  Save the account's backup or recovery codes if it offers them, print them, and keep them with the spare YubiKey.  And do one account at a time.

Some sites won't let you remove SMS entirely, or insist on keeping a phone number for "account recovery".  Do what you can; moving SMS from a sign-in method to recovery-only still helps.

### What about the recent encryption news?

In early December 2026, Anthropic and OpenAI said their AI models had found weaknesses in some of the math that secures the internet.  The details haven't been published, but the industry's response suggests the most common kind of "elliptic curve" encryption is the one affected.  The US and UK governments say it isn't an immediate threat to ordinary people.

A YubiKey is still far better than SMS codes or an authenticator app, and the part that protects you from fake websites doesn't depend on this math at all.  Websites will probably switch to stronger math over the next few months.  So set up your YubiKeys now, and if a website asks you to re-register them later, do it.

Hardware keys are the digital half of getting ready for a bumpier few years.  For the physical half (a few days of food and water, cash in small bills, printed statements, a family code word), see my ["Seeing the future"](https://canaryinstitute.ai/blog/seeing-the-future/) at Canary Institute.

### If you're helping others (or a business)

Start with the fact that adding a YubiKey doesn't take anything away, and insist on two per person, with both registered at the same sitting, so no account ends up depending on a single YubiKey.

For a business, protect whoever runs email and the admin accounts first.  The phrase to use with IT is "phishing-resistant MFA", which means security keys or passkeys, and it's what the US Cybersecurity and Infrastructure Security Agency (CISA) recommends.  If IT says the company already does MFA, ask whether it's text messages or push notifications, because neither of those counts.
