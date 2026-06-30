# Pak Scholars College — Website & Admin Panel

## What's in this download

- **`index.html`** — the entire website. One file, no installation, no
  build step. Double-click it to open it in any browser, or upload it to any
  web host / Firebase Hosting / GitHub Pages as-is.
- **Firebase-ready files** - the live deployment is already connected to Firebase Hosting, Authentication, and Firestore rules. The website still keeps a local browser backup for portability.
- **`README.md`** — this file.

## First time opening the Admin Panel

There is **no default username or password** anywhere in this file —
on purpose. The first time you (or anyone) opens the Admin Panel, you'll see
a **"Create Admin Account"** screen instead of a login form. Choose your own
username and password there. From that moment on, every visit asks for that
username and password to log in.

Your password is never stored as plain text — not in the file, not in your
browser, not anywhere. It's converted into a salted cryptographic hash
(PBKDF2-SHA256, 150,000 iterations) the moment you type it, and only that
hash is kept. Nobody looking at your browser's storage — including you — can
read the password back out.

A few other protections are built in:

- **5 wrong password attempts** triggers a 2-minute lockout.
- **15 minutes of inactivity** while logged into the admin panel logs you out
  automatically.
- Your login session is tied to your password's hash, so it can't be faked
  by simply flipping a switch in browser dev tools.

**Important honesty note:** this is a single HTML file with no server behind
it. That's what makes it so easy to host anywhere, but it also means
real security has a ceiling — anyone sufficiently technical who controls a
device could eventually still poke around in dev tools. What's built here is
the strongest practical protection *for a file like this*: no visible
password anywhere, salted+hashed storage, attempt limiting, and session
binding. The genuine, durable fix is the Firebase migration described in
`FIREBASE_MIGRATION.md` — that moves both your data and your login off the
visitor's browser entirely and onto a real backend.

## What the Admin Panel can do

Every section below is fully wired up — nothing is a placeholder or a "contact
the developer" alert anymore.

| Section | What you can do |
|---|---|
| **Dashboard** | Live counts of applications, courses, gallery photos, scholarships, messages. Export all admissions as CSV. |
| **Admissions** | Search/filter applications, accept/reject, message the applicant on WhatsApp, delete. |
| **Courses** | Add, edit, deactivate, or delete any course — name, category, duration, description, what students learn, career outcomes, icon, and card color. |
| **Gallery** | Upload real photos (any size or orientation — see below), edit captions/categories inline, delete. |
| **Leadership** | Add, edit, or remove leadership profiles — name, role, short bio, full welcome message, signature, and LinkedIn/ResearchGate/ORCID links, plus a profile photo. |
| **Events** | Add, edit, publish/unpublish, or delete news & event announcements. |
| **Scholarships** | Review applications, approve/reject, delete. |
| **Messages** | Read full contact-form submissions, mark read, reply on WhatsApp, delete. |
| **Settings** | College name, motto, phone, email, Facebook, address, timing, homepage statistics, admin username/password, and full data backup/restore. |

### Everything you edit shows up on the real site immediately

This was one of the main things fixed in this version: previously, admin
edits didn't connect to the public pages at all. Now, **all** content -
courses, leadership, gallery, events - is read live from the same database
the admin panel writes to. For example: add a 13th course in **Courses**,
and the homepage "Courses Offered" counter, the Courses page, and the FAQ
answer about how many courses are offered all become "13" automatically —
nothing needs to be edited in two places.

The same applies to **Settings**: change the phone number or address there,
and it updates in the footer, the Contact page, the About page, the
admission form header, and the floating WhatsApp button all at once.

### Smart gallery photos (no cropping, ever)

When a photo is uploaded — whether by you in the admin panel or hard-coded
as a default — the website measures its real width and height the moment it
loads, and shapes its display box to match that exact ratio. A tall portrait
photo gets a tall box; a wide landscape photo gets a wide box. Nothing is ever
stretched or cut off to force it into a fixed square or rectangle.

Categories that don't have a real photo yet show a clean, minimal "Photo
coming soon" card (a simple camera icon on a soft gradient) instead of a
giant emoji — and the moment you upload a real photo for that slot through
the Gallery panel, it replaces the placeholder everywhere on the site.

## About the photos already in the Gallery

Four of your real photos are already in the gallery as defaults: the Kabal
campus building, two photos from an exam day, and the "hands in a circle"
unity photo. I didn't add the six promotional/admission posters (the ones
with sale offers, batch numbers, and stock photography) to the gallery
itself, since those are time-limited marketing flyers rather than campus
photography — embedding "Offer valid till Monday 5:00 PM" permanently into a
photo gallery would look broken once that date passes. They're great as
WhatsApp/Facebook marketing material as-is. If you'd like, I'm happy to use
one or two of them elsewhere on the site (for example as event banners), or
you can upload them yourself directly through the Gallery panel — that part
of the admin panel is fully functional for any image you choose.

## Backing up your data

Under **Settings → Data & Backup**, you can export your entire database
(courses, gallery, admissions, everything) as a single JSON file at any
time, and restore from one later. This is good practice generally, and
also gives you a ready-made file if you ever want to bulk-import everything
into Firebase in one go.
