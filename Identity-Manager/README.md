# Identity Manager

Organize many sending identities, find them by email address, and use recipient rules and reply context to choose the right From address. Review sending decisions and optionally check OpenPGP keys.

[Download 0.3.20](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Identity-Manager/identity-manager-0.3.20.xpi) · [Package checksum](identity-manager-0.3.20.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Identity Manager** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Identity Manager exists

Aliases for projects, suppliers or separate roles can make Thunderbird's From menu hard to navigate. Identity Manager makes them searchable and helps you keep the address already used in a conversation or select the address intended for a recipient.

## Find and organize identities

Open **Tools → Identity Manager** to browse the identities by account and domain. Search by email, name or label. The email-address view sorts lexicographically by the complete address. Thunderbird's **Manage Identities** dialog keeps the default identity first, followed by the other addresses in the same order.

Use favorites for regular identities and retire identities you want to keep out of ordinary selections. The manager can preview duplicate identities and compare their settings. It also provides backups and optional analysis of Sent headers to find usages and possible recipient rules.

## Choose a sender

Use **Search identities…** from the From menu or the **Search and choose an identity** shortcut while writing. You can assign identities to shortcut slots. Define fixed sender rules for particular recipients, domains or recipient groups, or allow multiple identities for a recipient.

For replies and forwards, the add-on considers the original message and its delivery information. A supported reply retains its recognized receiving identity. When you reply to or forward a sent message, its original sending identity takes precedence when available. If an address is new, the add-on can offer to save an identity and its signature. When sending, confirmations show the effective sender and may offer to remember the recipient choice.

In the sending confirmation, open **Other identities** to change the sender. **Previously used identities** lists the addresses you have already sent from to the recipient, with message counts from Sent history. The remaining active identities appear below, and the search covers both groups.

## OpenPGP and data

The optional OpenPGP adviser can show key status and open key details. Online discovery starts disabled. If you turn it on, lookups can send the relevant addresses to the configured key-discovery services. The adviser leaves key acceptance and encryption decisions with you.

Identity rules and preferences are stored in the Thunderbird profile. Sent analysis uses local message headers. Native Thunderbird access supplies the identity dialog, signature handling and OpenPGP integration. The add-on works with identities on accounts that already exist in Thunderbird.

## Support

Include Identity Manager, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
