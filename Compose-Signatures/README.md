# Compose Signatures

Choose, switch and remove signatures in the current draft. Use local text and HTML files or signatures saved in Thunderbird, with safeguards for edited signatures and quoted mail.

[Download 0.1.13](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Signatures/compose-signatures-0.1.13.xpi) · [Package checksum](compose-signatures-0.1.13.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Compose Signatures** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Compose Signatures exists

People often use a different signature for a project, language or role while writing from the same address. Compose Signatures lets them select that text in the draft and keeps shared signature files in a folder they control.

## Configure signatures

Open **Tools → Compose Signatures** in the main window. Select a signature folder and save it, or create a signature in the add-on. Top-level TXT and HTML files with the same basename form one signature. A manually saved signature has a plain-text version and can also have an HTML version.

## Insert or change a signature

1. Open **Tools → Compose Signatures** from a draft and select a signature.
2. The add-on inserts it at the end of the current text, before the first top-level quotation. It adds the regular signature separator if one is needed.
3. Select a different signature to switch, or use **Remove signature** to remove an unchanged signature that the add-on inserted.

Thunderbird's own signature can be replaced when you explicitly enable that option for the operation. If you have edited a signature since inserting it, the add-on asks you to remove it yourself before switching. Signature text in existing quotations stays outside the edit.

## Formatting and data

Plain-text messages use plain text. The HTML version supports basic formatting, line breaks, lists and supported links. Scripts, remote images and unsupported markup are discarded by the sanitizer. Manually entered signatures live in local Thunderbird extension storage. The native file integration reads from the folder you choose and does not modify the source files.

The **Choose a signature** and **Remove an unchanged Compose Signatures signature** commands can be assigned in Thunderbird's add-on shortcut settings.

## Support

Include Compose Signatures, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
