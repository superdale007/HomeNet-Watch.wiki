## No devices were found

Check Settings → *Finding devices*: the address range should match your home network (click **Use my network**). A VPN can hide your home network; pause it and scan again.

## A device shows offline but it's on

Many phones, TVs and smart plugs ignore ping or doze. In its details, untick *Answers to ping* and tick *Check it is present*, or watch a port it offers.

## Lots of "slow" devices

Wi-Fi gadgets that sleep often answer slowly. Raise *Call a device slow above* in Settings, or mute "Slow responses" in Alerts → Tuning.

## My NAS shows "no answer"

Make sure SNMP is switched on in the NAS, the version matches, and the community or v3 user and passwords are exactly the same in both places. Some NAS firewalls block SNMP (UDP port 161); allow it for your home network.

## The Data column in Apps & sites is empty

On Windows use **Restart as administrator**. On Mac and Linux only connection counts are available for now.

## The Lookups tab says it needs administrator rights

Windows 11 only shows its list of recent lookups to administrators. Use **Restart as administrator**; what was seen earlier stays in the list.

## Update says the program is in a protected folder

Move HomeNet Watch to a folder of your own (for example in Documents), or download the new version from the release page.

## The speed test is slower than my plan

Wi-Fi, other devices and busy evenings all affect results. Test with a cable to the router and nothing else running.

## Where did the window go?

Closing it hides it while HomeNet Watch keeps watching. Click its icon by the clock (Windows: look behind the **^** arrow), or simply start HomeNet Watch again.

## Phone alerts don't arrive

Press **Send a test and check it** in Settings → Phone alerts. If it says ntfy's server has the message, the problem is on the phone: it's subscribed to a different topic (compare the spelling, or subscribe again by scanning the QR code), or notifications for ntfy are turned off in the phone's settings. Remember only critical alerts are sent unless you chose *warnings too*.

## Starting over

Settings → *Your data* → **Forget all devices and history**. Make a backup first if you might want anything back.

---
HomeNet Watch by DDID · [DaleDumbsITDown.com](https://daledumbsitdown.com) · [Download the latest version](https://github.com/superdale007/HomeNet-Watch/releases/latest)
