# Changelog

## 0.3.7

- New phase "paused" (raw 0x6x, seen as 0x64 in a real wash). Before, the
  phase was "unknown". The card shows "Paused" and the time left.
- A phone message when the wash is paused for 5 minutes. It goes to the
  same `notify_targets`.

## 0.3.6

- Fix: after a Home Assistant restart, the phone message for a finished
  wash could stop for good. The notifier waited without a time limit for a
  Core that did not answer. Now every wait has a limit: 30 s for the login
  and 60 s for a quiet connection, then a ping. With no answer, the
  notifier stops and the app starts it again after 15 s.
- A closed connection now logs "Home Assistant closed the connection",
  not a JSON error.

## 0.3.5

- Clearer description of the option "Cloud IP address".

## 0.3.4

- Fix: the option names and descriptions of 0.3.3 did not reach Home
  Assistant. The release now includes them.

## 0.3.3

- The Configuration panel shows a name and a description for each option.
- The options `mqtt` and `notify` are gone. MQTT is always on, and an
  empty `notify_targets` list sends no messages. The Supervisor ignores
  the old values.
- `cloud_resolver` is optional and hidden in the panel. Empty means
  1.1.1.1.

## 0.3.2

- The card shows the wash stages as a progress line, not as a row of
  buttons. A pre-wash stage shows when Pre-wash is on.
- New phase "prewashing" (raw 0x43). It is inferred from the ready
  state 0x23 and is not yet seen in a real wash.
- The docs show a 14-day history with mini-graph-card.

## 0.3.1

- The option chips on the card show an icon next to the name. The icons
  are the nearest Material Design icons to the symbols on the washer
  panel.

## 0.3.0

New fields, decoded from a second session at the washer.

- New entities: Pre-wash (Steam held 3 s), Anti crease and Cold wash (both
  set with the Option button).
- The card shows them as chips when they are on.
- Known but not shown: the sound is off when bit 0x04 of byte 24 is set.
  The child lock and the door (open or closed) are not in the status.

## 0.2.2

- Raw status bytes: the page keeps the last 200 statuses (before: 40),
  shows the newest at the top, and has a Pause link for screenshots.

## 0.2.1

- A tap on the card's icon or name opens the washer: the device page for
  an admin, the more-info dialog for other users.
- The docs show a 14-day history of energy and water.

## 0.2.0

New fields, decoded from a session at the washer (Hisense 5S series).

- New entities: Program, Temperature, Steam, Extra rinse, Quicker (off, 1,
  2) and Rinses. "Door locked" is now on by default.
- The card shows the program, temperature and spin speed, the options that
  are on, a lock icon while the door is locked, and the connection.
- Delay start: the card shows when the wash ends and the time left.
- Fix: the time left is a 16-bit value. Before, a delay start of more than
  about 4 hours showed a wrong time.
- Fix: a ready washer with a program that starts with pre-wash or spin
  showed the phase "unknown". It now shows "idle".

## 0.1.2

- The admin page has a new page, "Raw status bytes". It shows the last
  40 different statuses and marks the bytes that changed. Use it to find
  the program, the door and the temperature in the status. The page
  reloads every 3 seconds.

## 0.1.1

Fixes from a code review, and hardening.

- The washer port accepts only the washer: a connection counts after a
  valid login with the washer id recorded at the cloud login. The new
  option `washer_ip` also refuses every other address.
- The admin page accepts requests only through Home Assistant (ingress).
- The cloud time limit keeps working when a drop of the washer fails.
- Cloud on, but the cloud is unreachable: the app answers the washer
  itself, and the admin page shows the error.
- A refused cloud login no longer overwrites the recorded login.
- "Cloud on" refuses 0, negative and invalid hours.
- A crash while a wash ends no longer counts the wash twice.
- The `device_port` option is gone. Change the host port in the Network
  panel.

## 0.1.0

First version.

- The washer logs in to this app. The ConnectLife cloud is off by default.
- An admin can turn the cloud on for a limited time on the admin page.
- Home Assistant entities: phase, minutes left, end time, spin speed,
  energy and water of the wash, totals for the Energy dashboard, and a
  "done" event.
- A dashboard card shows when the wash ends.
- A phone notification when the wash is done, to the phones you choose.
