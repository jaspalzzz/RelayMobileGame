# Privacy policy, terms and support — drafts

Three pages the app links to from Settings. They are **drafts, not legal advice**: have them checked before
publishing, and make sure the privacy policy matches what the app actually does on the day it ships.

Replace every remaining `[BRACKET]` before use. JAS Labs is a trade name, not a registered company, so the person
responsible — the data controller in the privacy policy and the licensor in the terms — is **Jaspal Kumar**, named as
the individual publishing under JAS Labs. The published contact address is **jaspal.apps@gmail.com**, deliberately separate from the Google account that owns
AdMob and Play Console, so the account controlling payouts and the app is never the public phishing target. Host them anywhere stable with a public URL (a GitHub Pages site is fine),
then put the URLs in `SettingsView.cs` (`PrivacyUrl`, `TermsUrl`, `SupportUrl`), which currently hold placeholders.

> **The state today matters.** Since 23 September RELAY shows **rewarded ads through Google AdMob**, so it now
> collects data through Google's SDK: the advertising ID and device information. The policy below says so. Analytics,
> crash reporting and purchases are still not integrated; their paragraphs remain in the commented block until they are.
> Publishing a policy that claims more collection than happens is as wrong as claiming less.

---

## Privacy policy

**RELAY — Privacy Policy**
Last updated: [DATE]

RELAY ("the game") is made and published by Jaspal Kumar, an independent developer publishing under the name
JAS Labs ("we", "us"). We are responsible for how the game handles information, and this policy explains it.

**Your progress stays on your device.**
RELAY does not ask you to create an account and does not ask for your name or email. Your progress — which levels
you have finished, your stars, your boosters and your daily streak — is stored only in the game's own storage on your
device. Deleting the app deletes it.

**Advertising.** RELAY offers optional rewarded videos: you choose to watch one in exchange for a booster, and you
are never shown an ad you did not choose to watch. These videos are provided by Google AdMob. To select and measure
ads, Google may collect your device's advertising identifier, device information such as model and operating system,
and approximate location derived from your IP address. You can reset or delete your advertising ID in your device
settings. If you are in the European Economic Area or the United Kingdom, RELAY asks for your consent before any ad
is requested, and you can change your choice at any time under Settings → Privacy Choices. See Google's policy at
https://policies.google.com/technologies/partner-sites.

**Children.** Relay is suitable for all ages and does not knowingly collect personal information from anyone,
including children under 13.

**Your choices.** Your game progress never leaves your device, so there is nothing of it for us to export or delete.
Removing the app removes it, and Settings has a Reset Progress option that clears it without uninstalling. For
advertising data, use your device's advertising ID settings and, in the EEA and UK, Settings → Privacy Choices.

**Changes.** If a future version collects anything, this policy will be updated before that version ships, and the
date above will change.

**Contact.** jaspal.apps@gmail.com

<!-- ADD WHEN ANALYTICS, CRASH REPORTING OR PURCHASES ARE INTEGRATED (advertising is already in the policy above):

**Analytics.** We use [PROVIDER] to understand how the game is played: which levels are reached, where players stop,
which buttons are used. These events carry a device-generated identifier, not your name. See [PROVIDER POLICY URL].

**Purchases.** Purchases are handled by Google Play. We never see or store your payment details; we are told only
that a purchase succeeded.

**Crash reports.** We use [PROVIDER] to receive reports when the game stops working, containing the device model,
operating system version and the technical state at the moment of the crash.

-->

---

## Terms of service

**RELAY — Terms of Service**
Last updated: [DATE]

These terms are between you and Jaspal Kumar, an independent developer publishing as JAS Labs ("we", "us").
By playing RELAY you agree to them.

**Your licence.** We grant you a personal, non-exclusive, non-transferable licence to play the game on devices you
own or control, for your own enjoyment. You may not resell it, modify it, reverse engineer it, or try to unlock
paid content without paying for it.

**Purchases.** Any purchases are one-time, made through Google Play, and unlock content inside this game only.
They are not currency, they expire never, and they have no value outside the game. Refunds are handled by Google
Play under their policy. Boosters are optional: every level in the game can be completed without buying anything.

**Your progress.** Progress is stored on your device. We are not able to restore it if you lose your device,
uninstall the game, or clear its data.

**Availability.** We may update the game, change its content, or stop offering it. We will not remove content you
have already paid for while the game remains available.

**No warranty.** The game is provided as it is. To the extent the law allows, we are not liable for any loss
arising from using it. Nothing here removes rights you have under the consumer law of your country.

**Contact.** jaspal.apps@gmail.com

---

## Support page

**RELAY — Support**

**Something wrong, or an idea?** Email jaspal.apps@gmail.com. Tell us your device, your Android version, and the level
number, and we will be able to help much faster.

**Common questions**

*I am stuck on a level.* Every level in Relay is solvable, and always with the taps you are given — there is no
level that requires a booster. Use a Hint to be shown the next correct tap, or Thunder to watch the whole puzzle
solve itself. If a level still looks impossible, email us the number.

*Where did my progress go?* Progress lives on your device. Uninstalling the game, clearing its data, or moving to
a new phone will not carry it across.

*I bought something and did not get it.* Open Settings and tap Restore Purchases. If it is still missing, email us
with the Google Play order number from your receipt.

*Can I turn off the vibration or sound?* Yes — Settings has switches for sound effects, music and vibration.

*Is there an ad I cannot avoid?* No. Relay shows no interruption ads at all. The only videos are ones you choose to
watch in exchange for a booster.
