# Virtual Paddle Rack 2

A pickleball paddle rack for a shared tablet. Players join the queue, see who's next, and enter their own results.

**Version 0.1.** The whole app is one file, `index.html`. The queue rules are the same as [Virtual Paddle Rack v1.6](https://github.com/cespartero/virtualpaddlerack).

## Put it online with GitHub Pages

1. Open **Settings**, then **Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose **main** and **/ (root)**, then **Save**.
4. After a minute or two it's live at https://cespartero.github.io/vpr2/

## First time on the tablet

1. Open the page and tap **Start session**. It asks you to set an organiser PIN (4 to 8 digits).
2. Choose the number of courts, and whether to capture scores or winners only.
3. For full screen, tap **Menu**, then **Full screen**.

To try it out, go to **Menu**, **Organiser jobs**, **Add 12 test players**.

## Who can do what

| Anyone | Organiser PIN |
| --- | --- |
| Join, sit out, come back in | Start or end a session |
| Send the next four, fill all free courts, send singles | Choose who goes on a court |
| End a match, enter the result, undo it | Reorder the queue, change a status, remove a player |
| Swap partners, take back or cancel a match | Backups, change PIN, clear everything |

The PIN is asked for each time and opens one job. It stops accidents and queue jumping, but it isn't strong security.

## Good to know

- The board is saved in the browser on that one device. Two tablets don't share a queue.
- Clearing the browser's data clears the board. **Organiser jobs** has a backup.
- Once the page is open it keeps working if the internet drops, but it needs the internet to load or reload.
- Inter and Space Grotesk are embedded in the page under the SIL Open Font License 1.1.
