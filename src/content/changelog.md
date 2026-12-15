<section id="release-6-1" class="changelog-release">

## Version 6.1

<p class="changelog-date">15 December 2026</p>

- Admins and editors can now use a shared **session messages thread** across the admin dashboard, editor dashboard, and contractor jobs list, replacing the previous separate session notes.
- Session tables now show a **latest message preview** with the sender, time, and message count button. Opening a thread displays messages in chronological order with sender names colour-coded by role, a reply box that expands as you type, and a clear notice that **clients cannot see replies**.
- Unread messages are now tracked **individually for each admin and editor** using yellow unread indicators and **New** badges. Messages are marked as read automatically when a thread is closed, and recipients can **mark incoming messages as unread** to follow up later.
- Existing booking notes now appear in each session's **message history** so past context stays in one place. **Client delivery notes remain separate**, and internal session messages are never shown to clients.

</section>

<section id="release-6-0" class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 6.0</span>
<span class="changelog-subtitle">Client Revisions</span>
</h2>

<p class="changelog-date">12 December 2026</p>

### Client revisions

- Deliverables emails now include a **private revision link** that opens a dedicated page where clients can check each edit's status, view their remaining revision rounds, open their Google Drive folder, and review past requests without logging in.
- Clients can now submit **timestamped revision requests** (including clip numbers for clip packs) within **two business days** of an edit being delivered. Rough Cut and Clip Volume Pack include one free revision round, while Complete Edit and Handcrafted Clips include two free rounds.
- Clients who have used their included rounds can now purchase **extra revision rounds** for **$50 AUD** each (up to five paid rounds per edit) directly on the revision page through an embedded Stripe checkout.
- Sessions now **complete and archive automatically** once all client revision windows close with no open requests. If a client submits a revision request on an archived session, it automatically returns to the active dashboard queue.

### Per-edit delivery and editor workflow

- Sessions with editing add-ons now track and deliver **each purchased edit individually**. Admins and editors can expand a session to track progress and send each video or clip pack on its own instead of sharing one status across the whole session.
- Editors now move each edit through **Not started, Downloading, Editing, Uploading, and Sent** using a five-segment progress bar with **Next**, **Undo**, and **Deliver** controls.
- Admins can now give individual editors **permission to send deliverables directly to clients** from the contractor menu. Approved editors can send initial deliveries and completed revisions straight to clients with optional notes, while other editors hand work off for **Admin review**.
- Editor and admin dashboards now show **client revision counts, round progress dots, and submitted revision requests** on each edit, along with an **Awaiting feedback** status while a client's revision window is open.
- Edit and revision deadlines now include a **due time** (5:00 pm Sydney time for initial edits and 11:59 pm Sydney time two business days later for revisions). Dashboards show deadlines in the viewer's local time zone with the Sydney time in a tooltip, and assignment emails include the Sydney due time.

### Admin and editor dashboards

- Both the admin and editor dashboards now include an interactive **Handbook** button that opens short reference guides with mock previews covering inbox archiving, search prefixes, edit workflows, Google Drive folders, and revisions.
- The **Google Drive folders window** on both dashboards now shows **Raw Media, `_Assets`, and Deliverables** side by side in a three-card grid in workflow order, replacing the previous nested list.
- The **Service column** on the admin dashboard now shows the studio setup as plain short text beside neutral add-on pills, making it easier to spot sessions without add-ons.
- Sessions without editing add-ons now show **Uploading** as the middle deliverable status on the admin dashboard instead of an editing status.
- The **contractor list** on the admin dashboard now loads in pages as admins scroll and filters cleanly between active and retired editors.
- Session tables on both dashboards now **update automatically as booking times pass**, so deliverable controls appear without refreshing the page.

</section>

<section id="release-5-7" class="changelog-release">

## Version 5.7

<p class="changelog-date">5–27 November 2026</p>

### Bookings

- Clients can now enter **longer full names and company names** that include numbers and punctuation, such as ampersands, slashes, and apostrophes, when booking a session or package.
- The booking summary now shows **quantities before every item name**, such as "1 x Rough Cut" and "2 x Handcrafted Clips", matching the format used for session hours.

### Admin and editor dashboards

- Past sessions without an assigned editor now show a red **Unassigned** badge on the admin dashboard, making them distinct from assigned jobs that are **Not Started**.
- Notes on the admin dashboard now **expand by default** with **Show less** and **Show more** controls, and editors can open **full admin notes** or edit their own notes in a wider scrollable window with line breaks preserved.

</section>

<section id="release-5-6" class="changelog-release">

## Version 5.6

<p class="changelog-date">27 October 2026</p>

### Bookings

- Clients and admins can now combine **Rough Cut, Complete Edit, Clip Volume Pack, and Handcrafted Clips** in one session, each with its own quantity. Clip Volume Pack still requires Rough Cut or Complete Edit.

### Editing and delivery

- Admins can now choose **Mark as sent** to finish editing or **Keep editing another part** to send the current deliverables and start another round for the same session.
- Choosing **Keep editing another part** resets the assignment to **Not started** and sends the editor a new assignment email. Admins can change the new due date, which defaults to six days from reassignment in Sydney time.
- Admins can now set **custom due dates** when assigning editors. The dates appear in the editor dashboard, admin job list, and assignment emails.
- The editor dashboard and admin job list now hide **overdue labels** while an assignment is in **Review**.

</section>

<section class="changelog-release">

## Version 5.5

<p class="changelog-date">12 October 2026</p>

### Emails

- Hosts can now open a session's **Google Drive deliverables folder** from the review email when a folder link is available.

### Admin dashboard

- Booking rows now show a **price breakdown** with checkout payments, manually recorded balances, and invoice amounts.
- Admins can now copy **Stripe payment and invoice IDs** from the **price breakdown**.
- Older bookings without a recorded payment amount now show an **estimate based on current rates**, marked as unverified. This also applies to bookings already linked to Stripe.
- The contractor list now shows each editor's **active job count**. Admins can open the count to see the clients, services, delivery deadlines, and notes for those jobs.

</section>

<section class="changelog-release">

## Version 5.4

<p class="changelog-date">25 September – 1 October 2026</p>

### Admin dashboard

- Admins can now **tap dashboard hints on mobile** to read extra details, instead of needing to hover over them.
- Admins can now switch between **client, editor, and admin notes** in the session list.

### Editor dashboard

- The editor dashboard now shows the **due date** for each assigned edit.
- Editors can now change a session's **deliverable status** directly from its status badge.
- Editors can now open a session's **Google Drive folder** only after starting the job.

### Emails

- Hosts now receive an email when an editor marks deliverables as **ready for review**.

</section>

<section class="changelog-release">

## Version 5.3

<p class="changelog-date">24–30 September 2026</p>

- Admins can now browse sessions and packages in separate **Inbox and All lists**.
- Completed or expired sessions and packages now move to the **archive automatically**.
- Admins can now **search bookings** by name, email, phone number, or receipt number.

</section>

<section class="changelog-release">

## Version 5.2

<p class="changelog-date">14–20 September 2026</p>

### Website

- The home page now has a **Setups section** where visitors can browse the studio's recording spaces.

### Package bookings

- Clients can now schedule package sessions in a **dedicated scheduling window**.
- Clients can now choose **Music Setup** when scheduling a package session.

### Admin dashboard

- Session and package lists now **load more bookings** as admins scroll down.

</section>

<section class="changelog-release">

## Version 5.1

<p class="changelog-date">16–18 September 2026</p>

- Admins can now **resend payment receipts** from the dashboard.
- Admins can now **download payment receipts as PDF files** from the dashboard.
- Admins can now send **one-off invoices** from the dashboard.
- Admins can now bill clients online for **adjustments to their package balance**.

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 5.0</span>
<span class="changelog-subtitle">Upfront Stripe Payments</span>
</h2>

<p class="changelog-date">12–19 September 2026</p>

- Clients must now **pay through Stripe** when booking a single session.
- Clients must now **pay through Stripe** when purchasing a package.
- Clients now receive an **email receipt** after a successful payment.

</section>

<section class="changelog-release">

## Version 4.3

<p class="changelog-date">2–7 September 2026</p>

### Booking form

- Clients can now select the **Complete Edit** add-on and set its quantity on the booking form.
- Clients can now select the **Handcrafted Clips** add-on and set its quantity on the booking form.
- The booking form now accepts a **wider range of email addresses**.

### Session files

- Clients can now open **shared asset and deliverables folders** through links, even if they do not use a Google account.

### Admin dashboard

- Admins can now hide sensitive information on screen using **privacy mode**.
- Admins can now **register themselves as editors** so they can be assigned to sessions.

</section>

<section class="changelog-release">

## Version 4.2

<p class="changelog-date">2–9 September 2026</p>

- Single-session bookings now get **shared Google Drive folders** for client files and finished deliverables automatically.
- Admins can now **retry folder setup** from the dashboard if it fails.
- Clients now receive an **email requesting their files** only when their booking includes editing add-ons.

</section>

<section class="changelog-release">

## Version 4.1

<p class="changelog-date">31 July – 11 August 2026</p>

### Booking form

- Clients can now choose **Music Setup** as their **recording space** on the booking form.
- The booking form now shows **preview images** of **Music Setup**.
- The date picker now shows which **times are already booked**.
- The date picker now greys out **days with no available times**.
- Clients must now select **Essential Edit** when booking the **Clips Package**.

### Emails

- **Rescheduling emails** to hosts now use different subject lines and messages from new booking emails.

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 4.0</span>
<span class="changelog-subtitle">Editor workspace</span>
</h2>

<p class="changelog-date">6–11 August 2026</p>

### Editor dashboard

- Editors can now sign in to a dashboard that lists their **assigned sessions**.
- Editors can now update the **status of a session's deliverables** from their dashboard.
- Editors can now leave **session notes** and **submit their work for review**.

### Admin dashboard

- Admins can now **assign editors to sessions** from the Editors tab.
- Admins can now set **due dates** for assigned edits.
- Admins can now view each editor's **history of completed edits**.

</section>

<section class="changelog-release">

## Version 3.2

<p class="changelog-date">10–16 June 2026</p>

### Booking emails

- Clients can now reschedule their sessions using a **link in their invoice emails**.
- Clients can now reschedule their sessions using a **link in their reminder emails**.
- Clients can now use **rescheduling links** even after a failed payment attempt.

### Admin dashboard

- Changes admins make to bookings now **update the studio calendar**.
- Admins can now **remove a booking's calendar event** when cancelling the booking.

</section>

<section class="changelog-release">

## Version 3.1

<p class="changelog-date">3–4 June 2026</p>

### Booking form

- Clients can now set a **separate quantity** for each editing add-on on the booking form.

### Admin dashboard

- Booking tables now show the **quantity of each editing add-on**.
- Session dates now show **how far away** they are, such as "in 3 days".

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 3.0</span>
<span class="changelog-subtitle">Package bookings</span>
</h2>

<p class="changelog-date">16 July 2026</p>

### Package bookings

- Clients can now purchase **packages containing multiple sessions**.
- Clients can now schedule each session in a package for a **separate date**.
- Clients can now choose a **recording space** for each package session.
- Clients can now choose the **Remote podcast** option for individual package sessions where it is offered.

### Payments and emails

- Admins can now issue **package invoices** and apply optional **package discounts**.
- Clients now receive **email reminders about package payments**.
- Clients now receive email reminders before their **package offer expires**.

### Admin dashboard

- Admins can now manage package bookings in a **Packages section** alongside their single-session bookings.

</section>

<section class="changelog-release">

## Version 2.3

<p class="changelog-date">29 May – 4 June 2026</p>

### Website

- The home page now opens with a **background video**.
- Visitors can now read **client testimonials** on the home page.
- The home page FAQ links visitors to the contact page for **more help**.
- Visitors can now read the studio's **privacy policy** on a dedicated page.
- Visitors can now read the studio's **terms** on a dedicated page.

### Bookings

- Clients can now add the **Remote podcast option** to a booking.
- The booking form now explains **how many people each recording space can accommodate**.
- The booking form now warns clients when their selected add-ons **cannot be combined**.

### Admin dashboard

- Admins can now create **custom invoices** from the dashboard.
- Admins can now track the **remaining balance** owed for each booking.
- Admins can now mark client deliverables as **sent or not sent**.
- Staff must now **sign in** to view admin pages.

### Emails

- Clients now receive emails with their **session deliverables**.

</section>

<section class="changelog-release">

## Version 2.2

<p class="changelog-date">1–10 May 2026</p>

### Website

- Error pages now show an **animated yellow VV Studios logo**.
- Marketing pages now **scroll smoothly**.
- Marketing pages now include **subtle animations**.

### Bookings and emails

- Clients can now choose to **save their details** in the booking form for their next visit.
- Invoice emails now make the **session date, time, and amount paid** easier to find.
- Reminder emails now make the **session date, time, and amount paid** easier to find.

</section>

<section class="changelog-release">

## Version 2.1

<p class="changelog-date">30 April – 1 May 2026</p>

### Admin dashboard

- Admins can now view their sessions in a **dashboard**.
- Admins can now **sort and filter** the session list.
- Admins can now **cancel bookings** from the dashboard.
- Admins can now **resend invoice emails** from the dashboard.
- Admins can now **download invoices as PDF files** from the dashboard.
- Admins can now set the **studio opening hours** in dashboard settings.
- Admins can now set **how many days in advance clients can book**.
- Admins can now set a **buffer between consecutive sessions** in dashboard settings.

### Booking confirmation

- Clients can now **download their invoice as a PDF file** from the booking confirmation page.

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 2.0</span>
<span class="changelog-subtitle">Full site relaunch</span>
</h2>

<p class="changelog-date">17 April – 1 May 2026</p>

### Bookings and payments

- Clients now book through the **on-site form**, which replaces TidyCal scheduling.
- Clients can now **request a call** through the booking form.
- The booking form now shows **available times** from the studio calendar.
- Confirmed bookings now appear on the **studio calendar**.
- Clients can now **pay a deposit online** at checkout.
- Clients now receive their invoice as a **PDF file by email** after booking.

### Studio notifications

- Hosts now receive an email when a client **confirms a booking**.

</section>

<section class="changelog-release">

## Version 1.3

<p class="changelog-date">11–16 April 2026</p>

### Website

- Visitors can now view **studio pricing** on a dedicated page.
- The home page now includes a section showing **studio pricing**.

### Bookings

- Clients must now **accept the terms and conditions** using a checkbox on the booking form.
- The booking summary now shows the **amount due** before clients submit the form.

</section>

<section class="changelog-release">

## Version 1.2

<p class="changelog-date">1–9 April 2026</p>

### Website

- Visitors can now find **answers to common questions** on the home page.
- The contact page now includes **answers to common questions**.

### Bookings

- The booking form now shows **package discounts** alongside the pricing.
- Packages now have **pricing badges** on the booking form.
- Clients now choose their session time through **TidyCal instead of Google Calendar**, with scheduling opening in a new browser tab.
- Clients now choose a session time in the **first step** of the booking form and enter session details in the second step.
- The booking form now shows **studio policies and session expectations** before clients submit their booking.

</section>

<section class="changelog-release">

## Version 1.1

<p class="changelog-date">30 March – 2 April 2026</p>

- Browser tabs now display the **VV Studios icon**.
- Visitors who add the site to their phone home screen now see a **VV Studios app icon**.
- The navigation bar now displays the **VV Studios logo**.
- Visitors can now browse a **grid of studio photos** on a dedicated gallery page.
- The contact page now displays the studio's **contact details** over a microphone photo.
- Visitors can now **book a studio tour** from the contact page.
- The home page now **scrolls smoothly**.
- The home page and navigation now **animate as they load**.

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 1.0</span>
<span class="changelog-subtitle">Live on Vercel</span>
</h2>

<p class="changelog-date">31 March 2026</p>

- The website is now **publicly available on its own domain**.

</section>

<section class="changelog-release">

## Version 0.2

<p class="changelog-date">14 March 2026</p>

- Clients can now choose a **recording format and add-ons**, and enter special requests in an on-site booking form.
- Clients now choose their session time through an **embedded Google Calendar appointment scheduler**, which replaces SimplyBook.
- The booking form now shows **error messages** beside fields that need attention.
- Clients can now **save their name and contact details** in their browser for their next visit.
- The booking form now has **clearer labels and a field order** that is easier to follow with a keyboard.
- Screen readers can now **identify the fields** on the booking form.

</section>

<section class="changelog-release">

## Version 0.1

<p class="changelog-date">21–22 February 2026</p>

- The home page now uses a **dark theme and updated typography**.
- Visitors can now find ways to reach the studio on a dedicated **contact page**.
- Desktop navigation now includes a **dropdown menu**.
- The footer now shows the studio's **street address**.

</section>

<section class="changelog-release changelog-release--major">

<h2>
<span class="changelog-version">Version 0.0</span>
<span class="changelog-subtitle">First draft</span>
</h2>

<p class="changelog-date">20 February 2026</p>

- Visitors can now browse the **first studio pages** using the site navigation.
- Visitors can now choose a session time through the **embedded SimplyBook scheduler** by selecting Book.

</section>

<div class="changelog-mark" aria-hidden="true">
<img src="/assets/logo-animated-yellow.svg" alt="" width="128" height="128" loading="lazy" decoding="async" />
</div>
