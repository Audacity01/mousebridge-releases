# Security policy

MouseBridge shares your mouse, keyboard and clipboard between your computers, so a security problem in it matters.
Thank you for taking the time to report one.

## Reporting a security problem

Please report it privately, not in Discussions:

- open this repository's **Security** tab and choose **Report a vulnerability** (GitHub's private vulnerability
  reporting).

Say what you found and how to reproduce it, which MouseBridge version you use (it is in *Help*, and in
*Settings › Updates*), and your Windows and macOS versions. Please leave out your security key, logs that name your
computers, and anything you copied.

MouseBridge is made by one person, so the first answer can take up to a week. A fix comes as an update through the
app's signed update feed, and the release notes thank you by name if you'd like that.

## Supported versions

Only the latest release gets security fixes. MouseBridge updates itself from *Settings › Updates*.

## Scope

- **In scope:** the MouseBridge apps for Windows and macOS, their pairing and encrypted connection, the Windows
  installer and the Mac install script, and the update feed and its signature (`mousebridge-update.json` and
  `mousebridge-update.json.sig` in this repository's releases).
- **Out of scope:** problems that need an attacker who already controls one of your paired computers or your user
  account, and reports about other services (GitHub, Ko-fi, PayPal).

There is no bug bounty.

## Questions and other problems

For questions, ideas and problems that aren't about security, use this repository's **Discussions**.
