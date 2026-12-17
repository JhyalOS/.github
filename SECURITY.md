# Security policy

A NAS holds what people care about most, so please report problems, even when you are not sure.

## Report a problem

Use **Report a vulnerability** on the Security page of [JhyalOS/JhyalOS](https://github.com/JhyalOS/JhyalOS/security/advisories/new). That opens a private conversation with the maintainers. Please do not open a public issue for something that could be used against other people's NAS.

Say which version you use (Settings, This NAS, support file), what you did, and what happened. A support file has names, addresses and passwords replaced, but read it before you send it.

What to expect:

- an answer within 7 days,
- a fix or a plan within 30 days for anything that lets someone in or loses data,
- credit in the release notes, unless you would rather not.

We ask for 90 days, or until a fix is out, before details are published. There is no bounty.

## Which versions get fixes

Before version 1.0, only the newest release.

## What counts

- Getting in, or doing more than your role allows, through the web interface, the API, shares or an app.
- From `jhyald` or an app, getting the root helper (`jhyal-agent`) to do something outside its fixed list.
- An app reaching folders, or other apps, that it was not given.
- Reading the copies of the settings on a pool without the recovery key.
- Private details that stay in a support file.

## Known limits, by design

- Before the first account exists, anyone on the network can set the NAS up. Do that right after installing.
- Someone who can touch the machine can reset the owner's password from its screen, or take the drives. Drives are not encrypted yet.
- http is on until the owner turns it off, because a new device does not trust the NAS's certificate yet.
- Two-step sign-in covers the web interface. Shares (SMB) have no way to ask for a code.
- Root on the NAS can read everything on it.
- Problems in an app itself belong with that app's makers. Tell us when the store offers a version with a known hole.
