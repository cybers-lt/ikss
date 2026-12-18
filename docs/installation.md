# iKSS – installation and maintenance manual

iKSS is a cybersecurity information system: a register of cybersecurity events and incidents with a register of information systems. It is installed on a server of your organisation, works over https only and needs no internet access (except for email, if you set it up).

In this manual `/srv/ikss` is the directory where the system is installed. All commands are run on the server as root.

## 1. Requirements

- A Linux server (x86_64) with systemd. Tested with Debian 13.
- Packages installed on the server (Debian 13 names): `docker.io`, `docker-cli`, `docker-compose` (version 2), `curl`. Tested with Docker 26.1 and docker compose 2.26. On other Linux distributions – the corresponding packages (not tested). The other commands used (`tar`, `gzip`, `sed`, `grep`, `base64`) are part of every Linux. The installer checks all of this and reports what is missing.
- PHP, the web server and the database do not need to be installed – they are in the release file (see "6. Updating → What is updated by whom").
- Memory: at least 2 GB, 4 GB recommended. The whole system normally uses about 0.3 GB; at most – when all program processes work at the same time (up to 5 web and 2 background processes, each up to 256 MB) – about 2 GB including the database.
- CPU: 2 cores.
- Root access for the installation.
- A free https port (usually 443). The system does not use port 80.
- The server name under which the system will be reached (e.g. `ikss.company.example`).
- About 3 GB of free space for the program (the release file alone is about 0.6 GB), plus space for data and backups. One backup (uncompressed) takes roughly as much as the artifacts kept on this server plus a database dump; as many backups are kept as configured.

## 2. What you receive

Every version consists of two files:

- `ikss-X.Y.Z.tar` – the release file (the program, runtime images, installation scripts);
- `ikss-X.Y.Z.tar.sha256` – the checksum file with a signature.

Inside the release file: `install.sh`, `compose.yaml`, `bin/ikss` (the helper script), `bin/ikss-verify` (the verifier), `program/` (the program files and their signed checksum list), `images.tar.gz`, this manual and the licence.

## 3. Installation

1. Copy both files to the server and unpack:

       tar -xf ikss-X.Y.Z.tar
       cd ikss-X.Y.Z

2. Check that the release file is signed and unchanged:

       bin/ikss-verify -lang en -file ../ikss-X.Y.Z.tar

   With `-lang en` it prints "VALID". If it prints "NOT VALID", do not install.

3. Start the installer:

       sudo ./install.sh

   The installer first asks for the language (answer `en`), then:
   - **where to put backups** – a directory on the server, or Enter (backups then go to a Docker volume). A directory you enter is checked immediately: that it exists and that the program can write to it;
   - **the server name**;
   - **the https port** (Enter – 443);
   - **the first administrator's** email, name and password.

   The installer creates keys, passwords and directories itself. To install into another directory: `sudo ./install.sh --dir /other/directory`.

4. At the end the installer shows the **artifact master key once**. Write it down and keep it separately from the server and from the backups. Without it you can neither read the artifacts, nor restore a backup, nor run "Erase everything".

5. Open the system in a browser at the address shown. At the first sign-in you will pair a TOTP app.

### After installation

- **HTTPS certificate.** At first the system uses a self-signed certificate, so the browser shows a warning. Upload your own certificate on "Settings → HTTPS certificate".
- **Addresses.** The system answers only at the server name given during installation; a request that arrives at any other name or IP address is refused. If the system must also be reachable at another name or IP address, enter it in "Settings → General → Additional addresses the system answers at". When the settings page cannot be reached (for example, you used to connect by IP address before an update), the same is done by a command on the server: `cd /srv/ikss && sudo docker compose exec app php artisan ikss:hosts --add 10.0.0.5`. Without parameters it shows what is allowed now.
- **Session length.** "Settings → General": sign-out after inactivity (15–120 min.) and the longest session since sign-in (4–24 hours).
- **Numbering.** Until "Settings → Numbering" is set, events and incidents cannot be registered.
- **Email.** Until "Settings → Mailbox" is set, the system neither takes nor sends email. Connecting a Microsoft 365 mailbox – section 10.
- **Verifier.** On "Settings → Integrity check" download the verifier bundle and keep it off this server (see section 7).

## 4. What is where on the server

| Location | What |
|---|---|
| `/srv/ikss/current` | the program files in use (a link to `versions/X.Y.Z`); mounted read-only into the containers |
| `/srv/ikss/versions/` | the current and the previous version |
| `/srv/ikss/.env` | settings with passwords; readable by root only |
| `/srv/ikss/secrets/artifacts.key` | the artifact master key |
| `/srv/ikss/bin/ikss` | the helper script (update, restore, backup location) |
| `/srv/ikss/update.log` | the update log |
| Docker volumes | the database, artifacts, program logs, backups (unless another location was chosen) |

Status: `sudo /srv/ikss/bin/ikss status`.

### What is encrypted

- Encrypted: artifacts (attached files and copies of received emails) – with the master key; the backup file – entirely; mail, S3 and Microsoft 365 passwords and secrets, users' TOTP secrets and sessions – with the application key. User passwords are stored as hashes only.
- Not encrypted: everything else in the database – events and incidents, the text of actions and emails, the register of systems and servers, the audit log. Otherwise search, filters and reports would not work.
- We recommend encrypting the whole server disk (with the operating system's tools, for example LUKS): then the database cannot be read either if the disk is stolen or discarded. This is a server setting; iKSS neither changes nor checks it.

## 5. Backups

- The system makes a backup automatically once a day. When to make it and how many newest backups to keep is set in the "Schedule" card of "Settings" → "Backups" (the "Edit" button). A backup can also be made at any time with the "Back up now" button on the "Backups" page.
- A backup is a single encrypted file: the database, the artifacts kept on this server, the application key and the HTTPS certificate you uploaded.
- A backup is encrypted with the master key, and the key itself is not put into the backup.
- If a backup fails, the administrators receive an email and an alert in the system.
- Copy backups to another place regularly (they can be downloaded from the page; the file stays encrypted) or turn on sending to S3 storage.
- When free space in the backup directory drops so low that the next backup may not fit, the administrators see an alert. Keep fewer backups or add space.

### Backups to S3 storage

The system can send a duplicate of each backup to S3-compatible storage (another machine). The backup on this server stays.

1. "Settings", section "S3 storage": enter the S3 server (address, region, bucket, access and secret keys). The connection is checked right after saving; later with the "Check connection" button. Several servers can be entered.
2. "Settings" → "Backups", card "Schedule": press "Edit", choose the server in "S3 storage for backup duplicates" and set how many newest backups to keep there (separate from the number kept on the server). Backups go into the bucket folder `backups`.

The S3 server for artifacts is chosen separately, in the "Artifacts" section. It can be the same server or a different one.

If sending fails, the backup on the server is still good, and the administrators receive an email and an alert. The "Backups" page shows for each backup whether it is in S3 storage.

### Changing the storage later

- **S3 server for backups.** In the "Schedule" card, after pressing "Edit", next to the server choice there is a tick box "When the server is changed, also send the backups already made to it": the backups on this server are sent (they stay here too) and backups from the previous S3 server are moved (progress is on the "Backups" page). If it is not ticked, or "Do not send" is chosen, the backups stay on the old server; the page and the alerts remind you of them until you move or delete them.
- **Artifact storage.** In the "Artifacts" section, after pressing "Edit", next to "Storage for new files" there is a tick box "When the storage is changed, also move the files already uploaded to it". If it is not ticked, old files stay in the previous storage and keep working; they can be moved later too, in the "Files in storages" part of the same page. The transfer runs in the background, progress is shown on the page, and an interrupted transfer continues by itself. Make a new backup after the transfer.

### IMPORTANT: artifacts in S3 storage are not in the backup

If artifact storage is set to S3, those files are **not** included in a backup: the backup holds only the records about them. You must take care of their backups in the S3 storage itself. If the S3 storage is lost, those files cannot be restored from an iKSS backup. The "Backups" page shows how many such artifacts there are.

### Changing the backup location

    sudo /srv/ikss/bin/ikss backup-dir /new/directory

The command checks the new location, moves the existing backups (background tasks are stopped meanwhile so that no new backup appears in the old location) and restarts the system. If the program cannot write to the directory, the command tells you which permission to grant. The path may contain only Latin letters, digits and the characters `.`, `_`, `-`, `/`.

### Restoring

    sudo /srv/ikss/bin/ikss restore

lists the backups, and

    sudo /srv/ikss/bin/ikss restore ikss-20261128-020000Z.ikssbak

restores one. Before changing anything the command checks the whole backup: if the file is damaged or encrypted with a different master key, nothing is changed. The command asks for confirmation; answer `yes`. During the restore the system cannot be reached in the browser (the web server and background tasks are stopped while the data is loaded) and it starts again by itself afterwards. After a restore all users have to sign in again.

If the restore was interrupted (for example, the server restarted), the system stays unreachable in the browser – run the same command again.

### Restoring on a new server

1. Install the same or a newer version (section 3).
2. Replace the newly created master key with the old one:

       echo 'OLD_KEY' | sudo tee /srv/ikss/secrets/artifacts.key >/dev/null

3. Copy the backup file into the backup location (if backups are in a Docker volume, first set a directory with `backup-dir`). If the backup is in S3 storage, instead put that S3 server's details into `/srv/ikss/.env` (`IKSS_S3_ENDPOINT`, `IKSS_S3_REGION`, `IKSS_S3_BUCKET`, `IKSS_S3_KEY`, `IKSS_S3_SECRET`; if the storage needs the bucket name at the start of the address, also `IKSS_S3_PATH_STYLE=false`) and restart the system – the command downloads the backup itself. An empty server has no settings yet, so here the details are given in the file; after the restore the server list comes back from the backup.
4. Run `sudo /srv/ikss/bin/ikss restore FILE_NAME`. A damaged backup is rejected before anything is changed; if the database cannot be loaded, the previous data is put back and the command says so.

## 6. Updating

### What is updated by whom

iKSS runs in Docker containers. Updating is split in two:

- **The server** – the operating system, Docker, docker compose, curl and other server packages. Your administrator updates them the usual way (e.g. `sudo apt update && sudo apt upgrade`), like any other server. iKSS does not update them.
- **Everything that runs in the containers** is in the release file and is updated only by installing a new iKSS version:
  - PHP 8.4 (FPM) with the extensions pdo_mysql, intl, zip, gd, bcmath, opcache, pcntl, exif;
  - nginx 1.30 (Alpine Linux) – the web server;
  - MariaDB 11.4 – the database;
  - Laravel 13 and the other program libraries (dompdf, webklex/php-imap, zbateson/mail-mime-parser, pragmarx/google2fa, bacon/bacon-qr-code, league/flysystem-aws-s3-v3).

Do not install or update PHP, nginx or MariaDB separately: the system uses only its own images. Their security fixes come with new iKSS versions, so install new versions. When the MariaDB version changes, the database is upgraded automatically. After a successful update only the files and images of the current and the previous version stay on the server – the update script removes older ones by itself.

Which versions are installed now:

    cd /srv/ikss
    sudo docker compose exec app php -v
    sudo docker compose exec web nginx -v
    sudo docker compose exec db mariadb --version

### From the application

1. On "Settings → Integrity check" make sure the last check is clean (otherwise updating is not allowed).
2. On "Settings → Update" upload both files: the release file and the checksum file. The files are checked at once, before anything is sent: the checksum file must contain the checksum and the signature, and the release file must have the name written in the checksum file (for example `ikss-1.2.3.tar`; a renamed file is not accepted). The release file is sent in parts: if the connection is lost, the upload continues by itself from where it stopped. If the connection does not come back, a "Continue" button appears. If the page was closed or reloaded, choose the same files – the upload will continue. An upload that is not continued is deleted after a day.
3. The application checks the checksum and the signature. Then the helper script on the server checks the signature again, checks the integrity of the installed files, makes a backup and installs the new version.
4. The page shows the progress: the file upload (in MB and per cent) and the update steps – signature and checksum, backup, components, containers, database, check. The system is down for a few minutes – the page then shows "The system is restarting…", checks by itself and shows the result at the end. There is no need to reload the page.

If the new version does not start, the script restores the previous version and the data from the backup it has just made.

If the server restarts in the middle of an update, the script cleans up by itself once the server is up again: if the system had not been switched yet, the previous version stays; if the switch had already begun, the previous version and the data from the backup are put back. The result is shown on the "Update" page; the update can then be started again.

### With a command on the server

    sudo /srv/ikss/bin/ikss update ikss-X.Y.Z.tar

(the checksum file must be next to it). The steps are the same. If an update started with this command was interrupted (the server restarted), clean it up with `sudo /srv/ikss/bin/ikss recover` and run the update again.

## 7. Integrity check

The check shows whether the program files have been changed without authorisation.

- **On the server** it runs automatically once a day in a separate container without network access; the time is set in the "Schedule" card of "Settings" → "Integrity check" (the "Edit" button). The "Check now" button is on the same page: progress is shown right there and the page refreshes itself when the check is done. If modified, missing or unknown files are found, the administrators receive an email and an alert; the system is not stopped.
- **From another computer** – with the portable verifier (Linux, Windows, macOS): it opens a window where you enter the server address, the user and the password. The directory on the server is `/srv/ikss/current`.

Limits you should know:

- only program files are checked – not data and not the operating system;
- the check on the server catches changes made by breaking in through the application itself. It does not protect against someone with root on the server;
- when checking from another computer, the verifier reads the files through the server itself. An intruder with root can make the server show the original files instead of the modified ones, and the check will report that everything is fine. If you suspect such a break-in, check a copy of the server disk instead of the running server:
  1. make a copy of the server disk (e.g. a virtual machine snapshot or a disk image);
  2. attach it to another, trusted computer;
  3. run the verifier with `-dir` pointing to the program directory in that copy (`…/srv/ikss/current`) and with `-manifest` – the checksum list you saved after installing or updating.

## 8. Erase everything

The page "Settings → Backups → Erase everything". The whole database and all artifacts are erased; an empty installation remains. The master key is required. Backups are erased only if you tick a separate box. Afterwards create the first administrator again:

    cd /srv/ikss && sudo docker compose exec app php artisan ikss:admin

## 9. Lost administrator access

The same command restores an existing administrator's access (a new password, TOTP is paired again):

    cd /srv/ikss && sudo docker compose exec app php artisan ikss:admin

## 10. Connecting a Microsoft 365 mailbox

This section describes how to connect an Exchange Online mailbox (receiving method "Microsoft 365 (Exchange Online)"). It works for both a shared and an ordinary mailbox – the steps are the same, because iKSS connects as an application registered in Microsoft Entra, not as a mailbox user. A shared mailbox needs no licence, has no password and nobody signs in to it directly.

### What you need

- Microsoft Entra: the right to register applications (at least the "Application Developer" role).
- Exchange Online: an account in the "Organization Management" group (to grant the rights).
- iKSS: the administrator role.
- The iKSS server must reach `login.microsoftonline.com` and `graph.microsoft.com` (TCP 443).

**MOST IMPORTANT: do NOT grant the application rights in Entra "API permissions".** A `Mail.*` permission granted there applies to every mailbox in the organisation and cancels the restriction to one mailbox (permissions add up). Rights are granted only through Exchange (step C).

### A. The mailbox

In the Exchange admin center create a shared mailbox (e.g. `incidents@company.com`) if it does not exist yet. Use a mailbox dedicated to event reports only: every email that lands in its folder becomes an unconfirmed event in iKSS.

### B. The application in Microsoft Entra (`https://entra.microsoft.com`)

1. Entra ID → App registrations → New registration.
2. Name: `iKSS`; Supported account types: "Single tenant only"; Register.
3. On the "Overview" page copy the **Application (client) ID** and the **Directory (tenant) ID**.
4. Certificates & secrets → New client secret → copy the value in the **Value** column (not "Secret ID"; it is shown only once). The secret expires – after that iKSS can no longer reach the mailbox until a new one is entered. iKSS reads the date itself (shown in the "Mailbox" section) and warns administrators a month before, in the alerts and by email.
5. Entra ID → Enterprise apps → `iKSS` → copy the **Object ID**. It differs from the "Object ID" on the "App registrations" page – step C needs the "Enterprise apps" value.
6. Add nothing under "API permissions".

### C. Rights for one mailbox only (Exchange Online PowerShell)

Connecting from Windows: PowerShell 7, the `ExchangeOnlineManagement` module, then `Connect-ExchangeOnline -UserPrincipalName admin@company.com`.

Connecting from macOS: install PowerShell 7 (the `.pkg` from `https://aka.ms/powershell-release`; `…-osx-arm64.pkg` for Apple Silicon, `…-osx-x64.pkg` for Intel; module version 3.10 needs PowerShell 7.6 and macOS 14 or later). Then in Terminal:

    pwsh
    Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser
    Connect-ExchangeOnline -Device

`-Device` shows a code – enter it at `https://microsoft.com/devicelogin` and sign in with an administrator account. On macOS the plain `Connect-ExchangeOnline -UserPrincipalName …` may fail with `PlatformNotSupportedException` (it cannot open a browser) – use `-Device` then.

Replace three values in the commands: `<client ID>`, `<Enterprise apps Object ID>` and the mailbox address.

    New-ServicePrincipal -AppId <client ID> -ObjectId <Enterprise apps Object ID> -DisplayName "iKSS"
    New-ManagementScope -Name "iKSS mailbox" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'incidents@company.com'"
    New-ManagementRoleAssignment -App <client ID> -Role "Application Mail.ReadWrite" -CustomResourceScope "iKSS mailbox"
    New-ManagementRoleAssignment -App <client ID> -Role "Application Mail.Send" -CustomResourceScope "iKSS mailbox"

- `Application Mail.ReadWrite` – to read emails and mark them as read. If iKSS will use "Read only (change nothing in the mailbox)", `Application Mail.Read` is enough.
- `Application Mail.Send` – to send all system emails from the same mailbox.

### D. Check

    Test-ServicePrincipalAuthorization -Identity <client ID> -Resource incidents@company.com
    Test-ServicePrincipalAuthorization -Identity <client ID> -Resource <any other mailbox>
    Disconnect-ExchangeOnline

In the first command `InScope` must be `True` (for both roles), in the second `False`. If the second also shows `True`, the application sees more than its own mailbox: check the filter and that Entra "API permissions" holds no `Mail.*` permissions. Rights take effect within 30 minutes to 2 hours.

### E. iKSS settings ("Settings → Mailbox")

All mailbox settings are in one card. Saved values are shown as text; press "Edit" to get the fields.

1. "Check the mailbox" – tick it.
2. "Receiving method" – "Microsoft 365 (Exchange Online)".
3. "Directory (tenant) ID", "Application (client) ID", "Client secret (the "Value" column)" – the values from step B (the secret is stored encrypted and never shown again; an empty field later means "keep"); "Mailbox address" – the mailbox email address.
4. "Folder" – `Inbox` (the inbox, whatever the mailbox language). Another folder is given by its name, a subfolder with "/" (e.g. `Inbox/Incidents`); then make sure yourself that reports and reporter replies get there.
5. "Check every (minutes)" (at least 5), "What to do with emails that have been read", "Take emails received since" – enter the time of connecting: older emails are not taken, and moving the date back turns old emails into unconfirmed events.
6. Press "Save". Then, in the same place, "Test the mailbox connection" (uses the saved settings; if "Check the mailbox" is ticked, the mailbox is also checked right away – new emails are taken and "Last check" is updated) and "Send a test email" (it arrives at your, the signed-in administrator's, address – this checks the `Application Mail.Send` right).
7. On the same page, enter `mx.microsoft.com` in the field "Receiving mail server name (for authentication results)" – Exchange Online signs the SPF, DKIM and DMARC results of received emails with this name. The field is required when the mailbox is checked: without it the system verifies no sender. You may leave the field "Own mail domains" empty – the domain of the mailbox address will be entered. Note: Exchange Online hands the email over re-encoded, so the system itself can check only the signed headers of the email, while Microsoft 365 checks the text when it receives the email. The email page shows this as the tag "DKIM (iKSS): valid for the headers"; the sender counts as verified when the Microsoft 365 record contains "dkim=pass" for the sender domain and "dmarc=pass".

What the connection test may show:

- "The mailbox connection works. Emails in the folder: n." – all is well. The first real check runs within a minute; until then "not checked yet" is shown.
- "the application has no rights to this mailbox" – rights were not granted (step C) or are not yet in effect.
- "Microsoft rejected the tenant ID, application ID or client secret" – a wrong ID, or the secret is wrong or expired.
- "no such mailbox" – a wrong address.
- "could not reach Microsoft servers" – the server cannot reach `login.microsoftonline.com` or `graph.microsoft.com` (firewall, proxy).

### Good to know

- With Microsoft 365, ALL system emails are sent from the same mailbox and stay in its "Sent Items": emails to reporters, deadline reminders, NKSC warnings, temporary passwords, notices about new emails. No separate SMTP is needed.
- Exchange replaces the sender name with the mailbox display name (e.g. "Incidents"). The thread headers (In-Reply-To, References) and Message-ID are kept, so reporter replies are attached to the event.
- After switching the receiving method (Microsoft 365 ↔ IMAP) and saving, the other method's sign-in data is deleted from iKSS. To switch back it must be entered again, and Entra does not show the secret "Value" again – you would have to create a new client secret.
- When the secret is about to expire: Entra → App registrations → `iKSS` → Certificates & secrets → New client secret, enter the new "Value" in the "Mailbox" section and save. Delete the old secret once the connection test shows the connection works.

Microsoft documentation: RBAC for Applications – `https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac`; registering an application – `https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app`; connecting to Exchange Online PowerShell – `https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell`.

## 11. Licence

© 2026 CYBERS.LT iKSS is distributed under the GNU Affero General Public License, version 3 only (file `LICENSE`); it comes without any warranty. The source code of the program is in the `program/` directory of the release file. Third-party libraries are in `program/vendor/`, each under its own licence.
