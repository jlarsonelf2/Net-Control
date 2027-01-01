# What's new in Net Control

The changes in each version, newest first.

## Rev 18 (December 31, 2026)

**Nets that kept running**

- A net left running no longer counts hours for days. If nobody is connected for 4 hours, it ends by itself at the time it was last in use.
- If you come back sooner, or nothing is entered for 4 hours, it asks if the net is over. You can end it as of the earlier time or carry it on.
- **End net** says plainly that the net is still running until you press **End the net now**. Pressing Enter no longer cancels it.
- A green bar shows when the net has ended and it is safe to close the page. Your browser warns you if you close it with a net still running.
- Fixed: people on a net that had ended could still show as checked in and overdue.

**Assignments**

- Everyone starts with a blank assignment every time they check in. Nothing is carried over from the last net.
- Someone who signs out and comes back also starts blank, unless it was within 5 minutes.
- The Assignment column is no longer used in the member list.

**Starting the program**

- Fixed: the program could stop with an error if Windows had the data file busy for a moment. It now waits and tries again.
- If you start it twice by mistake, the second one opens the page that is already running.

**Connections and call signs**

- Fixed: a lost connection was sometimes missed, or still showed as lost after it came back. Both sides now notice every time, and the alert clears by itself.
- The address for others to open is in a yellow box at the top, with a **Copy** button.
- A zero in a call sign has a slash through it, so it cannot be mistaken for the letter O. It shows in the list, on the map and in the printed report.
- The warning about unsent entries shows only when something has not been sent.

## Rev 17 (December 30, 2026)

**Key positions**

- Mark the assignments you cannot do without, such as the EOC or a gate keeper. Everyone signed in is told if that person loses their connection.
- Each person is watched separately, so three gate keepers at three gates are three posts.
- The net controller is asked to call them on the radio, and marks **Heard** or **No answer**. A post that is not covered can then be filled.
- A **Key positions** list shows who is connected, who is by radio only and who is lost.
- Only the net controller, the backup and the host or an admin can change key positions, change who runs the net, or end it.
- The backup can take over if the net controller is gone.

**Importing**

- People, spotter points and assignments all ask the same question: **Add to what is here** or **Replace the whole list**. It always starts on Add.
- A green line tells you when an import is saved and there is nothing left to do.
- Assignments can be imported from a list.

**Other changes**

- A notice when a new version is available, with a link to the download page. It never shows during a net, and it can be turned off.
- The web version reminds the net controller to save a safety copy every 60 minutes. The time can be changed.
- While disconnected, the page shows how many entries are waiting to be sent. It warns you before you close it.
- New program icon.
- **What's new** in Help lists the changes in every version. Click the Rev number to open it.
- Fixed: in light mode, the call sign of someone who had turned red could not be read.

## Rev 16 (December 28, 2026)

**Easier to see**

- In light mode, every box you type in or press has a clear outline, including B1 to B12 and the map page.

**Web version, for running on a server**

- Each person has their own login: Admin, Net controller, Helper or View only.
- Admins make one-time login links. No email addresses are kept for logins.
- Net controllers can give a helper a pass that ends when the net ends.
- Connections are encrypted through https. A login pauses after several wrong passwords.
- **Save a safety copy** lets a controller carry on in the stand-alone version if the server goes down.
- Admins are reminded after 90 days without a full backup file.

**All versions**

- **Reports by month or year:** one file of all the nets, or hours by person.
- Full backup files and setup files can be locked with a password.
- **Save problem report** in Setup, for troubleshooting. Call signs and positions are left out.
- **Print the manual** button in Help.
- New Documents folder with the manual, the server requirements and a server guide.

## Rev 15 (December 27, 2026)

- National Weather Service alerts for the counties on your map, with a flashing bar in the alert's color.
- Clicking an assignment or location highlights it and opens the whole list.
- If the Location column is off, a **Locations are off. Turn on** button shows above the list. The program asks before turning locations off.
- Usual frequency can be set in Setup and changed for one net.
- Green box added to the map, next to Damage box and Misc box.
- **Print** button on the map, with a second page listing people and boxes.
- Any past net can be deleted, with a copy kept in Backups.
- Logo moved to below the Send button.
- Practice nets, added in Rev 14, were removed.

## Rev 14 (December 27, 2026)

- One start file for everything. It asks if you want to use just this computer or share with others, and you can switch at any time.
- The map works on a single computer, without sharing.
- All directions are built into the program under **Help**, with pictures and a search box.
- A checklist for setting up the first time.
- Sample and blank lists are in their own folder.
- Point names that Excel turns into dates, such as 3-7, are caught and fixed during import.
- The name on the Send button can be changed.
- Practice nets added (removed in Rev 15).
- New license: free for noncommercial use, may not be sold.

## Rev 13 (December 26, 2026)

- Damage boxes (red) and Misc boxes (blue) can be drawn on the map, with notes from anyone helping on the net.
- Boxes go in the net log, the printed report and a second export file.
- More map choices: USGS Topo, Shaded relief, Terrain and Satellite. These need the internet.

## Rev 12 (December 26, 2026)

- The city shown after an intersection comes from official city limits.
- Enter saves a box and goes back to the call sign box. Tab saves it and goes to the next box.

## Rev 11 (December 26, 2026)

- If a call sign is not in your database, the name is looked up in the public license records. This can be turned off.
- A mark after the call sign shows who is not in the database.
- Someone who signs out and returns keeps one line and all their time.
- Setup warns you before you leave without saving.
- The list can be sorted by roll call.
- People at a spotter point can turn red too, if you choose.

## Rev 10 (December 25, 2026)

- The map: streets for the counties you choose, on its own page for a second screen. It works without the internet once downloaded.
- Pins for people, placed by spotter point, by intersection or by hand.
- Live APRS tracking. The program only listens and never transmits.
- Spotter points can be imported from a list.
- Roll call: people turn red after 30 minutes without being heard. The time can be changed.
- Ending a net asks if everyone is accounted for. Last known locations go in the report.
- Each type of net can have locations on or off.

## Rev 9 (December 23, 2026)

- Desktop shortcut that can be pinned to the taskbar.
- The list can be sorted by assignment.
- Credit line: Designed by John Larson, KF0SLC.
- The version number is in the name of the zip file from here on.

## Rev 1 to Rev 8 (December 2026)

Separate copies of these were not kept, so their changes are listed together. By the end of them, the program had:

- Check-in and sign-out by call sign, with hours for each person
- A member database, with import from a spreadsheet
- Up to 12 colored boxes for each person
- Notes, and comments that flash when a new one comes in
- A backup net controller
- The group's logo, and scripts to read on the air
- Export to a spreadsheet, a printed report and a Send button
- Sharing a net with other computers, using host, share and view-only codes
- Automatic backups, and setup files for other net controllers
- Setup for a Raspberry Pi
