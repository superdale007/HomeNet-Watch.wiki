NAS boxes share their stats through **SNMP**, which is usually switched off. Turn it on in the NAS first:

| NAS            | Where                                                                                         |
|----------------|-----------------------------------------------------------------------------------------------|
| Synology (DSM) | Control Panel → Terminal & SNMP → **SNMP** tab → tick *Enable SNMP service*.                  |
| QNAP (QTS)     | Control Panel → Network & File Services → **SNMP** → enable the SNMP service.                 |
| UGREEN (UGOS)  | In the Control Panel, find the **SNMP** setting (under network or services) and switch it on. |

Then choose how HomeNet Watch signs in, and enter **the same settings** in the NAS's details panel in HomeNet Watch (Devices → click the NAS → *System stats*):

- **v1 / v2c (simple):** a "community" word, usually `public`. Easy, but sent unencrypted on your home network.
- **v3 (secure):** a user name with an **authentication** type (MD5, SHA-1 or SHA-256) and password, and optional **privacy** (encryption) with DES or AES-128 and a second password. Use AES and SHA where you can.

Within a minute the NAS appears on the **Performance** page. If it doesn't, the details panel shows why (for example "wrong authentication password or protocol" or "the device doesn't know this SNMP v3 user name").

> ℹ️ **Your passwords**  
> On Windows, SNMP v3 passwords are saved encrypted for your Windows account. On Mac and Linux they're kept in your private settings file, readable only by you. Backups never contain them.

---
HomeNet Watch by DDID · [DaleDumbsITDown.com](https://daledumbsitdown.com) · [Download the latest version](https://github.com/superdale007/HomeNet-Watch/releases/latest)
