# Changelog

## 0.5.7 · 2026-12-06

### Added
- **Finalize from the attendance screen.** On the AV computer a Finalize button sits at the bottom of the attendance screen; it opens the AV desk and finalizes there. Once finalized it reads Go to AV desk. Phones don't see it.

### Changed
- **Bigger labels on the video, for a 65-inch TV.** Every label (KINGDOM HALL, ZOOM, TOTAL ATTENDANCE, VISITORS, CLEANERS), the lines under the numbers, the chips on the total slide, the intro's congregation and date, and the footer are 30% larger. The design and the numbers are unchanged.

## 0.5.6 · 2026-11-08

### Added
- **Kingdom Hall visitors in the count.** When counting by section or overall, a Kingdom Hall visitors box sits under the hall count. The first time it goes above zero the app asks whether the visitors are already in the Kingdom Hall count. If yes, they are only noted; if no, they are added. The answer can be changed on the same card. The Google sheet shows them on the KINGDOM HALL VISITORS row.
- **A Visitors slide in the video.** When there are Kingdom Hall visitors, a slide with their number comes after Zoom. It is separate from the total slide, which looks the same as before, and the video stays 20 seconds. With no visitors the video is unchanged.

## 0.5.5 · 2026-11-08

### Changed
- **One way of counting at a time.** Settings → Counting now has **By list**, **By section** and **Overall**, and only one can be used. Until one is chosen, a computer with a publisher list counts by list and one without counts by section, as before.
- **No "add your publisher list" reminder unless you count by list.** With By section or Overall the banner, the sidebar button and the Home prompt are gone; the list stays available in Settings → Counting and the Publisher list screen.

## 0.5.4 · 2026-11-08

### Fixed
- **Phones connecting.** The phone link and QR code no longer pick a virtual adapter (VirtualBox, WSL, VPN) over the Wi-Fi or cable address, which could send phones to an address that never opens. Settings → Phones lists this computer's other addresses to try, and reminds you to allow Private networks in the Windows firewall.
- **A new day starts fresh by itself.** At midnight (and the moment the app is opened on a new day) the count goes back to zero and the meeting becomes midweek or weekend by the day of the week. Before, yesterday's numbers stayed on screen until someone tapped.

## 0.5.3 · 2026-11-04

### Added
- **Counting setting.** Settings → Counting picks how attendance is counted when there is no publisher list: **By section** (Left, Center and Right, as before) or **Overall** (type the Kingdom Hall total, plus the Zoom total). The Google sheet shows the overall count on its own row.

### Changed
- **The Attendance spreadsheet now looks like the congregation's sample.** The Weekend and Midweek tabs start in column B with the grey title and date bands, the PUBLISHER / ZOOM / KINGDOM HALL header, the UNBAPTIZED PUBLISHERS and INVITED THRU ZOOM & KH sections, a KINGDOM HALL VISITORS row, and SUB-TOTAL and GRAND TOTAL as formulas.
  The Service Year Record has one block per month (September to August) with every Tuesday and Sunday listed, plus OVERALL TOTAL and AVERAGE rows. Gridlines are hidden and the columns are sized like the sample.
- **Sync now rewrites every meeting.** Press it once to bring spreadsheets made by an earlier version up to the new layout.

## 0.5.2 · 2026-11-04

### Added
- **Connect button.** The AV desk header and the sidebar have a **Connect** button that opens a popup with the large QR code and PIN for phones.
- **Connect a phone in the tray menu.** Right-click the app's tray icon (or the Dock icon on a Mac) and choose **Connect a phone (QR code)** to open a small window with the QR code and PIN, without opening the app first.

## 0.5.1 · 2026-11-04

### Changed
- **Finalize asks who the cleaners are.** With Announce cleaners on, pressing **Finalize** (or **Update the video**) first asks which field service group (FSG 1 to 5) cleans the restrooms and which cleans the hall.
  "FSG" is built in, so only the number is chosen; the choice is saved with that meeting. Settings keeps the on/off switch and the hall's name on the slide.
- **Cleaners slide icons.** The restrooms use the standard restroom sign and the hall a row of chairs.

## 0.5.0 · 2026-11-04

### Added
- **Announce cleaners (optional).** **Settings → Cleaners on the video**: when on, the video's last slide shows the attendance total with the Kingdom Hall and Zoom breakdown on the left,
  and the field service groups assigned to clean the restrooms and the hall on the right. Type the groups (for example `FSG 2`) before pressing **Finalize**; a group left empty is not shown.

## 0.4.1 · 2026-11-03

### Fixed
- **Clearer Google sign-in error.** When Google rejects the app's client ID or secret (`invalid_client`), the app now says so instead of showing a message that looked like an expired sign-in.

## 0.4.0 · 2026-11-03

### Added
- **Publisher list groups.** The list now has **Publishers**, **Unbaptized publishers** and an **Invited** section.
  Invited entries take a name or family group, how many they are, and Kingdom Hall or Zoom. Adding one also marks it for today's meeting.
- **New CSV template.** The blank template has `Publishers` and `Unbaptized publishers` columns. The old `Name,Group` format still imports.
  Capitalised `UNBAPTIZED PUBLISHERS` and `INVITED` lines in pasted lists and Excel files start the matching groups.

### Added (Google)
- **Google Sheets sync.** **Settings → Google Sheets → Connect Google** writes every finalized meeting to `Attendance | <Congregation>` and `Log for Attendance | <Congregation>`.
  Later changes overwrite the meeting's rows; offline meetings wait in a queue; the Log starts fresh tabs each September 1 and keeps the old ones.
  On connect the app looks for sheets it already made in that account and asks before creating a second pair. Needs a Google Cloud client ID (see the README).
- **Privacy wording.** Names are now kept on the AV computer and in the connected Google account.

### Changed
- **The app is now called Kingdom Hall Attendance** (window, tray, installer `Kingdom-Hall-Attendance-Setup-<version>.exe`). The data folder keeps its old name, so nothing is lost on update.
- **Finalized meetings can still be changed.** A mark, tap or Zoom total changed after **Finalize** overwrites that meeting's record in History
  and flags the video as out of date. The AV desk shows **Update the video**; the Unlock button is gone.
- **Attendance video is 20 seconds** (was 12): intro 2.5 s, Kingdom Hall 3 s, Zoom 3 s, total 11.5 s. Still 30 fps, 1920×1080.

### Notes
- The Google sync is tested against a fake Google only; it has not run against real Google yet.
