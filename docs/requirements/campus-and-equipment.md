# Campus availability and equipment requirements

## Locations in scope

VOIDer version 1 shows availability information for the playground, canteen,
medical center, library, COOP shop, study hall, and ESU room. Visitors can
view this information without logging in.

## Location status

Each location can have an official Busy, Moderate, or Not busy status. A
team-assigned admin or Admin can publish, replace, or clear it. An official
status stays active until replaced or cleared; it does not expire
automatically.

Show an active official status first, with "Verified by admin" and its
relative update time. Show volunteer reports separately below it. The badge
means an admin submitted the status; it does not mean it was independently
checked.

Approved volunteers can submit Busy, Moderate, or Not busy reports, even
while an official status is active. Each volunteer has one current vote per
location. A new submission replaces their earlier vote and refreshes its
server-recorded timestamp.

Only votes less than 30 minutes old count. At exactly 30 minutes, a vote
stops counting. Show the counts for all three choices, the recent-vote total,
and the relative time of the latest counted report. Do not turn the votes
into a single winning status.

If there is no official status, show the current volunteer poll without
"Verified by admin". If there is no official status and no recent votes,
show "Unknown — no recent volunteer reports". If an official status exists
but no recent votes count, keep the official status first and show
"No recent volunteer reports" below it. Clearing an official status reveals
the current poll.

Use server time to calculate vote age. The backend supplies consistent
status, timestamps, counts, and server time to both web and Android.
Refreshing a screen does not renew a vote or an official update.

## Equipment search

Visitors can search borrowable equipment and see its availability and
pickup location. For example, searching for "Arduino Uno" displays the
matching item's availability and where to collect it.

If nothing matches, show a clear message such as
"No equipment found for Arduino Uno." A missing listing must not be
presented as an unavailable item.

Team-assigned admins and Admins can manage equipment listings at every
location. Viewers and volunteers cannot edit them. Retail stock,
borrowing transactions, and reservations are outside version 1.

## Acceptance checks

### Successful search

- Given an Arduino Uno listing exists, when a visitor searches for
  "Arduino Uno", then its availability and pickup location are shown.
- A viewer or volunteer cannot edit the listing.

### Search with no match

- Given no listing matches a search, when a visitor searches, then a
  clear no-match message is shown.
- The result does not claim an unlisted item is unavailable.

### Check a location's status

- Given an official status exists, when a visitor opens the location,
  then the official value, "Verified by admin", and its update age appear
  first, with volunteer reports separately below.
- Given no official status exists but recent votes count, then all three
  vote counts, the total, and the latest counted report age appear without
  an admin-verified label.
- Given neither an official status nor recent votes exists, then
  "Unknown — no recent volunteer reports" appears.
- A vote exactly 30 minutes old does not contribute to the displayed
  counts or latest counted report time.
