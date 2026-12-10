### Home-mail 0.3.1

**New**
- **Share an attachment**: once an attachment is downloaded, a share button appears next to it. On the iPhone it opens the share sheet, so you can *Save to Files*, AirDrop it or open it in another app.

**Fixed**
- **Notifications stayed on the phone when you read the message in another app** (for example Apple Mail). Home-mail noticed the message was read but did not take the notification away on the Companion app. It does now.
- **Replying from a notification** went to the sender's address instead of the reply address (Reply-To), which is often different for shops and newsletters.
- **Logos in a signature were listed as attachments** (image001.png and so on). Pictures shown in the message itself are no longer listed; long file names are cut off on one line, and more than three attachments fold up behind *N more*.

**After updating**
- Restart Home Assistant and open the web app once.

### Home-mail 0.3.0

Thank you to everyone who reported problems and thought along. Home-mail 0.3.0 is the first stable version with everything from the 0.3.0 betas.

**New**
- **Undo send**, like Apple Mail: after *Send* the message waits a few seconds in Home Assistant (10 by default; Settings → *Undo send*: off, 5, 10 or 30 seconds). Tap **Undo** and it opens again, attachments included. Closing the app does not stop it from being sent. If Home Assistant restarts in those seconds, the message is lost.
- **The original is visible when you reply or forward**: it is shown below your text while you type, as in Apple Mail. Replying or forwarding from another account than the one that received the message now includes the original as well (it was left out before).
- **Select several messages**: tap *Select*, pick messages and delete, archive or mark them read/unread in one go (in Junk and Trash: back to the inbox).
- **A separate login for sending (SMTP)**: some providers use another username and password for sending than for reading. Add them when adding an account (provider *Other*) or under *Change account*; left empty, sending uses the normal login. (Thanks, B3rt.)
- **Devices** in Settings: every Companion app and web app of yours, each with its own screen: a name of your own, notifications on or off, which accounts notify there and, for a web app, how much mail it shows, which folders, and *Forget*.
- **Own login screen** in the web app with two-step verification, and a **notifications screen right after logging in**.
- **How much mail the web app shows** (a period of days, weeks, months, years or all) and **which folders** it shows; its red number only counts unread mail of that period.
- **Per device: which accounts notify**, with recognisable names ("iPhone").
- **Version number** at the bottom of Settings.

**Fixed**
- **"Unknown error" when saving an account's settings** on Home Assistant 2026.11 (Settings → Devices & services → the cogwheel of an account → Submit). Home Assistant no longer allows the way Home-mail kept its repair notice up to date. (Thanks, Martin and B3rt.)
- **Notifications that were not taken away after a restart of Home Assistant** when the message was read, on Companion apps.
- **Web app notifications that stopped arriving on the iPhone**: Home-mail sent invisible pushes that made iOS stop delivering. Web apps now only get visible notifications, sent with high priority.
- A new web app registration got no notifications until Home Assistant restarted; a Companion device that was renamed got none either.
- The iPhone zoomed in on the web app's login screen and some text fields.
- Settings missing in the web app, a grey band at the top on the iPhone, buttons that kept a grey background after a tap, a copy button that did nothing on some iPhones, and browsers that kept old app files after an update.

**Faster**
- All Inboxes loads every account at the same time; only the newest messages of a folder are asked for; message summaries in memory have a limit.

**After updating**
- Restart Home Assistant. Open the web app on your phone once so it picks up its settings.

### Home-mail 0.3.0-beta.3

This is a beta. In HACS, turn on **Show beta versions** for Home-mail to get it.

**New**
- **Select several messages** in the web app and panel: tap *Select*, pick the messages and delete, archive or mark them read/unread in one go (in Junk and Trash: back to the inbox). Notifications of those messages disappear on the Companion app too.

**Fixed**
- **The iPhone zoomed in** on the login screen of the web app (and on some text fields elsewhere): every field now has at least the text size iOS needs to stay put.

### Home-mail 0.3.0-beta.2

This is a beta. In HACS, turn on **Show beta versions** for Home-mail to get it.

**New**
- **Devices** in Settings: every Companion app and web app of yours, each with its own screen: a name of your own (only a label, Home Assistant keeps the real name), notifications on or off, which accounts notify there, and for a web app also how much mail it shows, which folders, and *Forget*. Tapping a device under Notifications → *Where* opens the same screen.
- **A web app's period and folders are kept in Home Assistant**, so you can change them from the Companion app too; the web app takes them over when you open it.
- **Version number** at the bottom of Settings, so you can see which version is running.

**Fixed**
- **Settings were missing in the web app** (the button on Mailboxes was hidden there).
- **Grey band at the top of the web app** on the iPhone: the colour behind the status bar now follows the screen that is open.
- Buttons kept a grey background after a tap on a phone.
- **Copy button** for the web app address did nothing in the Companion app and on some iPhones: it now falls back to the older way of copying, and says so when you have to copy by hand.
- After an update, browsers sometimes kept the old app files: they are now asked for by version number.

**After updating**
- Restart Home Assistant, then open the web app once so it picks up its settings from Home Assistant.

### Home-mail 0.3.0-beta.1

This is a beta. In HACS, turn on **Show beta versions** for Home-mail to get it.

**New**
- **Own login screen** in the web app, in the Home-mail style, with two-step verification. The Home Assistant login page is still one tap away.
- **Notifications screen right after logging in**: one tap links this phone to your user. When a phone no longer gets notifications (for example after Forget, or a new home-screen app), it signs up again by itself.
- **Per device: which accounts notify**, under Settings → Notifications → *Where*. Web apps get recognisable names ("iPhone").
- **Copy button** next to the web app address.
- **How much mail the web app shows**: right after logging in you choose a period (a number of days, weeks, months or years, or all mail); change it later under Settings → *Mail in this app*. The web app then only loads that mail, and its red number only counts unread mail of that period. *Load older mail* at the bottom of a list shows the rest. Nothing is deleted, and the Companion app and the Home Assistant panel keep showing everything.
- **Which folders the web app shows**: Settings → *Folders in this app*. Hidden folders are not shown or counted there (less work for the mail server); they stay on the server and in your other apps.

**Fixed**
- **Web app notifications that stopped arriving on the iPhone.** Home-mail sent an invisible push to take a notification away whenever a message was read, also for messages that never had a notification. iOS stops delivering to a web app that gets such pushes. Web apps now only get visible notifications, sent with high priority.
- **A new web app registration got no notifications** until Home Assistant restarted. Home-mail now reloads the HTML5 integration after a registration, and signs up with a fresh subscription instead of reusing an old (possibly dead) one.
- **No notifications on a Companion device whose name changed.** When a phone was renamed (for example "Anna's iPhone" became "iPhone Anna"), Home-mail looked for the old name, did not find it and skipped the phone without a word. It now uses the name the device has in Home Assistant, so the notification arrives. The device also shows up under Settings → Notifications → *Where* again.
- "Last sent" now says *sent*: Home Assistant handed the notification to Apple or Google; whether it is shown is up to the device.

**Faster**
- All Inboxes loads every account at the same time.
- Only the newest messages of a folder are asked for, not the list of every message in it (big Gmail inboxes).
- Message summaries kept in memory have a limit.

**After updating**
- Restart Home Assistant.
- Web app on your phone: open it, log in on the new screen, choose how much mail it shows and tap **Turn on notifications**. A web app that no longer got notifications signs up again by itself.
