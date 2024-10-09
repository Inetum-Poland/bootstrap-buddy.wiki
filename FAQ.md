This page contains common questions relating to aspects of Bootstrap Buddy usage.

- [Basic usage](#basic-usage)
    - [Is there any harm in leaving Bootstrap Buddy installed after the FileVault key has been escrowed successfully?](#is-there-any-harm-in-leaving-bootstrap-buddy-installed-after-the-bootstrap-token-has-been-escrowed-successfully)
    - [Can I force users to log out in order to generate a new key?](#can-i-force-users-to-log-out-in-order-to-generate-a-new-key)
- [Advanced usage](#advanced-usage)
    - [How do I view Bootstrap Buddy’s logs?](#how-do-i-view-bootstrap-buddys-logs)
    - [After a macOS update/upgrade, Bootstrap Buddy is no longer in the authorization database. Why?](#after-a-macos-updateupgrade-bootstrap-buddy-is-no-longer-in-the-authorization-database-why)
    - [Why doesn’t Bootstrap Buddy include a launchdaemon that fixes the authdb automatically after macOS upgrades?](#why-doesnt-bootstrap-buddy-include-a-launchdaemon-that-fixes-the-authdb-automatically-after-macos-upgrades)
    - [Will Bootstrap Buddy automatically update on my managed Mac computers when new versions are available?](#will-bootstrap-buddy-automatically-update-on-my-managed-mac-computers-when-new-versions-are-available)
    - [Does Bootstrap Buddy call back to my MDM to determine which Mac computers need a key?](#does-bootstrap-buddy-call-back-to-my-mdm-to-determine-which-mac-computers-need-a-key)
- [MDMs and other tools](#mdms-and-other-tools)
    - [Does Bootstrap Buddy work with any MDM?](#does-bootstrap-buddy-work-with-any-mdm)
    - [Does Bootstrap Buddy work with other authorization plugins like Escrow Buddy or Jamf Connect](#does-bootstrap-buddy-work-with-other-authorization-plugins-like-escrow-buddy-or-jamf-connect)
    - [What if my MDM cannot run scripts or install packages?](#what-if-my-mdm-cannot-run-scripts-or-install-packages)
- [Security](#security)
    - [Does Bootstrap Buddy store the user’s password?](#does-bootstrap-buddy-store-the-users-password)

---

## Basic usage

### Is there any harm in leaving Bootstrap Buddy installed after the Bootstrap Token has been escrowed successfully?

No, although you may want to be proactive about testing new releases of macOS to ensure Bootstrap Buddy (and any other authorization plugins you use) continues working as expected.

### Can I force users to log out in order to generate a new key?

Bootstrap Buddy does not include any user interface or notifications, and we don’t recommend wrapping it in one. If you already have other enforcement active that requires a logout or restart (for example, timely installation of macOS updates), you probably don’t need to do anything extra to get users to log out.

However, a few reminder and enforcement options are outlined in [this blog post](https://www.elliotjordan.com/posts/escrow-buddy-reminders/).

---

## Advanced usage

### How do I view Bootstrap Buddy’s logs?

Bootstrap Buddy logs useful information to the macOS unified log during the login process. To view this in real time (typically while connected via SSH from another device), use this command:
```
log stream --level debug --predicate 'subsystem == "com.inetum.Bootstrap-Buddy"'
```
Or to view the logs retroactively, use this command:
```
log show --predicate 'subsystem == "com.inetum.Bootstrap-Buddy"' --style syslog --debug --info --last 24h
```
(Adjust `24h` to the desired timeframe.)

If failures are happening at installation/deployment time rather that at login time, check for clues in _/var/log/install.log_ as you would with any macOS installer.

### After a macOS update/upgrade, Bootstrap Buddy is no longer in the authorization database. Why?

Some macOS updates and upgrades reset the authorization database to its default state, which will deactivate Bootstrap Buddy and prevent bootstrap token escrow upon next login.

Although this behavior adds friction to administering Bootstrap Buddy on your Mac computers, it’s actually a great opportunity to test new macOS versions and ensure Bootstrap Buddy (or any authorization plugin) works as expected before reflexively re-enabling.

Once you’ve tested and are confident that Bootstrap Buddy works with the versions of macOS your company Mac computers are running, you can run this command (in root context) to re-enable Bootstrap Buddy in the authorization database:
```
/Library/Security/SecurityAgentPlugins/Bootstrap\ Buddy.bundle/Contents/Resources/AuthDBSetup.sh
```
Tips for configuring this on various MDMs can be found in the [[Examples]] wiki page.

Also see this related blog post: [Managing login mechanisms in the macOS authorization database](https://www.elliotjordan.com/posts/macos-authdb-mechs/)

### Why doesn’t Bootstrap Buddy include a launchdaemon that fixes the authdb automatically after macOS upgrades?

As of macOS Ventura, installation of background items like launchdaemons cause a user–visible notification to appear. Properly managing this notification depends on things well outside of Bootstrap Buddy’s core focus, so we opted to keep things simple and focused.

However, if you’re interested in building your own daemon for authdb maintenance, executing the above–referenced `AuthDBSetup.sh` script from your daemon might be worth trying.

### Will Bootstrap Buddy automatically update on my managed Mac computers when new versions are available?

No. You’ll need to download, test, and deploy new versions.

### Does Bootstrap Buddy call back to my MDM to determine which Mac computers need a key?

No, Bootstrap Buddy doesn’t communicate to your MDM at all.

For input, Bootstrap Buddy relies on validating Bootstrap Token locally using `profiles` and `mdmclient` binaries.

For output, Bootstrap Buddy simply provides the needed credentials in-memory to `profiles` binary. The work of actually generating the Bootstrap Token and escrowing it to the MDM is handled entirely by macOS first–party mechanisms, not by Bootstrap Buddy directly.

---

## MDMs and other tools

### Does Bootstrap Buddy work with any MDM?

Yes, as long as your MDM meets these requirements:

- supports Bootstrap Token escrow
- is capable of installing packages

### Does Bootstrap Buddy work with other authorization plugins like Escrow Buddy or Jamf Connect?

Yes! Bootstrap Buddy should be able to coexist with most other authorization plugins, as long as those plugins don’t also escrow Bootstrap Token.

### What if my MDM cannot run scripts or install packages?

If your MDM doesn’t have a local agent that it uses for running scripts and installing packages, you may want to look into using the InstallEnterpriseApplication command to install a tool like Munki during your Mac provisioning process. Munki can be used in tandem with an MDM to deploy software and scripts.

---

## Security

### Does Bootstrap Buddy store the user’s password?

Bootstrap Buddy sends the username and password provided at macOS login directly (and only) to the `profiles` command for purposes of escrowing Bootstrap Token. Bootstrap Buddy does **not** store these credentials or use them for anything other than authorizing that task.

Importantly, all [macOS authorization plugins](https://developer.apple.com/documentation/security/authorization_plug-ins) including Bootstrap Buddy have the capability to access certain data within the authorization „environment”. Some of these are documented in Apple’s [Authorization Name Tags](https://developer.apple.com/documentation/security/authorization_services/authorization_name_tags) documentation, including `kAuthorizationEnvironmentUsername` and `kAuthorizationEnvironmentPassword`. **To fully validate the behavior of Bootstrap Buddy or any open source authorization plugin, you or your company should audit the source code.** (Hint: search for the constants listed in Apple’s Authorization Name Tags documentation, then follow the variables they’re assigned to.)
