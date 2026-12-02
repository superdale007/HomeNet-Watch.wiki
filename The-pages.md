## Dashboard

The overview: whether the internet is connected, how many devices are online, which need attention, and which are offline. Click a tile to jump to those devices. Below that are the internet and router response times (30 minutes, 1 hour or 6 hours), a device-status ring, a **Needs attention** list and the most recent alerts.

Colours used everywhere: 🟢 online 🟠 slow or partly answering 🔴 offline 🔵 checking ⚪ paused.

## Devices

Every device in one list. Search by name, address or maker; filter by **Online**, **Needs attention**, **Offline** or by **room**; click a column title to sort. **+ Add device** watches something the scan didn't find, even outside your home (a website or game server).

Click a device to open its **details panel** on the right:

- **Check now / Pause / Remove.** Pausing stops checks and alerts (for example while a device is away for repair).
- **Response:** current, average, best and worst response time, plus a strip of recent checks (green answered, amber slow, red missed).
- **Details:** rename it, choose its type, set a **room / group** (like "Office"), and see its address, hardware address, maker, first/last seen, uptime and outages.
- **What to watch:**
  - *Answers to ping:* the normal "are you there?" check.
  - *Check it is present:* for devices that ignore ping (many phones): it asks the device for its hardware address instead.
  - *Alert me…:* whether this device may raise alerts.
  - *Services (ports):* check a specific service, like 80 (web page) or 445 (file sharing). Ports seen during the last scan are offered as one-click buttons.
  - *Check a web page loads:* fetches a page (plain http) and can require certain words on it.
  - *Check it can look up web addresses (DNS):* useful for your router or the Internet entry.
  - *System stats (SNMP):* read storage, disks, temperature, processor and traffic; see [Setting up your NAS](Setting-up-your-NAS).
- **Recent events** for this device, and your own **notes**.

## Network map

Internet at the top, your router below it, and every device in rows underneath, coloured by status. Offline devices get a dashed red line. Drag devices to arrange them; **Arrange automatically** puts everything back. With many devices, use **Group by Type** or **Group by Room** at the top to sort them into labelled bands (rooms come from each device's *Room / group*). Click a device for its details.

## Traffic

How much **this computer** downloads and uploads: right now, today, and over the last 7 days compared with the week before.

- **Live:** the last 5 minutes, download above the line, upload below.
- **History:** choose 1 hour, 6 hours, 24 hours, 7 days or 14 days. Drag the **Timeline** slider to look back in time; **Now** jumps back. Hover a bar for exact numbers.

History is recorded while HomeNet Watch is open and kept for 14 days.

## Apps & sites

Which programs on this computer use the internet, and where they connect. Five tabs:

- **Programs:** each program with its **trust** status (signed by its maker, part of the operating system, not signed, or trusted by you), how many connections are open now, today and in total, and the data it used.
- **Destinations:** every internet place contacted, with its name, **category** (Advertising, Analytics, Content delivery, Updates, Cloud, Social, Streaming, Gaming), country, programs and ports.
- **Countries:** a world map of where traffic goes (turn on country lookup first; see [Privacy](Privacy)). **Click a country** (a dot on the map or its name below) to see which programs connect there, how many connections they make and which places they reach.
- **Connections now:** live list of open connections.
- **Lookups:** the web addresses (like `www.example.com`) this computer looked up, which programs used each one, and what they point to. Names that look like **data hidden in lookups** are shown in red at the top. On Windows this needs **Restart as administrator** (the same switch as data per program); Mac and Linux don't offer a readable lookup list yet. Browsers using "secure DNS" skip the list, so their names may be missing.

Click any program or destination for its details. For a program you'll see where it lives, what started it, who signed it, its **fingerprint (SHA-256)** and the places it connects to. **Trust this version** remembers the fingerprint: if the program file ever changes (for example it's tampered with), you get an alert. After a normal update, simply trust the new version.

> ℹ️ **Data per program**  
> On Windows, counting data per program needs administrator rights: click **Restart as administrator**. Without it, connections are still counted. On Mac and Linux, connection counts are shown.

**Save as spreadsheet** writes the programs and destinations as two CSV files to your Documents folder.

## Insights

What stands out, in plain words:

- **Worth a closer look:** programs that changed since you trusted them, aren't signed, run from odd places like Downloads or Temp, talk to many countries, or check in with the same place like clockwork.
- **What changed since yesterday:** new programs, new internet places and countries, new devices at home, devices not seen lately, and today's activity compared with yesterday. (On the first day everything is new, so you'll see a summary instead.)
- **Phoning home:** programs that went online in many different hours of the day.
- **Ads & tracking:** programs contacting advertising or analytics services.

Click an item to open the program, destination or device.

## Speed test

Press **Start test** to measure response time, download and upload using Cloudflare's public speed test. A test takes about 20 seconds and uses roughly 50–200 MB of data. Results are kept under **Recent results**.

> 💡 **Getting a true reading**  
> Pause big downloads and streaming first. For your connection's full speed, test from a computer plugged into the router with a cable.

## Performance (NAS)

One card per device that shares its stats: processor, memory and temperature gauges, **storage** (volumes show free space; storage pools show how much is assigned to volumes, and a fully assigned pool is normal), each **disk** with model, temperature and health, network traffic and the last hour's trend. Problems such as a failing disk, a degraded storage pool, a full volume or high temperature appear at the top of the card and as alerts.

**Details** opens the device; **✖ Remove** stops reading its stats (it stays in Devices). Add devices with **Read stats from a device** at the bottom.

## Alerts

Everything that happened, newest first. Filter by **All**, **Not seen yet**, **Critical** or **Security** (alerts linked to a known attacker technique). Click an alert to read **what it means**, **what you can do**, and for security alerts its **MITRE ATT&CK** technique with its name and the attacker's goal (the "tactic"), for example *T1557.002 ARP Cache Poisoning (Credential Access, Collection)*. Click it to read more on attack.mitre.org. From there you can also open the device or **Mute alerts like this**. **Save as spreadsheet** exports every alert with its explanation and technique.

When something critical happens (like a device going offline), a **red bar** appears across the top until you click **View alerts** or **Mark as seen**. HomeNet Watch can also play a sound and flash its taskbar/Dock icon (see Settings).

The **Tuning** tab shows, for each type of alert, its MITRE ATT&CK technique (if any), how many arrived in the last 30 days and how many you actually opened. Types you never open are good candidates to mute; muted alerts are still recorded, just hidden and silent.

## Reports

Availability of every device (how often it answered), average and worst response, outages and total time offline.

- **This week's report** saves a standalone web page to your Documents folder and opens it: usage compared with last week, busiest programs, what's new, countries, alerts and speed tests. It works offline and can be shared.
- **Save as spreadsheet (CSV)** exports the device table.

## Settings

At the top is the **Checkup**: one-click tests for the things that are worth confirming once, each with a plain result underneath:

- **Icon by the clock:** whether it's there, and **Hide the window now** so you can practise bringing it back.
- **Start with the computer:** on or off, and if it points at an older or moved copy of HomeNet Watch, **Fix it**.
- **Phone alerts:** whether they're set up; the test with a delivery check is in *Phone alerts*.
- **Secure NAS stats (SNMP v3):** **Test sign-in now** for each NAS using v3, or step-by-step Synology instructions if none does yet. The same button is in the NAS's details panel.
- **In-app updates:** whether this copy can update itself, and **Check the latest release**: type your repository (owner/name) to confirm the newest GitHub release has the Windows, Mac and Linux files, the fingerprints and the user guide.

| Section                         | What you can set                                                                                                                                                                                                                                                                                                                                                                               |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Checking                        | How often devices are checked (default every 30 s), how long to wait for an answer, and monitoring on/off.                                                                                                                                                                                                                                                                                     |
| Alerts                          | When a device counts as slow (default 150 ms, judged over 3 checks in a row), whether slow alerts are only for the router, internet, NAS and network gear (default on), how many missed checks mean offline (default 2), and alerts for new devices. **Apply these quieter defaults to all my devices** resets each device's "Alert me" switch to the default for its type. |
| When something goes wrong       | Warning sound, flashing the taskbar/Dock icon, pop-up notifications when the window isn't in front, and **quiet hours** (no sound, flashing or pop-ups, for example 22:00–07:00).                                                                                                                                                                                                              |
| Running in the background       | Keep watching when the window is closed, start with the computer, and **Quit HomeNet Watch now**. See [below](Running-in-the-background).                                                                                                                                                                                                                                                 |
| Phone alerts                    | Send critical alerts (or warnings too) to your phone through the free ntfy app, with a QR code to subscribe and a delivery check. See [below](Alerts-on-your-phone).                                                                                                                                                                                                                                          |
| NAS & system stats              | How often stats are read, and warning limits: volume fullness (90%), disk temperature (60 °C), the NAS's own temperature (70 °C) and processor load (90%).                                                                                                                                                                                                                                     |
| Finding devices                 | Which addresses to scan (normally your whole home network), how often to look for new devices (default every 6 hours), and **Scan now**.                                                                                                                                                                                                                                    |
| Internet destinations & devices | Country lookup on/off, and after how many hours a missing device is reported (default 24).                                                                                                                                                                                                                                                                                                     |
| Backup & restore                | See [below](Backup-and-restore).                                                                                                                                                                                                                                                                                                                                                                          |
| Your data                       | Where everything is stored, and **Forget all devices and history** to start over.                                                                                                                                                                                                                                                                                           |

## About

Version and build date, **Check for updates**, the **What's new** list, privacy details, the glossary, and ways to support DDID (PayPal @dalemeredith and Ko-fi ko-fi.com/superdale).

---
HomeNet Watch by DDID · [DaleDumbsITDown.com](https://daledumbsitdown.com) · [Download the latest version](https://github.com/superdale007/HomeNet-Watch/releases/latest)
