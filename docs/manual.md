# iKSS – user guide

The same text as "User guide" in the application. Installation and maintenance – in a separate file [installation.md](installation.md).

- [Getting started and signing in](#pradzia)
- [Basic concepts](#savokos)
- [Unconfirmed events (emails)](#laiskai)
- [Events](#ivykiai)
- [Actions and tasks](#veiksmai)
- [Incidents](#incidentai)
- [NKSC reports](#nksc)
- [Deadlines, alerts, calendar](#terminai)
- [Systems and servers](#registras)
- [Reports and export](#ataskaitos)
- [Administration](#admin)
- [Frequently asked questions](#patarimai)
- [Installation and maintenance](installation.md)

<h2 id="pradzia">Getting started and signing in</h2>

<h3>What iKSS is</h3>
<p>iKSS is a cybersecurity information system. It is used to register and investigate cyber events and incidents and to calculate the deadlines for reports to NKSC, while the register of information systems and servers shows everything that has happened to each system or server: data changes, events, tasks and their completion.</p>
<p>The menu leads to the main parts: <strong>Events</strong>, <strong>Incidents</strong>, <strong>Systems</strong>, <strong>Servers</strong>, <strong>Reports</strong>, <strong>Calendar</strong>, <strong>User guide</strong>. The administrator and the auditor also see <strong>Settings</strong> and <strong>Audit log</strong>. At the bottom of the menu there are the alert icon with a count, the language switch (LT / EN), your account and sign-out.</p>

<h3>Roles</h3>
<table>
<thead><tr><th>Role</th><th>What it can do</th></tr></thead>
<tbody>
<tr><td><strong>Administrator</strong></td><td>Everything: manages users, settings and lists, creates systems and servers, changes the investigator of any event or incident, removes artifacts, reopens events from which an incident has already been registered.</td></tr>
<tr><td><strong>Investigator</strong></td><td>Sees all events and incidents. Registers new ones, but changes only those of which they are the investigator. Changes the data, responsible persons and software packages of systems and servers, but does not create new systems or servers. Does not see settings, users or the audit log.</td></tr>
<tr><td><strong>Auditor</strong></td><td>Sees everything (including settings and the audit log) but changes nothing. Can export and download artifacts.</td></tr>
</tbody>
</table>

<h3>First sign-in</h3>
<ol>
<li>The administrator creates an account for you and passes you a temporary password (or it arrives by email).</li>
<li>In the sign-in window enter your email address and the temporary password.</li>
<li>Open an authenticator app on your phone (e.g. Microsoft Authenticator, Google Authenticator, Aegis) and scan the QR code shown on the screen. Enter the 6-digit code shown by the app.</li>
<li>The system will show 8 recovery codes. They are shown <strong>only once</strong> – copy them ("Copy all codes") and keep them somewhere safe, apart from your password. Each code signs you in once when your phone is not at hand.</li>
<li>Create a permanent password: at least 12 characters.</li>
</ol>

<h3>Everyday sign-in</h3>
<p>Enter your email and password, then the 6-digit code from the app (or a recovery code). The code must be entered within 10 min. of the password. After 5 failed attempts you will be able to sign in only after 15 min. After 15 min. of inactivity the system signs you out by itself, and 4 hours after sign-in it always signs you out – even while you are working. The administrator changes both times in the General settings.</p>
<p>When your password or second factor changes, your other sessions (e.g. on another computer) are ended.</p>

<h3>My account</h3>
<p>On the My account page (at the bottom of the menu, by clicking your name):</p>
<ul>
<li><strong>Change password.</strong></li>
<li><strong>Create new codes</strong> – new recovery codes; the old ones stop working. You can see how many unused codes are left.</li>
<li><strong>Remove setup</strong> (when changing phone or app) – the current setup and the recovery codes are removed, you will be signed out, and at sign-in you will scan a new QR code.</li>
<li>Both actions require your password and a code again: after you press the button these fields appear; confirm with the same button or press "Cancel".</li>
<li><strong>Email reminders</strong> – you always receive emails about the deadlines of the events and incidents you investigate (if reminders are enabled in the settings). The administrator also sees here whose reminders they receive copies of; after pressing "Edit" they can tick "All investigators" or particular investigators and save.</li>
</ul>
<p>If you lose both your phone and your recovery codes, contact the administrator: they will remove the TOTP setup and you will set up the app again at sign-in.</p>

<h2 id="savokos">Basic concepts</h2>
<dl>
<dt>Unconfirmed event (T-1, T-2…)</dt>
<dd>An email received in the system mailbox. It becomes a real event only when it is confirmed; until then it has no investigator, no deadlines and no real number.</dd>
<dt>Event</dt>
<dd>Any cybersecurity case that has to be investigated or dealt with (e.g. a suspicious email, a vulnerability, a disruption). It can become an incident at any time.</dd>
<dt>Incident</dt>
<dd>A case that may have to be reported to NKSC. Types: <strong>Near miss</strong>, <strong>Minor</strong>, <strong>Major</strong>. It has its own numbering and NKSC fields.</dd>
<dt>Action</dt>
<dd>An entry in the course of an event or incident: what was done, decided or received. Actions are only added – a recorded action can be neither changed nor deleted.</dd>
<dt>Task</dt>
<dd>An action that somebody has to carry out (e.g. the IT department). It has an assignee, an optional deadline and a helpdesk number. While there are unfinished tasks, an event cannot be closed and an incident investigation cannot be completed.</dd>
<dt>Artifact</dt>
<dd>A file attached to an event (an email, a log, a screenshot). All files are stored encrypted, and the SHA-256 checksum of each is verified.</dd>
<dt>Indicator</dt>
<dd>An IP address, domain, URL, CVE, file hash and so on. The system extracts them from the title, description and action text by itself; they can also be added by hand.</dd>
<dt>System, server, software package</dt>
<dd>Register entries. A system runs on servers; software packages (with versions) are recorded for servers only.</dd>
<dt>Investigator</dt>
<dd>The person responsible for an event or incident. An event cannot be left without an investigator.</dd>
</dl>

<h2 id="laiskai">Unconfirmed events (emails)</h2>

<h3>How emails get into the system</h3>
<p>If the administrator has connected a mailbox on the "Mailbox" page and enabled checking it, every new email in the specified folder becomes an <strong>unconfirmed event</strong> T-n. Exceptions: a later email of the same thread from the same sender is attached to the email that is still waiting, and a reporter's reply to a system email is attached to the event (see "Replies from the reporter"). At the top of the event list the Unconfirmed events button shows how many of them are waiting (if there are any, it is highlighted).</p>
<p>The email page shows the text, the attachments, the most important headers and the route of the email through the servers. Tags help to assess the sender:</p>
<ul>
<li><strong>external sender</strong> – the email is not from the domains the administrator entered in "Own mail domains" (the "Mailbox" page);</li>
<li><strong>sender domains differ</strong> – From, Reply-To and Return-Path do not match (a common sign of spoofing);</li>
<li><strong>SPF, DKIM, DMARC</strong> results; the tag "unverified" means that they cannot be trusted (no name in "Receiving mail server name (for authentication results)" in the same card, or the email arrived before it was entered);</li>
<li><strong>DKIM (iKSS)</strong> – the system itself checked the signature of the email against the public key of the sender domain, without relying on what the mail server wrote: "valid", "not valid" (the header list says why, e.g. the text was changed after signing), "no signature" or "could not be checked". Emails received through Microsoft 365 may show "valid for the headers": Exchange hands the email over re-encoded, so Microsoft 365 checks the text when it receives the email and the system checks the signed headers;</li>
<li><strong>automatic email</strong> (an auto-reply, a bounce, a bulk email) – such an email is not replied to, replies to it are not attached by themselves, and no new-email notice is sent about it. It is in the list of unconfirmed events like any other.</li>
</ul>
<p>The email itself (.eml) and its attachments are stored encrypted and are never opened in the browser – only downloaded.</p>

<h3>What to do with an email</h3>
<ul>
<li><strong>Confirm as an event</strong> – the new event form opens: the title, the reporter and their email are filled in from the email, and the email text is placed in "Description". The tick box "Send the reporter a reply that the event has been registered" is ticked in advance – the reporter receives an email with the event number in the subject, and their replies are attached to the event by themselves. No reply is sent to an automatic email.</li>
<li><strong>Register as an incident</strong> – the incident form opens with the email text placed in the field "Report". No reply is sent to the reporter this way.</li>
<li><strong>Attach to an existing event</strong> – the email becomes an action in the selected open event or incident, and its attachments become its artifacts. An investigator sees only the events they investigate, the administrator all open ones.</li>
<li><strong>Reject</strong> – the email disappears from the list but stays on the "Rejected" page (the reason is optional). One rejected by mistake can be restored by the administrator.</li>
</ul>
<p>When an email is confirmed, the email itself (.eml) and its attachments become artifacts of the event, and later emails of the same thread become actions.</p>
<p>The email list has a search (subject, sender, text) and export to PDF and CSV; the "Rejected (n)" button leads to the list of rejected emails. Users chosen by the administrator (in "Who is notified about a new received email") receive an email about new unconfirmed events.</p>
<p>Emails can be handled by the administrator and the investigator; the auditor only sees them.</p>

<h3>Replies from the reporter</h3>
<p>When the reporter replies to an email from the system, the reply is automatically recorded as an action of that event if: the subject contains the event number in square brackets (e.g. [EV-12]), the sender is its reporter (the same address as "Reporter email"), the email is not automatic and the sender is verified by two independent checks – the receiving mail server verified the sender (DMARC) and the system itself checked the signature of the email (DKIM) against the public key of the sender domain. Both are needed: an email without a signature of the sender domain, or one changed on the way (e.g. forwarded through a system that alters the text), is not entered by itself. When the mailbox is Microsoft 365, Microsoft 365 checks the text when it receives the email (its record must contain "dkim=pass" for the sender domain) and the system checks the signed headers. If the event is already closed, such a reply opens it again; if the event has become an incident, the email is handled as a new report. An email with an event number whose sender is not verified or that is not written by the reporter of the event stays among the unconfirmed events with the red warning "POSSIBLE FORGERY" – in the list and on the email page. If it is real after all, attach it with the button "Attach to an existing event". For the system to be able to verify senders, the receiving mail server name must be entered on the "Mailbox" page – until it is, all such emails are marked red.</p>

<h2 id="ivykiai">Events</h2>

<h3>Event list and search</h3>
<p>The event list is the start page. Incidents are not shown in it (they are under the "Incidents" menu item), but an event from which an incident has been registered shows the incident number.</p>
<p>Search looks by number, title, description, action text, reporter, helpdesk number, system, server and the event's indicators (IP, domain, CVE). Filters: <strong>Status</strong> (by default only open; "Closed" or "All" can be chosen), <strong>Investigator</strong> ("Mine only", for the administrator also other investigators), <strong>Severity</strong>, <strong>Event type</strong>, <strong>Taxonomy</strong>. The list with the same filters can be exported to PDF or CSV. The tag <strong>overdue</strong> shows that the due date of the event has passed or that one of its tasks is overdue.</p>
<p>The Indicator search button finds the events that mention an IP address, a domain or another indicator (you can also search by subnet, e.g. 10.1.2.0/24). Enter the full SHA-256 hash of a file to also find the events and incidents where that file was uploaded as an artifact, even if the hash is not mentioned in the text.</p>

<h3>Registering a new event</h3>
<p>In the event list click <strong>New event</strong>. Fill in:</p>
<ul>
<li><strong>Title</strong> and <strong>Description</strong>;</li>
<li><strong>Event type</strong> (required; cannot be changed after registration) and <strong>Severity</strong> (optional);</li>
<li><strong>Taxonomy “Incident”</strong> – the NKSC classification; shown and required only for types marked "Requires taxonomy" in the "Event types" list;</li>
<li><strong>Investigator</strong> – the registering investigator is entered automatically; only the administrator can choose another one;</li>
<li><strong>Reporter</strong> – name and email, if somebody reported it;</li>
<li><strong>Due date</strong> – optional; once it has passed, the event is marked "overdue";</li>
<li><strong>Systems</strong>, <strong>servers</strong>, <strong>software packages</strong> affected by the event – only for types marked "Uses SSP";</li>
<li><strong>Repeat</strong> – only for types marked "Can repeat": every week (on the chosen days), every month (on the chosen day or the last day of the month), every year. The field "Every how many weeks or months" takes a number: with "every month", 3 means once a quarter and 6 once every half year (months are counted from the month of registration); with "every week", 2 means every second week. A date until which to repeat can be set; at least one repetition must fit before it. On every repetition day the system registers a copy of this event by itself (title, description, type, investigator, systems, servers, a deadline the same number of days later) with a number from the same sequence and a tag at the end, for example EV-12-PAS. If the system was down that day, the event is registered later with the mark "created late". The repetition is stopped by closing any of the events and ticking "Do not repeat any more";</li>
<li><strong>Attach files</strong> – only when registering (later, files are added on the event page).</li>
</ul>
<p>When a system is chosen, the server list keeps only the servers of that system, and the package list only the packages of those servers.</p>
<p>If the system says that numbering is not set, registering is not possible yet: the administrator must set the numbering first (they are taken to its page automatically).</p>

<h3>Event page</h3>
<p>At the top are the data and the related lists (systems, servers, software packages, indicators, artifacts), below them the course of actions. Buttons in the header:</p>
<ul>
<li><strong>Edit details</strong> – the administrator and the investigator of the event can edit while the event is open. Only the administrator changes the investigator.</li>
<li><strong>Data history</strong> – who changed what and when (old and new value).</li>
<li><strong>Register incident</strong> – see the "Incidents" chapter.</li>
<li><strong>Artifacts (N)</strong> – the list of all the event's files with SHA-256 and upload.</li>
<li><strong>Close event</strong>, <strong>Reopen</strong>, <strong>Export PDF</strong>. An event from which an incident has been registered can be reopened only by the administrator. Reopening removes the closing outcome (it stays in the history).</li>
</ul>

<h3>When two people change the same record</h3>
<p>It can happen that while your "Edit details" form is open, someone else changes the same event (or you do so yourself in another browser window). The system does not let this pass silently. The same applies to incidents, systems and servers.</p>
<ul>
<li><strong>You changed different fields.</strong> Saving works as usual: your changes are stored and the other person's changes stay. After saving, the yellow message "While you were editing, … changed" tells you who changed which fields in the meantime. There is nothing to do – just be aware that the record now differs from what you saw when you opened the form.</li>
<li><strong>You both changed the same field.</strong> Nothing is saved. The form comes back with all the values you entered, and a red block at the top shows a table: the field, the value now saved by the other person, and your value. Choose:
<ul>
<li><strong>Save mine</strong> – your value is stored in those fields; the other person's value remains visible in the data history;</li>
<li><strong>Keep theirs</strong> – the other person's value stays in those fields and all your other changes are saved.</li>
</ul>
Before clicking you can still correct any field in the form. Until you click one of the buttons your changes are not saved – do not close the page.</li>
</ul>
<p>Who changed what and when is always shown on the "Data history" page.</p>

<h3>Indicators</h3>
<p>The system extracts IP addresses, domains, URLs, email addresses, CVEs and file hashes from the event's title, description and action text by itself (it also understands "defanged" notation, e.g. <code>evil[.]com</code>, <code>hxxp://</code>). Only types that have a field in use in the "Indicator fields" list are extracted. Others (a port, a MAC address, an account and so on) can be added by hand. An indicator removed by hand does not come back from the same text. Click a value to see where else it is mentioned.</p>

<h3>Artifacts</h3>
<p>Files are uploaded when registering the event, in the action form or on the "Artifacts" page (up to 10 files at a time). The investigator of the event or the administrator can upload them while the event is open; everybody can download them. Every download is recorded. The <strong>Check integrity</strong> button decrypts the file and compares the SHA-256 – this also works in a closed event. Only the administrator can <strong>Mark as removed</strong> (with a reason, the password and a code) – the record stays with the tag "removed".</p>

<h3>Software packages in an event</h3>
<p>If a software package is linked to an event or a task, before closing the system will ask what was done with it: <strong>version changed</strong> (enter the new one – it will be written into the server's package history), <strong>removed</strong> or <strong>unchanged</strong>. The tag "awaiting decision" next to a package lets you record this at any time without closing anything.</p>

<h3>Closing an event</h3>
<p>Click <strong>Close event</strong> and choose the <strong>closure outcome</strong>. If the event is left unresolved, tick the reasons and describe what remains (this goes into "Unresolved statistics"). An event cannot be closed while there are unfinished tasks. A closed event can no longer be changed; if needed, click <strong>Reopen</strong>.</p>

<h2 id="veiksmai">Actions and tasks</h2>

<h3>Recording an action</h3>
<p>On the event page click <strong>Create action</strong> – the form is below the action list. Enter what was done, decided or received; you can specify the date and time, a system, a server, a software package and attach files. A recorded action cannot be changed or deleted – correct a mistake with a new action.</p>
<p>The checkbox <strong>Send this action to the reporter by email</strong> (shown when the event has a reporter address) sends the action text to the reporter in the same email thread. Actions that are not ticked stay in the system only.</p>

<h3>Tree and timeline</h3>
<p>Click <strong>Reply</strong> next to any action – the new action becomes its branch (e.g. a branch of the investigation). The <strong>Tree</strong> view shows the branches, <strong>Timeline</strong> shows all actions in a row by time. The sort order (oldest or newest first) can be switched.</p>
<p>The <strong>New event</strong> button next to an action creates a separate event originating from that action; the new event keeps an unchangeable "Origin" block.</p>

<h3>Tasks</h3>
<p>In the action form choose the type <strong>Task</strong> and specify:</p>
<ul>
<li><strong>Assignee</strong> (required) – who carries it out (e.g. the IT department);</li>
<li><strong>Deadline</strong> – from that assignee's list of deadlines, in days, or <strong>Or due date</strong> – a date of your own (optional);</li>
<li><strong>Helpdesk ticket no.</strong> – if the task has been passed to the IT helpdesk system (the system is not connected to it – the task has to be entered there by hand).</li>
</ul>
<p>When it is done, click <strong>Mark as done</strong> next to the task and enter a note (if empty – "Task done."), the date and the closure outcome. Once the deadline has passed, the task is marked "overdue" and appears in the alerts, the calendar and the reminder emails.</p>

<h2 id="incidentai">Incidents</h2>

<h3>Registering an incident</h3>
<p>An incident can be registered in three ways:</p>
<ul>
<li><strong>From an event</strong> – <strong>Register incident</strong> on the event page (available to the investigator of that event and the administrator). The title, taxonomy, systems, servers, the event description (into the NKSC field "Report") and – when the administrator registers it – the investigator are carried over. The event is closed (only the administrator can reopen it) and the reporter receives a last email; unfinished tasks continue in the incident, unresolved software packages are carried over. One event – one incident.</li>
<li><strong>New</strong> – the <strong>New incident</strong> button on the Incidents page.</li>
<li><strong>From an unconfirmed email</strong> – "Register as an incident".</li>
</ul>
<p>First choose the <strong>type</strong> – the NKSC fields shown depend on it. All fields with an asterisk are required; if a value is not known yet, enter "Nežinoma" (unknown). The field "Location, equipment or information system" is filled in from the selected systems and servers. The time the disruption was resolved cannot be earlier than "When we learned of it".</p>
<p>When registering from an event, the event registration date is carried over into the field "Date and time when the cyber incident occurred or was detected" (on the incident page – "When we learned of it") – it has to be corrected, because the NKSC deadlines are counted from it.</p>

<h3>Changing the type</h3>
<p>The type of a registered incident cannot be changed. If the type turns out to be different, the administrator clicks <strong>New incident (from this incident)</strong>: a form opens with all the information, in which another type can be chosen. Both incidents will be linked, and the old one stays unchanged.</p>

<h3>Incident page</h3>
<p>At the top is the <strong>Details</strong> block (with the folded <strong>Information from the event</strong> – read-only), then <strong>Incident fields</strong> (NKSC fields), <strong>NKSC reports</strong> and <strong>Actions</strong>. Actions, tasks, artifacts and indicators work in the same way as in an event.</p>

<h3>End of investigation</h3>
<p>Click <strong>Investigation completed</strong>. The page that opens shows what is still in the way (unfinished tasks, unconfirmed mandatory NKSC reports). If there are no obstacles, briefly enter the grounds for completing the investigation (e.g. the findings are approved, the incident is contained) and click <strong>Save and complete the investigation</strong>. The investigation report itself is uploaded beforehand as an action or an artifact. If needed – <strong>Resume investigation</strong> (the completion record is removed; a new one is needed to complete it).</p>

<h2 id="nksc">NKSC reports</h2>

<h3>Deadlines by incident type</h3>
<p>Deadlines are counted from the field "When we learned of it". Default values (the administrator can change them in the settings):</p>
<table>
<thead><tr><th>Type</th><th>Stages and deadlines</th></tr></thead>
<tbody>
<tr><td><strong>Major</strong></td><td>Early warning – within 24 h; incident notification – within 72 h; intermediate report – only at the request of NKSC; final report – within 1 month(s) of the notification (or of containment, if a progress report has been submitted; choose it in the form of the "Final report" stage).</td></tr>
<tr><td><strong>Minor</strong></td><td>Notification – within 72 h; final report – within 1 month(s) (if it is not needed, this is marked in the form of the "Final report" stage).</td></tr>
<tr><td><strong>Near miss</strong></td><td>Not reported to NKSC – such an incident has no page for copying NKSC fields and no reports card; there are no deadlines or alerts.</td></tr>
</tbody>
</table>
<p>When less than the configured share of the term is left (25 % by default), the stage is marked "deadline approaching" and the investigator receives an email; a second email follows when the deadline passes.</p>

<h3>How to report and confirm</h3>
<ol>
<li>On the incident page click <strong>NKSC report</strong> – you will see all the NKSC form fields in form order with the buttons "Copy" and "Copy all". The system itself sends nothing to NKSC – copy the values into the NKSC system.</li>
<li>After submitting the report, confirm the stage in the <strong>NKSC reports</strong> card of the incident: when, how (NKSC system, by email, by phone), the registration number, who reported, a note and, if needed, a copy (a file). The confirmation can be corrected.</li>
</ol>
<p>The card banner always shows the nearest pending stage and its deadline. Once the incident notification is confirmed, an early warning that was not submitted is considered no longer needed.</p>

<h3>Progress report and containment (Major)</h3>
<p>If the incident is still not contained after a month, confirm a <strong>progress report</strong> instead of the final report. The stage "Information update" is then reminded every month until you enter the containment date with the <strong>Incident contained</strong> button. The final report is due a month after containment.</p>
<p>If NKSC has asked for an intermediate report, click <strong>NKSC asked for an intermediate report</strong> and enter the deadline.</p>

<h2 id="terminai">Deadlines, alerts, calendar</h2>

<h3>Alerts</h3>
<p>The bell icon at the bottom of the menu shows the number of active alerts. The Alerts page lists the NKSC stages (the early warning and the notification from the moment the incident is registered, the others when the deadline is approaching or has passed), overdue tasks, overdue events and waiting unconfirmed events. An investigator sees the alerts of their own events, the administrator and the auditor those of all events. The administrator also sees system health alerts here (the mailbox is unreachable, a backup failed, the certificate is about to expire and so on). Three of them go away by themselves: "Emails are still waiting in the mailbox" – when a later check takes them all; "No backup was made yesterday" – once the next backup is made (a missed backup is not repeated); "the certificate uploaded … is not installed" (the web server did not confirm it within a minute) – after the certificate is uploaded again. System emails are not sent again: if an email could not be sent, this is written to the audit log and shown here until its cause is gone or until the next such email (for example, the next day's) is sent.</p>

<h3>Calendar</h3>
<p>The Calendar shows all items with deadlines: tasks, event due dates, NKSC stages. Colours: overdue, approaching, planned, done. Filters: whose, kind of item, severity, event type, status (with "no deadline" ticked, tasks without a deadline are shown too). Above the calendar are the items overdue from earlier months.</p>

<h3>Email reminders</h3>
<p>If the administrator has enabled them, an investigator receives an email once a day at the configured time with the approaching and missed deadlines of their events (if there is nothing to remind about, no email is sent). NKSC deadline emails are sent at once, and approaching and missed stages are also repeated in the daily email. With reminders switched off, NKSC emails are not sent either (the alerts in the system and the calendar keep working). The administrator can request copies of other investigators' reminders on the "My account" page.</p>

<h2 id="registras">Systems and servers</h2>

<h3>Register</h3>
<p>Systems and Servers are the register of information systems. All roles can see it. New systems and servers are created by the administrator; the data of existing ones is changed by the administrator and the investigator. An entry that is no longer used is not deleted – the administrator marks it "not in use", and it stays with its whole history.</p>
<p>Search in the system list also finds by the software packages and versions of its servers.</p>

<h3>System</h3>
<p>System data: description, version, importance category, developer, deployment started, in production since, responsible persons (role + person), servers (architecture element + server), architecture notes. "In production since" cannot be earlier than "Deployment started". Buttons on the system page:</p>
<ul>
<li><strong>Architecture diagram</strong> – the system draws it by itself: users → network perimeter → user interface → core applications → integration and connections → data; at the side – supporting services and unassigned. The place of an element in the diagram is set in "Lists → Architecture elements". Layers:
<ul>
<li><strong>Network perimeter</strong> – what a request passes first when it enters the network: firewall, WAF, load balancing, proxy, VPN.</li>
<li><strong>User interface</strong> – what users see and connect to: website, portal, web server.</li>
<li><strong>Core applications</strong> – the program logic doing the work behind the interface: application servers, APIs.</li>
<li><strong>Integration and connections</strong> – passes requests between applications and data or holds them for a while: message queues (MQ, Kafka, RabbitMQ), service bus (ESB), cache (Redis).</li>
<li><strong>Data</strong> – where data is stored: databases, file storage (NAS, SAN).</li>
<li><strong>Supporting services</strong> – not on the request path, but needed by the system: backups, monitoring, directory (AD, LDAP), DNS, NTP, email, logs. Shown at the side of the diagram.</li>
<li><strong>Unassigned</strong> – elements whose layer was not recognised. Shown at the side of the diagram; fix the layer in &quot;Lists → Architecture elements&quot;.</li>
</ul></li>
<li><strong>Software packages on servers</strong> – the packages of all servers of the system in one table (read-only).</li>
<li><strong>Edit details</strong>, <strong>Data history</strong>, <strong>Timeline</strong>, <strong>Export PDF</strong>.</li>
</ul>

<h3>Server</h3>
<p>Server data: name (DNS name), description, type, environment, location, whether the server is in a domain and the domain name, operating system and its version, IP addresses, responsible persons. The name may contain only Latin letters, digits, a hyphen and a dot (for example "srv-01.company.com"); spaces are not allowed. A VLAN can be specified for each IP address – the address must then be within the subnet of that VLAN; if no VLAN is specified, it is picked by the address.</p>
<p><strong>Software packages</strong> are managed on the server's package page: a new package is added in the bottom row, and an existing one has "Change version" or "Remove". Everywhere you can specify the event because of which the change is made (an investigator – their own open event, the administrator – any open event) – the change is then visible in the event too. Marking a package "removed" in an event also removes it from the server's packages, "version changed" changes the server package version. At the bottom is the software package history.</p>

<h3>History and timeline</h3>
<p><strong>Data history</strong> – every change of a field with the old and new value, the author and the date. If a field, person, IP or package has more than one change, its name becomes a link – clicking it shows only its history. This history stays after a server, system, person, package or domain is renamed: the entries with the previous name and the rename itself are shown, and the top of the page gives the previous name and until when it was used. The same applies to the systems and servers linked to an event and to the AD servers of a domain on the "Lists" page.</p>
<p><strong>Timeline</strong> – everything that has happened to a system or server in one sequence: changes, related events and incidents, tasks (when they were assigned, done or became overdue) and the actions that mention it.</p>

<h3>Values from lists</h3>
<p>Many fields (persons, roles, operating systems, locations, VLANs, packages and others) are chosen from lists. If the value you need is missing, it can be typed straight into the form. The lists are managed by the administrator; a renamed value changes everywhere.</p>

<h2 id="ataskaitos">Reports and export</h2>

<h3>Reports</h3>
<p>The Reports menu item has four sections; the first three have a period selection. Event and incident statistics without a period show this year (they can be grouped by week, month or year), "Unresolved statistics" – the whole period:</p>
<ul>
<li><strong>Event statistics</strong> – new events, breakdown by type and severity, tasks, response times;</li>
<li><strong>Incident statistics</strong> – incidents by type, NKSC reporting stages, times from "When we learned of it" to registration, to the first action and to the end of the investigation;</li>
<li><strong>Unresolved statistics</strong> – closed events and tasks that were left unresolved, with the reasons (filters: reason, system, server, investigator);</li>
<li><strong>Software packages</strong> – choose a package to see the servers where it is installed, the installed version and the systems that use those servers. The version is optional; if given, it is matched from the start ("8.4" finds 8.4.1 and 8.4.12). Removed packages are not shown.</li>
<li><strong>Recurring events</strong> – all repetitions: when and by whom started, the event, the frequency, how many times registered, when the next one is due, whether it is running. "Stop" opens the closing of the latest event with "Do not repeat any more" ticked; if the latest event is already closed, reopen it and close it with "Do not repeat any more". Here the administrator changes the investigator of a running repetition (for the next events).</li>
</ul>
<p>All roles can see and export the reports.</p>

<h3>Export to PDF and CSV</h3>
<ul>
<li><strong>Event or incident</strong> – the "Export PDF" button: all the data, the course in chronological order and the list of artifacts with SHA-256. By default the course includes only the actions sent to the reporter and the reporter's emails; one checkbox adds the internal actions as well. Image artifacts can be included.</li>
<li><strong>System or server</strong> – the current data and the timeline of the selected period.</li>
<li><strong>Lists</strong> (events, incidents, unconfirmed events, systems, servers, timeline, calendar, audit log), <strong>data history</strong> and <strong>reports</strong> – PDF and CSV. The whole list with the applied filters is exported; a PDF is made from at most 500 rows for a narrow list (audit log, data history, packages report) and from 200 rows for the others – for a longer list the system does not make a PDF and suggests narrowing the filters or exporting to CSV, which has no limit.</li>
</ul>
<p>Every export is recorded in the audit log.</p>

<h2 id="admin">Administration</h2>
<p>This chapter is visible to the administrator and the auditor. The auditor can only view the settings.</p>

<h3>How settings are changed</h3>
<p>Settings menu: General, Users, Numbering, Mailbox, Emails to the reporter, Reminders, NKSC reporting deadlines, Artifacts, S3 storage, Lists, Backups, Integrity check, HTTPS certificate, Update.</p>
<p>Saved values are shown as text, passwords only as "Set" or "Not set". To change them, press <strong>Edit</strong> – the fields appear with their explanations – then <strong>Save</strong> or <strong>Cancel</strong>. Each section or card is saved separately. If saving fails, the form stays open with the values you entered and the explanation of the error.</p>

<h3>First steps in a new system</h3>
<ol>
<li>Numbering – until it is saved, events and incidents cannot be registered.</li>
<li>General – organisation name, language, time zone, session length (sign-out after inactivity and the longest session since sign-in) and the additional addresses the system answers at.</li>
<li>HTTPS certificate – until the organisation's certificate is uploaded, browsers show a warning.</li>
<li>Mailbox – receiving and sending email.</li>
<li>Users, Lists (persons, assignees and their deadlines, operating systems, VLANs…), then systems and servers.</li>
<li>Backups and Integrity check – make sure they are enabled.</li>
</ol>

<h3>Users</h3>
<p><strong>New user</strong>: name, email, role. After saving, a temporary password is shown (only once) – copy it or send it by email. On the user page: <strong>Create a new temporary password</strong> and <strong>Remove TOTP setup</strong> (if the phone is lost). The role is changed and the account disabled through <strong>Edit details</strong> – untick "Account active"; the user's records remain. You cannot do this to yourself: change your own password and TOTP in "My account". The role of the last active administrator cannot be changed and that account cannot be disabled. An investigator who has unfinished events or incidents or running recurring events cannot be disabled or made an auditor – the edit form shows what to hand over first.</p>

<h3>Numbering</h3>
<p>Events and incidents are numbered separately: a fixed text (e.g. "EV-", "INC-") + an increasing number. With "Start from 1 every year" ticked, the system inserts the year by itself (INC-2026-1). The field "Next number" is where numbering continues; leading zeros (e.g. 0001) set the number of digits. The texts for events and incidents must differ; "T-" and square brackets are not allowed. When changing the numbering you can keep the existing numbers or rewrite all of them (tick "I understand that existing numbers will be changed") – rewriting also changes the numbers already given to NKSC, so it should be avoided; earlier numbers remain for search and for replies to old emails. Unconfirmed events are always numbered T-1, T-2… Recurring events are numbered from the same event sequence, with a tag added at the end of the number (by default "PAS", for example EV-12-PAS); the tag can be changed or left empty.</p>

<h3>Mailbox and emails</h3>
<p>On the "Mailbox" page all settings are in one card: the tick box "Check the mailbox" (until it is ticked, no emails are taken), the receiving method and its details, how often to check (not more often than every 5 minutes; one check takes at most 20 emails, oldest first, the rest follow in the next checks), what to do with emails that have been read, from when to take emails, the receiving mail server name (which server to believe when it verifies the sender: Microsoft 365 – "mx.microsoft.com", iCloud – "icloud.com", Gmail – "mx.google.com") and your own mail domains (an external sender is marked by them). The last two are required when the mailbox is checked; if the own domains field is left empty, the domain of the mailbox address is entered. In the same place you tick who is notified about new emails. When the method is switched and saved, the sign-in details of the other method are deleted.</p>
<p>Two methods: <strong>IMAP</strong> (server, user, password, folder; for sending – SMTP server, port and sender address, signing in with the same user; until the SMTP server is entered, the system sends no email; the connection is always encrypted – with "STARTTLS" the server must offer it, otherwise no email is sent) or <strong>Microsoft 365</strong> (an application registered in Entra: directory (tenant) ID, application (client) ID, client secret, mailbox address). How to register the application and grant it rights to one mailbox only – step by step in the <a href="installation.md">Installation and maintenance</a> chapter, part 10 "Connecting a Microsoft 365 mailbox". Do not grant rights in Entra "API permissions" – they would apply to every mailbox in the organisation. All system emails are also sent through the same mailbox. Use a mailbox or folder dedicated to event reports only – every email that lands there becomes an unconfirmed event.</p>
<p>The buttons "Test the mailbox connection" and "Send a test email" (it comes to your address) test the saved settings. An email that is too large (over 60 MB) or that cannot be read or stored is skipped so that it does not hold up the others: it stays untouched in the mailbox, and the audit log gets the entry "Email skipped" with the reason. An email sent by the system itself that comes back to the same mailbox (for example when a temporary password or a reminder is sent to the mailbox address) is skipped as well: it does not become an unconfirmed event. Only an email from the sending address of the system whose sender is verified (DMARC and DKIM) is treated as its own; an unverified email with the same address is taken in the usual way.</p>
<p>The <strong>Emails to the reporter</strong> section has three emails: "Event registered", "Investigator reply (action)" and "Last email when the event becomes an incident". For each, the subject and the text with placeholders (:number, :title, :text, :org, :app) are set. The number in the subject "[:number]" is required – a reporter's reply is attached to the event by it; if you leave it out, the system adds it.</p>
<p>The Microsoft 365 client secret has an expiry date – the system warns a month before it.</p>

<h3>Reminders and NKSC deadlines</h3>
<p><strong>Reminders</strong>: enabled or not, the sending time, how many days before a deadline to remind (e.g. "3, 1, 0"), how often to remind about overdue items. <strong>NKSC reporting deadlines</strong>: hours and months according to the Law on Cyber Security and the National Cyber Incident Management Plan, and the "deadline approaching" threshold in percent. With reminders switched off, NKSC deadline emails are not sent either; the alerts in the system and the calendar keep working. Administrators also receive a separate <strong>System alerts</strong> email: once a day, half an hour before the daily email, and only when there are active system alerts (mailbox, expiry of the mail secret or the HTTPS certificate, backups, integrity check). It lists all alerts active at that time; it is sent even when deadline reminders are switched off. Every email the system sends (a reminder or an alert) is recorded in the audit log: to whom, which email and when; a failed one too.</p>

<h3>SIEM: sending audit log entries</h3>
<p>The SIEM section switches on sending audit log entries to a SIEM or log server. Every new entry (sign-in, view, change, export) is sent at once as a syslog message according to RFC 5424. Old entries are not sent – they can be exported on the "Audit log" page. The <strong>Send a test message</strong> button checks the connection (action <code>siem.test</code>).</p>
<p><strong>Connection.</strong> TLS (default, port 6514) – encrypted, the server certificate is verified; if it was issued by an internal certificate authority or is self-signed, enter its certificate in the "Server CA certificate" field. TCP and UDP – unencrypted, for a closed network only; UDP also does not tell whether a message was received. Over TLS and TCP one message is sent per line (each ends with a line feed), over UDP one message per datagram.</p>
<p><strong>If the server is unreachable</strong>, entries are not lost: the system remembers the last entry sent and, when the server responds again, sends everything it missed (in parts, every minute). After 3 failed attempts in a row an alert appears and an email is sent to the administrators; until it is fixed, the daily "System alerts" email is a reminder. After sending is switched off or the address is changed, nothing more goes to the old server, and the new one only receives entries created after the change. The entry about switching on, switching off or changing the address (<code>settings.updated</code>) is itself sent: to the old server as the last message, to the new one as the first; this way the SIEM sees who switched sending off and when. If the old server is unreachable at that moment, this last message is not delivered. Over UDP undelivered messages are not noticed and not repeated.</p>
<p><strong>Message layout</strong> (JSON format; one line):</p>
<p><code>&lt;110&gt;1 2026-12-12T18:25:03.000Z ikss.example.com ikss - event.created - {"app":"ikss","version":"1.0.0","id":1234,"time":"2026-12-12T18:25:03Z","action":"event.created","user_id":7,"user":"Jane Doe &lt;jane@example.com&gt;","ip":"10.1.2.3","subject_type":"event","subject_id":55,"subject":"EV-12 Title","method":"POST","path":"/events","data":{…}}</code></p>
<table>
<thead><tr><th>Part</th><th>Meaning</th></tr></thead>
<tbody>
<tr><td><code>&lt;110&gt;</code></td><td>syslog priority: facility 13 (log audit), severity 6 (info). <code>&lt;108&gt;</code> – severity 4 (warning): failed sign-ins and re-authentications, failed backups, integrity changes found, rejected uploads, a failed update.</td></tr>
<tr><td>time</td><td>Time of the entry in UTC.</td></tr>
<tr><td>host, application</td><td>Host name of the system address and <code>ikss</code>.</td></tr>
<tr><td>action</td><td>Audit action code (syslog MSGID), the same as the <code>action</code> field.</td></tr>
<tr><td><code>id</code>, <code>time</code>, <code>action</code></td><td>Number of the entry in the audit log, time in UTC and the action code.</td></tr>
<tr><td><code>user_id</code>, <code>user</code>, <code>ip</code></td><td>Who performed the action ("Name &lt;email&gt;") and from which address; for actions of the system itself – <code>console</code> or empty.</td></tr>
<tr><td><code>subject_type</code>, <code>subject_id</code>, <code>subject</code></td><td>What the action was performed on: kind (<code>event</code>, <code>user</code>, <code>system</code>, <code>server</code>…), number and name.</td></tr>
<tr><td><code>method</code>, <code>path</code></td><td>Request method and path.</td></tr>
<tr><td><code>data</code></td><td>Additional data of the action (differs by action); passwords and codes are never included.</td></tr>
</tbody>
</table>
<p>In CEF format the same data is sent as: <code>CEF:0|CYBERS.LT|iKSS|version|action code|action name|severity|externalId=… rt=… suser=… suid=… src=… requestMethod=… request=… cs1Label=subject cs1=… cs2Label=subjectType cs2=… cn1Label=subjectId cn1=… cs3Label=data cs3=…</code> (severity 3 or 6).</p>
<p><strong>Action codes</strong> (the <code>action</code> field):
<code>login</code> – Signed in;   <code>login.failed</code> – Failed sign-in;   <code>login.totp_failed</code> – Wrong TOTP code;   <code>login.lockout</code> – Locked out after too many attempts;   <code>logout</code> – Signed out;   <code>session.ended</code> – Session ended;   <code>view</code> – View;   <code>user.created</code> – User created;   <code>user.updated</code> – User changed;   <code>user.admin_recovered</code> – Administrator access recovered from the server;   <code>password.changed</code> – Changed password;   <code>password.reset</code> – Temporary password created;   <code>password.emailed</code> – Temporary password sent by email;   <code>totp.enrolled</code> – TOTP set up;   <code>totp.reset</code> – TOTP setup removed;   <code>totp.recovery_regenerated</code> – New recovery codes created;   <code>reauth.failed</code> – Failed re-confirmation;   <code>settings.updated</code> – Settings changed;   <code>system.created</code> – System created;   <code>system.updated</code> – System changed;   <code>list.created</code> – List value added;   <code>list.updated</code> – List value changed;   <code>server.created</code> – Server created;   <code>server.updated</code> – Server changed;   <code>event.created</code> – Event registered;   <code>event.updated</code> – Event changed;   <code>event.closed</code> – Event closed;   <code>event.reopened</code> – Event reopened;   <code>event.assigned</code> – Event investigator changed;   <code>recurrence.created</code> – Event repetition started;   <code>recurrence.stopped</code> – Event repetition stopped;   <code>recurrence.assigned</code> – Recurring event investigator changed;   <code>action.added</code> – Action recorded;   <code>task.closed</code> – Task done;   <code>indicator.added</code> – Indicator added;   <code>indicator.removed</code> – Indicator removed;   <code>package.added</code> – Software package installed;   <code>package.updated</code> – Software package version changed;   <code>package.removed</code> – Software package removed;   <code>artifact.added</code> – Artifact uploaded;   <code>artifact.downloaded</code> – Artifact downloaded;   <code>artifact.download_failed</code> – Artifact download failed;   <code>artifact.checked</code> – Artifact integrity checked;   <code>artifact.removed</code> – Artifact marked as removed;   <code>nksc.reported</code> – NKSC report confirmed;   <code>nksc.requested</code> – Deadline of an NKSC-requested report recorded;   <code>profile.notifications</code> – Reminder copies setting changed;   <code>numbering.updated</code> – Numbering changed;   <code>mail.received</code> – Email received;   <code>mail.confirmed</code> – Unconfirmed event confirmed;   <code>mail.attached</code> – Email attached to an event;   <code>mail.rejected</code> – Unconfirmed event rejected;   <code>mail.restored</code> – Rejected unconfirmed event restored;   <code>mail.reporter_notified</code> – Reply about the registered event sent to the reporter;   <code>mail.skipped</code> – Email skipped;   <code>mail.tested</code> – Mailbox connection tested;   <code>mail.send_tested</code> – Test email sent;   <code>mail.notice_sent</code> – System email sent;   <code>mail.notice_failed</code> – System email could not be sent;   <code>export</code> – Export to a file;   <code>tls.uploaded</code> – HTTPS certificate uploaded;   <code>tls.rejected</code> – Uploaded HTTPS certificate rejected;   <code>backup.created</code> – Backup made;   <code>backup.failed</code> – Backup failed;   <code>backup.requested</code> – Backup requested;   <code>backup.downloaded</code> – Backup downloaded;   <code>backup.restored</code> – Restored from a backup;   <code>backup.s3_uploaded</code> – Backup sent to S3 storage;   <code>backup.s3_failed</code> – Sending the backup to S3 storage failed;   <code>backup.s3_fetched</code> – Backup downloaded from S3 storage;   <code>s3.created</code> – S3 server added;   <code>s3.updated</code> – S3 server details changed;   <code>s3.deleted</code> – S3 server removed;   <code>transfer.started</code> – Transfer between storages started;   <code>transfer.finished</code> – Transfer between storages finished;   <code>transfer.cancelled</code> – Transfer between storages stopped;   <code>transfer.delete_failed</code> – A file could not be removed from the old storage while moving;   <code>backup.s3_purged</code> – Backup duplicates deleted from an S3 server;   <code>integrity.downloaded</code> – Integrity check file downloaded;   <code>integrity.requested</code> – Integrity check requested;   <code>integrity.checked</code> – Integrity check done;   <code>siem.tested</code> – SIEM connection test;   <code>audit.pruned</code> – Expired audit log entries deleted;   <code>audit.compacted</code> – Audit log space freed;   <code>db.duplicates_merged</code> – Repeated records tidied during the update;   <code>update.requested</code> – New version uploaded for installation;   <code>update.rejected</code> – Uploaded release file refused;   <code>update.finished</code> – Update finished;   <code>system.wiped</code> – Everything erased (empty installation);   <code>wipe.failed</code> – Attempt to erase everything with a wrong key .</p>
<p><strong>Examples for SIEM systems.</strong> These are starting points – adapt them to the version of your system; they have not been tested with specific SIEM versions.</p>
<ul>
<li><strong>Elastic / OpenSearch (Logstash):</strong> <code> filter { grok { match =&gt; { "message" =&gt; "&lt;%{POSINT:pri}&gt;1 %{TIMESTAMP_ISO8601:ts} %{NOTSPACE:host} ikss - %{NOTSPACE:action} - %{GREEDYDATA:body}" } } json { source =&gt; "body" target =&gt; "ikss" } } </code></li>
<li><strong>Splunk</strong> (props.conf): <code> [ikss] SHOULD_LINEMERGE = false | TIME_PREFIX = ^&lt;\d+&gt;1\s | SEDCMD-ikss = s/^[^{]+// | KV_MODE = json </code> (each setting on its own line).</li>
<li><strong>Microsoft Sentinel</strong> (KQL): <code> Syslog | where ProcessName == "ikss" | extend d = parse_json(SyslogMessage) | project TimeGenerated, action = tostring(d.action), user = tostring(d.user), ip = tostring(d.ip), subject = tostring(d.subject) </code></li>
<li><strong>Wazuh</strong> (decoder): <code> &lt;decoder name="ikss"&gt;&lt;prematch&gt; ikss - \S+ - &lt;/prematch&gt;&lt;plugin_decoder offset="after_prematch"&gt;JSON_Decoder&lt;/plugin_decoder&gt;&lt;/decoder&gt; </code>; in rules use <code>&lt;decoded_as&gt;ikss&lt;/decoded_as&gt;</code> and the fields <code>action</code>, <code>user</code>, <code>ip</code>.</li>
<li><strong>QRadar, ArcSight:</strong> choose the CEF format – these systems understand it without an extra definition (QRadar – log source type "Universal CEF").</li>
</ul>

<h3>Artifacts and S3 storage</h3>
<p>The <strong>Artifacts</strong> section holds the size limit for one file and where new files go: the volume on this server or S3 storage (S3 servers are entered in the S3 storage section; the connection is checked when saving). When the storage is changed, the files already uploaded can be moved too – the transfer runs in the background and every file is verified.</p>
<p>Artifacts kept in S3 storage are not included in iKSS backups – their backups have to be taken care of in the S3 storage itself.</p>

<h3>Lists</h3>
<p>The Lists page holds the values chosen in forms. An existing value is changed with the <strong>Edit</strong> button in its row, then <strong>Save</strong> or <strong>Cancel</strong>. <strong>New value</strong> is a button below the table: a row appears with all the fields of that value. The same name in the list (also in other letter case) is an error. Values are not deleted: with "In use" unticked a value is no longer offered but stays where it has been entered; a renamed value changes everywhere. A value that has been changed after it was created has a <strong>history</strong> link – all its changes: who, when, what it was and what it became.</p>
<p>A value that is no longer in use is not offered in forms; if you type it into a form by hand with the same name, it becomes in use again.</p>
<p>Special lists: <strong>Event types</strong> – the marks "Requires taxonomy" and "Uses SSP" (locked once there are events of that type) and "Can repeat" (changeable at any time); the types "Saugumo įvykis, reikalaujantis tyrimo" and "Pasikartojantis įvykis" are built into the system and cannot be changed; <strong>Assignees</strong> – task deadlines in days; <strong>VLAN</strong> – number, subnet and gateway (in the server form a VLAN is only chosen from this list; a new one is created here); <strong>Domains</strong> – AD servers (one Master); <strong>Indicator fields</strong> – the field type; <strong>Architecture elements</strong> – the layer in the diagram from a fixed list (for a new element "By the name" can be chosen).</p>

<h3>Backups and restore</h3>
<p>A backup is made daily at the configured time or with the "Back up now" button. It contains the database, the artifacts on this server, the application key and the uploaded certificate; the whole backup is one encrypted file. You can keep a given number of the newest backups and send duplicates to S3 storage.</p>
<p>The backup is encrypted with the artifact master key, which is not included in the backup. Without it a backup cannot be restored – keep the key apart from the backups.</p>
<p>Restoring is done with one command on the server (described on the "Backups" page and in the <a href="installation.md">Installation and maintenance</a> chapter); it also works on an empty, freshly installed server. Before changing any data the command verifies the whole backup.</p>

<h3>Integrity check, certificate, update</h3>
<ul>
<li><strong>Integrity check</strong> – checks daily whether the program files are unchanged (a separate container without network access; the time or switching it off is in the "Schedule" card, by default 03:00). The "Check now" button shows progress (request, checking the files, result), and the page refreshes itself when it is done. For a more reliable check from another computer, a verifier can be downloaded (Windows, macOS, Linux). If mismatches are found and you did not cause them yourselves, act as in the case of a break-in.</li>
<li><strong>HTTPS certificate</strong> – a certificate and a key are uploaded; before they are enabled, it is checked whether they match each other and the name, and whether the chain is in order. It takes effect at once.</li>
<li><strong>Update</strong> – two files are uploaded (the release and the checksum with a signature). If the connection is lost, the upload continues from where it stopped. Updating is possible only after a clean integrity check; a backup is made before installing, and if the new version does not start, the previous one is restored.</li>
<li><strong>Erase everything</strong> (on the "Backups" page) – an empty installation remains: all data, the users (including the one erasing) and the audit log are deleted; backups only if a separate tick box is ticked. The master key is required; it cannot be undone. The first administrator is then created on the server with the command <code>ikss:admin</code>.</li>
</ul>

<h3>Audit log</h3>
<p>The Audit log holds sign-ins, failed attempts, changes to settings and users, exports, artifact downloads and other important actions, with the user, the IP address and the time. Entries cannot be changed or deleted one by one. The log is kept for a limited time: page views for up to 6 months, all other entries for up to 24 months (the periods can be shortened in the Audit log settings section); older entries are deleted once a day, and the clean-up itself is recorded in the log. The "Free up space" button there returns the space left after a clean-up to the disk. The log can be kept longer only outside the system – by sending it to a SIEM. It can be filtered by period, user and action, and searched by object, address or IP. Page views are shown only with "include page views" ticked.</p>

<h2 id="patarimai">Frequently asked questions</h2>

<h3>I cannot close an event or complete an investigation</h3>
<p>There are unfinished tasks – mark them as done. An incident may also be missing confirmed mandatory NKSC reports.</p>

<h3>I made a mistake in the action text</h3>
<p>Actions cannot be changed – this is a deliberate decision, so that the course can be trusted. Record a new action with the correction (you can use "Reply" on the wrong action).</p>

<h3>I cannot see the "Edit details" button</h3>
<p>Only the investigator of the event and the administrator can edit, and only while the event is open (an incident – while it is under investigation). A closed event has to be reopened first. An event from which an incident has been registered can be reopened only by the administrator.</p>

<h3>Saving showed a red table with two values</h3>
<p>Someone else changed the same field at the same time. Your changes are not saved yet: choose "Save mine" or "Keep theirs". For details see "When two people change the same record" in the "Events" chapter.</p>

<h3>An event has to be handed over to another investigator</h3>
<p>Ask the administrator – they will change the investigator via "Edit details".</p>

<h3>I have changed my phone</h3>
<p>"My account", card "Second factor (TOTP)" → <strong>Remove setup</strong>: enter your password and a code from the old app (or a recovery code), and after signing in again set up the new app. If you have neither the phone nor a recovery code – contact the administrator.</p>
