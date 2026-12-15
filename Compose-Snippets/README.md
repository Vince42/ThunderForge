# Compose Snippets

Insert saved text blocks into HTML or plain-text drafts. Recipient placeholders can insert a single addressee’s email, display name or name fields from a matching local contact.

[Download 0.1.11](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Snippets/compose-snippets-0.1.11.xpi) · [Package checksum](compose-snippets-0.1.11.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Compose Snippets** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Compose Snippets exists

Many messages repeat a meeting follow-up, answer or set of instructions. Compose Snippets saves the reusable text and inserts it where you are writing. The optional recipient fields help personalize the greeting when the draft has a single addressee.

## Create and insert a snippet

1. In Thunderbird's main window, open **Tools → Compose Snippets**. Choose **New**, give the snippet a name and enter its text.
2. In a draft, place the cursor in the body or select the text you want to replace.
3. From the compose window, open **Tools → Compose Snippets**, search for the snippet and choose it.
4. Use Thunderbird's Undo and Redo to reverse or restore the insertion.

A snippet can contain multiple lines. It is inserted as plain text in both HTML and plain-text drafts. You can assign **Choose a snippet in the compose window** in Thunderbird's add-on shortcut settings.

## Recipient placeholders

- **Email address** uses `{{recipient.email}}`.
- **Display name** uses `{{recipient.name}}` from a unique local contact or from the mailbox as addressed.
- **First name** uses `{{recipient.firstName}}` from a unique local contact.
- **Last name** uses `{{recipient.lastName}}` from a unique local contact.

Address the draft to one mailbox across To, Cc and Bcc when using placeholders. If the recipient or a required name cannot be resolved, the picker explains the problem and leaves the draft unchanged. Snippets without placeholders can be inserted for any recipient list.

## Data and license

Snippets are stored in the local Thunderbird profile. Recipient and contact details are used in memory when inserting a snippet. The add-on works offline. Compose Snippets is available under the MIT license. [MIT license](LICENSE)

## Support

Include Compose Snippets, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
