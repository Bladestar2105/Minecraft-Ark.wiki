# Support and administrator password resets

[Deutsch](Support-DE) · [Player portal](Player-Portal) · [Administration](Administration)

**ArkSupport** adds persistent private requests. Your server must install it alongside ArkAccounts. The browser hides ticket controls when Support is absent. Administrator password resets are a separate **ArkAccounts** function under **Players**, available without Support or Wardrobe.

## Ask for help

In the player portal, open **Support**, choose a priority and enter your message. You can also create a request after signing in to the game:

```text
/support [low|normal|high] Message
/support high I cannot use the creative portal
```

Priority defaults to `normal`. Messages contain 1–2000 characters; browser messages may include line breaks. Do not include passwords, login/recovery codes or signing credentials. You can read and reply only to your own requests. A closed request is read-only until an administrator reopens it.

With ArkSupport 1.0.2, authenticated online operators receive a private activity reference for player posts. A saved operator reply is delivered as private chat text to the authenticated online ticket owner. Offline owners read it later in their saved portal conversation. Other operators receive only an activity reference. Browser lists refresh while visible with a valid session. No email or external ticket service is involved.

## Handle requests as an administrator

Sign in through [Administration](Administration), open **Support**, select a request, reply, then close or reopen it. The list shows owner, priority, status and time; details show the saved conversation. Another writer's newer revision causes a conflict rather than overwriting it. Refresh/read the conversation before retrying; unsent reply text is preserved.

### Delete old tickets

With **ArkSupport 1.0.1 or later** and the matching web update, an administrator can open a **closed** ticket and choose **Delete request**. Read the confirmation and confirm only if the complete ticket, including every message, can be removed. Open tickets must be closed first. Players cannot delete tickets.

For an existing installation, update the web application and replace the old ArkSupport JAR with `ArkSupport-1.0.2.jar` while Minecraft is stopped; keep only one ArkSupport JAR in `data/plugins/`. The new module is loaded on the next server start. Do not run fresh setup over an existing installation.

Deletion checks the revision you last viewed. If someone has changed or reopened the ticket in the meantime, the operation fails with a conflict; refresh the conversation and decide again. Deleted tickets disappear from both the administration and the player's portal. There is no undo or recycle bin. Recovery is possible only from a private backup made before deletion; restoring a whole backup can also revert later changes. Keep `data/plugins/ArkSupport/` backed up privately.

There is a 60-second creation cooldown, up to five open requests per player and up to 50 messages per request. Lists show the latest 100 requests. Storage is bounded to 1,000 tickets and 16 MiB; exhaustion rejects further writes with a visible error and does not silently delete old records. Back up `data/plugins/ArkSupport/` privately.

## Reset a known server password

In **Administration → Players**, choose or enter the known server account, then enter a new password and matching confirmation, **12–64 characters**. An authenticated administrator does not need the player's previous password. Unknown accounts fail; this form does not register arbitrary browser accounts.

The reset updates the same game/portal password, revokes the target's web sessions and retains recovery codes and identity links. With AuthMe, the change goes through its authority and a new game login may be required. It never changes Microsoft credentials or the separate local admin password. The audit records action, target and time without the password. See [Account security](Account-Security) and [Security](Security).
