Settings → **Phone alerts**. Choose whether to send *critical alerts only* (something went offline, a disk failed, router impersonation…) or *warnings too*, and whether quiet hours hold them back. At most 20 messages an hour are sent, and several alerts at once are combined into one message. Your computer sends them, so HomeNet Watch needs to be running (it can be in the background).

## Setting up the free ntfy app

1.  Install the free **ntfy** app on your phone (App Store, Google Play or F-Droid). On iPhone, allow notifications when it asks.
2.  In HomeNet Watch tick *Send alerts to my phone*. A **topic** made of five everyday words (like `homenet-maple-otter-comet-lilac-harbor`) is filled in for you.
3.  In the ntfy app tap **+** (Subscribe to topic), type the topic **exactly** as shown, and keep the server as `ntfy.sh`. Or scan the **QR code** next to the topic with your phone's camera: it opens your alerts page, where you can see the messages and copy the topic.
4.  Click **Send a test and check it**. HomeNet Watch sends a test, then asks ntfy's server whether it arrived on your topic, and tells you the result.

> ℹ️ **The test arrived at ntfy but not on my phone?**  
> Then the phone is subscribed to a slightly different topic. Compare the spelling letter by letter, or remove the subscription in the ntfy app and subscribe again by scanning the QR code. Older, random-looking topics are hard to type: click **New easy-to-type topic** and subscribe to the new one.

> ⚠️ **Keep the topic private**  
> Anyone who knows the topic name can read your alerts, so treat it like a password. If you run your own ntfy server, put its address in *Server*.

Email alerts were removed in version 0.8: they needed your mail password stored on this computer, and phone alerts do the same job without that risk.

---
HomeNet Watch by DDID · [DaleDumbsITDown.com](https://daledumbsitdown.com) · [Download the latest version](https://github.com/superdale007/HomeNet-Watch/releases/latest)
