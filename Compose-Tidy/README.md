# Compose Tidy

Clean up recipient display names and repeated subject prefixes, start HTML replies in Paragraph format, and reply with a shorter quote that keeps the latest message.

[Download 0.2.2](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Tidy/compose-tidy-0.2.2.xpi) · [Package checksum](compose-tidy-0.2.2.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Compose Tidy** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Compose Tidy exists

While replying, Thunderbird can show bare addresses, several reply or forward prefixes, or a caret in an unintended format. Long quoted threads can also make a current reply difficult to read. Compose Tidy handles those recurring edits in the open draft and makes a shorter quote available when you choose it.

## Tidy a draft

Open **Tools → Compose Tidy** in a compose window and choose **Tidy now**. From the add-on settings you can choose the cleanup actions and when they run, including automatic cleanup and the check immediately before sending. You can also assign **Tidy the current message** in Thunderbird's shortcut settings.

- Add a display name to a bare mailbox when matching local contacts agree on the name. The mailbox address is preserved.
- Normalize recognized reply and forward prefixes to **Re:** and **Fwd:**, and collapse repeated adjacent prefixes of the same kind.
- Prefer Paragraph at an empty HTML writing position. Ctrl+Home at a leading quotation can give you a Paragraph position above it.
- Skip the header resize separator when tabbing between the subject and body. Mouse resizing remains available.

## Reply with only the latest quote

While viewing one message, use **Ctrl+Alt+R** or your assigned **Reply with latest quote** shortcut. The command keeps a quote of the latest message and trims recognized earlier quotations and signatures. It relies on Thunderbird's native quote interface from version 155 onward and opens a regular reply when shortening is unavailable or uncertain.

## Permissions and data

The add-on works with the open draft, the currently displayed message for a short reply, and the local address book for display names. Settings are stored in the Thunderbird profile. Native Thunderbird access supports the compose focus and short-reply features. Message processing is local.

## Support

Include Compose Tidy, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
