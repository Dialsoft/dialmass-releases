# DIALMASS release notes

> A mailing list with the Internet address of everybody on your BBS
>
> First version by Jack Alvrus (2000). Version 2 by Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALMASS\DIALMASS.RLN.

## v2.0.1 (2026-12-25) DIALMASS for The Major BBS v10

> The mass mail list from 2000, rebuilt for v10, and users can now leave it

- **Runs on The Major BBS v10.** The BBS keeps the list `@IMASS` filled with the
  Internet address of every account. One message to `@IMASS` goes to everybody.
- **Users can leave the list.** `/MASSMAIL` shows whether you are on it,
  `/MASSMAIL OFF` takes you off, `/MASSMAIL ON` puts you back. The option
  `OPTOUT` turns this off.
- **The Sysop sees the state of the list** with the same command, can update it
  right away (`REBUILD`) and can take other users off it.
- **The list stays current.** It used to be made only when the BBS started. Now
  it is also updated every 24 hours, which you can change (`REFRESH`).
- **Suspended accounts are left out.** The first version included them; set
  `SKIPSUS` to NO to get that back. You can also leave out accounts nobody has
  used for a while (`ACTDAYS`).
- **No keys, codes or trial period**, and no page in the Menu Tree needed.
- Installer, uninstaller, manual and release notes.

Problems of the first version that are gone:

- When the disk was full, a list that was cut short replaced the good one.
- When Internet mail was not set up, everybody was taken off the list, with a
  line in the Audit Trail for every single account.
- While the Sysop had the list open, the module tried again many times a second.
- A half-finished list was only cleaned up when the BBS shut down.

Upgrading from the version of 2000: the list name, key and charge you set are
kept.

## v1.0 (2000-06-06) First version

> By Jack Alvrus for Dialsoft, for Worldgroup

- Makes the distribution list `@IMASS` when the BBS starts.
