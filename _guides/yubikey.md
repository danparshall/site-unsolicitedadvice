---
title: How to set up a YubiKey without locking yourself out
category: security
summary: Adding a YubiKey gives you a new way in, and the old ones keep working. Setup, the two-YubiKey rule, and when to delete SMS codes.
---

<p class="abstract">
A YubiKey (or other hardware "security key"; I'm not affiliated with Yubico but they have a good reputation) is the best protection most people can get for their online accounts.  And you can't lock yourself out just by setting one up: adding a YubiKey is like getting a second key cut for the same front door.  Your password, text-message codes and authenticator app all keep working until you remove them yourself, which you'll do on purpose, weeks from now.
</p>

### Why bother?

Most break-ins don't take any real hacking.  Someone sends you to a fake website that looks like the real one, you type your password and code into it, and they use them on the real site seconds later.  Text-message (SMS) codes have an extra problem: criminals can talk your phone company into moving your number to their SIM card, and then your codes go to them, even if **you** make no mistakes at all.

A YubiKey stops both.  It checks the web address itself, so on `micros0ft-login.com` it won't answer at all, however convincing the page looks.  The YubiKey is a physical object, so someone on the internet can't copy it; they'd need it in their hand plus your PIN.  And there's no code to read aloud, so a scammer on the phone has nothing to talk you out of.

### Passkeys go on the YubiKey, not your phone or laptop

A "passkey" can live on your phone or computer (often synced through your Google, Apple or password-manager account), or on a hardware key like a YubiKey.  Both kinds stop fake websites.  The difference is what happens when someone gets into the device: a passkey on your laptop is only as safe as your laptop.[^device]  AI models are now finding security holes in every major operating system, so I don't assume ANY computer or phone is safe.  A YubiKey keeps its secrets on a separate chip that won't hand them over, even to the computer it's plugged into, and it does nothing until a person physically touches it.

### Use a PIN, not your fingerprint

Some hardware keys (and most phones) unlock with a fingerprint instead of a PIN.  As the saying goes in security circles, biometrics are a username, not a password: they say who you are, but they can't keep a secret.[^biometrics]  So get the regular YubiKey and use a PIN.

### Always have two YubiKeys

Register at least two YubiKeys on every account (a third if you're prone to losing things): one on your keyring, the other somewhere safe at home.  Add both at the same time.  If you tell yourself you'll add the spare later, you won't.

Once you've removed the old sign-in methods, losing your only YubiKey can lock you out for good, because many services have no way to let you back in.  That's rare, and a second YubiKey makes it rarer, while people get robbed through phished passwords and hijacked phone numbers all the time; that's going to get much, *much* worse in the coming months.

### Setting it up on an account

Every website words this differently, but the steps are nearly always these:

1. Sign in to the account normally, on a computer.
2. Find the security settings: "Security", "Sign-in & security", "2-step verification", or "Login settings".
3. Choose "Security key", "Passkey", or "Add a new way to sign in".

   Be careful here.  Most sites steer you toward saving the passkey on the computer you're using, with a big obvious button.  The YubiKey option is usually smaller and vaguer: "Use another device", "Use a security key", or tucked under "More options".  If you click the big button by mistake, delete that passkey from the account's list and add the YubiKey instead.

   ![Google's "Create a passkey for your Google Account" pop-up. A large blue "Create a passkey" button saves the passkey to this computer; beside it, a pale "Use another device" button is the option for a hardware security key.](/images/google-passkey-use-another-device.png)

   *Google's pop-up.  "Use another device" puts the passkey on your YubiKey, which is what you want.*
4. Plug in the YubiKey (or tap it to your phone, if it's an NFC model) and touch the metal contact when it blinks.[^unplug]
5. If asked, set or enter the YubiKey's PIN.  Despite the name, it can mix letters, numbers and symbols, and it can be something memorable, because the YubiKey locks itself after a handful of wrong guesses.[^pin]  Use the SAME PIN on both YubiKeys, since the bigger danger is forgetting the PIN on the spare.
6. Give the YubiKey a name, like "Keyring key" or "Home key".
7. Repeat steps 3 through 6 with your second YubiKey.
8. Test it.  The account's list of security keys should show both names.  Then sign in with each YubiKey in its own fresh private window (Incognito in Chrome, Private Browsing in Safari or Firefox).[^private]

Start with your email, because whoever controls your email can reset the password on nearly everything else.  Then do your bank, your password manager, and anything with money or medical records.

### Let your main account do the work

You don't need a YubiKey on every site you've ever signed up for.  Protect one main account (usually Google, Microsoft or Apple) with your YubiKeys, then use the "Sign in with Google" (or Microsoft, or Apple) button everywhere that offers it, and those sites are protected by your YubiKey too.

That puts more eggs in one basket, but your email can already reset nearly every other password.  The new risk is getting locked out of the main account, which is one more reason for two YubiKeys and printed recovery codes.  I HATE giving Google a list of every site I use, and I do it anyway, because a stolen password is the bigger danger.[^privacy]

### What about my password manager?

A YubiKey and a password manager (e.g. 1Password, Bitwarden) work separately.  Adding the YubiKey to your password manager protects its "vault" (the app's name for where your saved passwords are kept), so nobody can open it without the YubiKey, but that doesn't protect your other accounts.  Each site needs the YubiKey added there too.  Once it is, signing in takes two steps: the password manager fills in your password as usual, then the site asks you to touch the YubiKey.  That second step doesn't come up often, because most sites remember your computer or phone afterwards and only ask again on a new device or every so often (some banks ask every time).  It's a small hassle, and DEFINITELY worth it.

Removing text-message codes doesn't remove the password, and many sites also use it for "forgot my password" recovery, so strong, different passwords still matter.  Most password managers can list your weak, reused and leaked passwords (1Password calls this Watchtower) and make new ones.  Fix the important accounts first; the forum you joined in 2011 can wait.

Password managers will also offer to save passkeys, but those live on your devices, not the YubiKey.  For anything important, pick the security-key option.

### Microsoft

Three different things can all get called "your Microsoft password":

- Your Windows sign-in, which unlocks this computer.  A YubiKey on Windows sign-in (or "Windows Hello") protects that computer, not your email.
- Your Microsoft account, the online account behind Outlook.com, Hotmail, OneDrive and Xbox.  This is the one that protects personal Outlook email.
- A work or school account.  Your employer's IT department runs it, so ask them.

For a personal Outlook or Hotmail address, go to account.microsoft.com, open "Security", then "Advanced security options" or "Manage how I sign in", and choose "Add a new way to sign in or verify", then "Use a security key".  Microsoft rearranges these menus often; you're looking for the page that lists the account's sign-in methods.  If your YubiKeys aren't on that list, your email isn't protected by them yet.

### Live with it for a month

Use the YubiKeys on your computer, your phone, and whatever else you sign in from, and try the spare now and then.  The old methods keep working the whole time.  Whenever you have to refresh your login (often every 30 days), use the YubiKey workflow.  After you've done it for a month (or sooner if you feel comfortable), you should get rid of the weak methods.


### Then remove the weak methods, starting with SMS

Once you trust the YubiKeys, go back to the page where you added them (on Google, "How you sign in to Google" under "Security") and remove the weaker options, text-message codes first.  As long as SMS is listed, someone who hijacks your phone number can get in, and the YubiKey doesn't block that at all.

Before you remove anything, make sure both YubiKeys are registered on that account and both have been tested.  If the account offers backup or recovery codes, print them and keep them with the spare YubiKey.  Do one account at a time.  If a site insists on keeping your phone number for "account recovery", moving SMS from sign-in to recovery-only still helps.

### If your YubiKey suddenly "doesn't work", stop

If you touch your YubiKey and nothing happens, and the page offers to let you in with your password or a texted code instead, stop.  That's the classic sign you're on a fake site.  The YubiKey didn't break; it recognized that the web address is wrong and refused to answer.  Close the tab, then go to the site yourself, using a bookmark or typing the address.

Even if you click a link in a scam email, you're safe as long as you sign in with the YubiKey.  What gets people is the fallback the fake site offers: a password, a code, or your recovery codes.

### What about the recent encryption news?

In early December 2026, Anthropic and OpenAI said their AI models had found weaknesses in some of the math that secures the internet.[^ecc]  A YubiKey is still far better than SMS codes or an authenticator app, and its protection against fake websites doesn't depend on that math.  If a website asks you to re-register your YubiKeys later, do it, but from the site's own security settings, not from a link in an email.  Scammers will be sending "your security key needs updating" messages.

### If you're helping others (or a business)

Lead with the fact that adding a YubiKey takes nothing away, and insist on two per person, both registered at the same sitting.

For a business, protect whoever runs email and the admin accounts first.  Ask IT for "phishing-resistant MFA" (security keys or passkeys), which is what the US Cybersecurity and Infrastructure Security Agency (CISA) recommends.  Text messages and push notifications don't count.

Hardware keys are the digital half of getting ready for a bumpier few years.  For the physical half (food and water, cash, printed statements, a family code word), see my ["Seeing the future"](https://canaryinstitute.ai/blog/seeing-the-future/) at Canary Institute.

[^device]: If malware gets in, or someone steals the laptop and gets past the lock screen, or someone takes over the account that syncs your passkeys, they can use your passkeys too.  Malware could still misuse a session you've already signed into even with a YubiKey, so keep your devices updated anyway.

[^biometrics]: Your fingerprint never leaves the hardware key, so websites never see it, but it's still a poor secret.  You leave copies on every glass you touch, many countries take them at the border, and in 2015 hackers stole the fingerprints of 5.6 million people from the US Office of Personnel Management, which keeps the files on security-clearance applicants.  A thief holding your YubiKey has to guess a PIN, but might be able to copy your fingerprint.  You can't change your fingerprints once they leak, and someone can press your finger to a sensor while you're asleep or held down.  Facial recognition is only marginally better.

[^unplug]: You can plug and unplug the YubiKey whenever you like.  Your computer treats it like a keyboard with one key, so there are no files to corrupt and no "eject" step.  If you pull it out in the middle of setup, that attempt fails; plug it back in and try again.

[^pin]: The PIN unlocks the YubiKey itself, and websites never see it.  Once unlocked, the YubiKey uses the real secret, a super-strong password it makes up for each website, which never leaves it.  So the PIN only has to stop someone who has physically stolen your YubiKey.  Resetting a locked YubiKey wipes it.

[^private]: A private window starts out logged out and ignores your computer's "remember me", so the site can't skip asking for the YubiKey.  Just signing out and back in often isn't a real test, because many sites remember your computer.

[^privacy]: Google promises in writing that it "doesn't use information or activity from Sign in with Google for ads or any other Google product" ([Google's help page](https://support.google.com/accounts/answer/12921417)).  It still knows which sites you've linked (see "Third-party connections" in your Google Account), and that promise is company policy rather than law.  Apple goes further and says it "does not track what apps or websites you sign in to or when" ([Apple's page](https://www.apple.com/legal/privacy/data/en/sign-in-with-apple/)), and Sign in with Apple can give each site a made-up email address instead of your real one.

[^ecc]: The details haven't been published, but the industry's response suggests the most common kind of "elliptic curve" encryption is the one affected.  The US and UK governments say it isn't an immediate threat to ordinary people.  Websites will probably switch to stronger math over the next few months, and newer YubiKeys support stronger options than older ones.
