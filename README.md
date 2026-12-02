# Refresh: a modern, Freshdesk-style interface for FreeScout

**A new, Freshdesk-inspired interface for [FreeScout](https://freescout.net).** Refresh reworks the whole agent interface
of FreeScout: a left navigation bar, ticket views with SLA badges, a dashboard, a properties panel next to each ticket,
a Freshdesk-style reply editor, ajax actions everywhere and a phone version.
It borrows Freshdesk's ergonomics, with a look of its own (slate and indigo, light borders, small radii), also applied
to FreeScout's own pages: settings, profiles, customers, users, mailboxes and modules.

It is a single module: no core file is modified, nothing depends on the Customization module, and switching it off
brings the stock FreeScout interface back.

![Ticket list](screenshots/list.png)

## Companion modules

- **Installable app and push notifications on phones**: [Web Push](https://github.com/altmenorg/freescout-webpush).
- **Helping customers on screen** (co-browsing from the ticket): [Cobrowse](https://github.com/altmenorg/freescout-cobrowse).
- **Moving from Freshdesk** with your whole history: [Freshdesk Import](https://github.com/altmenorg/freescout-freshdesk-import).
- **AI-drafted replies** in the editor: [Claude Assistant](https://github.com/altmenorg/freescout-claude-assistant).

## Features

### Navigation
- **Left bar** with icons: Dashboard, Tickets, Contacts, Saved replies, Tags (when the Tags module is active), plus the
  entries of other modules (see [For module developers](#for-module-developers)). Your logo on top.
- **Views panel**: switching views, filters, sorting and pages happens in place (ajax), with browser history support.
- **Search** in the top bar with instant suggestions; Enter searches all tickets.

### Ticket list
- **Views**, in the same order as Freshdesk: tickets I created, my new and open tickets, tickets I'm watching,
  undelivered messages, all tickets, all unresolved tickets; then unassigned, new, waiting on us (the customer wrote
  last), overdue, due today, open, pending, starred; trash and spam. Live counters.
- **Saved views**: save the current filters as a shared view.
- **Filters panel**: agents, statuses, priorities, types, tags, customer, created / closed period, resolution and first
  response due dates. **Sort** by date created, last modified, last customer response, due date, priority or status.
- **Card layout** with SLA badges (*New*, *First response overdue*, *Overdue*, *Customer responded*, *Pending*),
  a status line ("Customer responded 2 hours ago • Resolution due in 5 hours"), and priority / agent / status
  drop-downs you can change right from the list.
- **Bulk actions** bar (assign, status, tags, merge, delete) and **CSV export** of the current view.
- FreeScout's own folder pages (Unassigned, Mine, Starred…) open your last view. After closing a ticket, the next one
  is the one that followed in your view, with its filters and sort.

![Filters panel](screenshots/filters.png)

### Ticket
- Freshdesk-like **conversation**: "Name replied • 3 days ago (Mon 21 Sep 2026 13:43)", round avatars, notes in yellow,
  quoted history folded behind a "•••" button.
- **Properties panel** on the right: type, status, priority, agent, tags, resolution due date (editable), SLA summary,
  customer details and the customer's recent tickets. **Update** saves in place; closing a ticket takes you to the
  next one.
- **Priority** is FreeScout's own on FreeScout 1.8.252 and later (levels from `APP_PRIORITIES`), so Refresh, FreeScout's
  interface, Workflows and the API always agree. Priorities set in Refresh before (or by the Freshdesk import) are
  copied into it automatically. On older FreeScout versions Refresh keeps its own (Low, Medium, High, Urgent).
- **Reply editor** restyled after Freshdesk: tabs Reply / Note / Forward, recipients as chips, formatting toolbar,
  canned responses, attachments, drafts with edit / discard icons, and a send button with "Send and set as Pending /
  Closed / Open".
- **Toolbar**: reply, note, forward, close / reopen (ajax), star, merge, print, delete.
- **Split ticket**: move a message to a new ticket, with a note left in the original one.
- **Inline tags** field with suggestions and "Create …" (Tags module).
- **Toasts** instead of the green banners, with close button, "View" and "Undo".
- **Collision detection**, like Freshdesk: a bar shows who else has the ticket open ("Marie is viewing this ticket",
  "Marie is replying"). When someone adds a message or a note while you are on the ticket, an alert tells you, and
  **Update ticket** brings it in without reloading the page or closing your reply. Sending a reply while a newer
  message is not shown yet asks first: *Show the new messages* or *Send anyway*. Uses FreeScout's own realtime
  viewers and permissions; notes are never held.
- **Forward within the ticket** (setting, off by default), like Freshdesk: the forward stays in the ticket as a private
  note instead of creating a new "Fwd:" ticket; the recipient's reply comes back into the same ticket as a private note
  ("X replied to the forward"), without becoming the ticket's contact, and **Reply** on that note answers them. The
  contact never sees either.

![Ticket](screenshots/ticket.png)

### New ticket and new e-mail
The **New** menu of the top bar offers the two Freshdesk pages, with the contact panel on the right:
- **Ticket**: create a ticket on behalf of a contact (a call, a chat…). The description is the contact's message and
  nothing is sent to them. Contact search or a new contact, Cc, type, status, priority, agent, tags; "Create and set
  as closed" and "Create another".
- **E-mail**: write to a contact; they get the e-mail and a ticket comes with it. To, Cc, Bcc, priority, status, type,
  tags; "Send another".
No empty draft is saved when these pages open.

### Dashboard and contacts
- **Dashboard**: tiles (unresolved, overdue, due today, open, pending, unassigned), today's figures compared with
  yesterday (received, resolved, average first response time, resolved within SLA), unresolved tickets per agent,
  undelivered e-mails, tickets created per hour of the day.
- **Contacts** page: searchable list of customers with their phones, links to their tickets, CSV export.

![Dashboard](screenshots/dashboard.png)

### Phone version
- **Phone version** (under 768 px), modelled on the Freshdesk Android app: title bar, views drawer, sort and filter
  sheets, ticket cards, infinite scroll, long press to select, bottom tab bar, full-screen editor and properties.
- **Installable app and push notifications**: they moved to a separate module,
  [Web Push](https://github.com/altmenorg/freescout-webpush), which also works without Refresh. With both modules, the
  installed app opens on the phone version and the notifications prompt sits above its tab bar.

<p>
  <img src="screenshots/mobile-list.png" alt="Phone version: ticket list" width="300">
  &nbsp;
  <img src="screenshots/mobile-ticket.png" alt="Phone version: ticket" width="300">
</p>

### Languages
English, French and German (German by [@szucher](https://github.com/szucher)). Other languages can be added with a `Resources/lang/<locale>.json` file (English key =>
translation), plus `Resources/lang/<locale>/labels.php` for the few words FreeScout translates with another meaning,
and optionally `Resources/lang/overrides/<locale>.php` to reword FreeScout's own strings (the French file turns
"conversation" into "ticket", like Freshdesk).

## Requirements

- FreeScout 1.8 or newer.
- Tested with the Tags module; the Freshdesk-style *Type* and *Priority* fields are stored in the conversation data and
  filled by the [Freshdesk Import](https://github.com/altmenorg/freescout-freshdesk-import) module.

## Installation

1. Download [`Refresh.zip`](https://github.com/altmenorg/freescout-refresh/releases/latest/download/Refresh.zip) from the latest release and unzip it into the `Modules` folder of FreeScout: you get `Modules/Refresh`
   (the folder **must** have this name).
2. In FreeScout, **Manage › Modules**: activate **Refresh**.
3. Optional: **Manage › Settings › Refresh** to set your SLA and logo.
4. Optional: install [Web Push](https://github.com/altmenorg/freescout-webpush) for the installable app and push
   notifications.

To go back to the stock interface, deactivate the module. Its settings are kept.

**Upgrading from Modern UI 1.x** (this module's former name): deactivate Modern UI, delete `Modules/ModernUi`, install
Refresh as above. Its settings and shared views are taken over automatically.

**Upgrading from Refresh 1.2 or older with push notifications in use:** install
[Web Push](https://github.com/altmenorg/freescout-webpush) along with Refresh 1.3. It takes over the app settings, the
server keys and the subscribed devices: nobody has to subscribe again.

**Updates:** from version 1.3.8, FreeScout tells you in **Manage › Modules** when a new version is out, and the **Update** button installs it in one click. From an older version, update once by hand as above.

## Settings

**Manage › Settings › Refresh**

| Setting | |
|---|---|
| **First response** | Hours to the first agent reply (default 24). Used by badges, views and the dashboard. Calendar hours, paused while a ticket is *Pending*. |
| **Resolution** | Hours to resolve a ticket (default 72). The due date of a ticket can also be changed by hand. |
| **Ticket types** | The choices of the *Type* field (ticket properties, new ticket, filters), one per line, in the order of the menus. Types already set on tickets (for instance by the Freshdesk import) stay available after these. |
| **Forward within the ticket** | Off (default): FreeScout's own forward, which creates a new "Fwd:" ticket per recipient. On: the forward and the recipient's replies stay in the ticket as private notes, like Freshdesk. Replies to forwards already sent keep landing in their ticket if it is turned off again. |
| **Logo** | Image shown at the top of the left bar. Empty: the header logo (Customization module or FreeScout's own). |

![Settings](screenshots/settings.png)

## Reporting a bug

Open an [issue](https://github.com/altmenorg/freescout-refresh/issues/new/choose) and attach a **diagnostics file**: as an
admin, **Manage › Settings › Refresh › Diagnostics › Create the diagnostics file**, then **Download**. Do it from the
browser where the bug shows up, ideally right after it: the file includes the last JavaScript errors and failed requests
that browser recorded.

The file holds versions (FreeScout, PHP, database, modules), Refresh's settings, the routes it depends on, read-only
tests (tag search, from the server and from the browser) and the last errors of FreeScout's log. It holds no ticket,
customer, e-mail address, domain name or tag name, and the log lines are redacted. It is shown before you download it:
check it, issues are public.

## For module developers

Other modules can add an entry with their own icon to the left bar:

```php
\Eventy::addFilter('refresh.rail_items', function ($items) {
    $items[] = [
        'url'    => route('mymodule.page'),
        'label'  => __('My module'),
        'icon'   => asset(\Module::getPublicPath('mymodule').'/icons/mymodule.svg'), // SVG, drawn in the bar's color
        'active' => \Route::is('mymodule.*'),
        'order'  => 500, // optional, default 100
    ];
    return $items;
});
```

Links a module adds to FreeScout's top menu also appear in the bar, with a generic icon, when they are not declared
this way. The [Cobrowse module](https://github.com/altmenorg/freescout-cobrowse) is an example.

Modules can also cooperate with Refresh in the browser through **FreeScout Interop**, a small versioned contract
shared with other modules ([altmenorg/fs-interop](https://github.com/altmenorg/fs-interop)): navigation entries in the
left bar and the phone tab bar, actions in the ticket toolbar and the phone "Ticket actions" sheet, swipe actions on the
phone ticket list, the list a ticket was opened from, and server hooks for SLA targets and the dashboard. See
[docs/EXTENDING.md](docs/EXTENDING.md) and `interop.json`.

### For updaters

- **Checksums**: from 1.4.8, each release has a `SHA256SUMS` asset with the SHA-256 of `Refresh.zip` and `module.json`
  (`https://github.com/altmenorg/freescout-refresh/releases/latest/download/SHA256SUMS`).
- **Health check**, to run after replacing the module (and roll back if it fails). Read-only, no network:
  - `php artisan refresh:health` (add `--json` for the report): exit code `0` when healthy, `1` otherwise;
  - `GET /refresh/health` (admins only): the same report in JSON, HTTP `200` or `503`.

  It checks that the module's files, classes, views and routes are there, that FreeScout serves its CSS and JavaScript
  (`public/modules/refresh`), that the FreeScout routes it needs exist and that its database queries run.

## Other modules from the Refresh project

Modules built alongside Refresh. Each one also works with FreeScout's stock interface.

- **[Web Push](https://github.com/altmenorg/freescout-webpush)**: install FreeScout as an app on phones and desktops, with end-to-end encrypted Web Push notifications.
- **[Cobrowse](https://github.com/altmenorg/freescout-cobrowse)**: co-browse with your customers (Cobrowse.io) from the ticket sidebar, to guide them on your website or app.
- **[Freshdesk Import](https://github.com/altmenorg/freescout-freshdesk-import)**: import your Freshdesk tickets into FreeScout and keep them in sync until you switch over.
- **[Claude Assistant](https://github.com/altmenorg/freescout-claude-assistant)**: draft and improve replies with Claude, from the reply editor.

## Credits

Icons: [Crayons](https://github.com/freshworks/crayons) (MIT), [Tabler Icons](https://tabler.io/icons) (MIT) and
[Lucide](https://lucide.dev) (ISC, partly derived from Feather, MIT). Full notices in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). No fonts are bundled.

Refresh is not affiliated with or endorsed by Freshworks. "Freshdesk" is a trademark of Freshworks Inc., used here
only to describe the look the interface is inspired by.

## License

[GNU AGPL v3](LICENSE), like FreeScout.
