# Compose Contacts

Compare contacts between one Google account and a writable local Thunderbird address book. Preview creates and field changes in either direction and apply only the entries you select.

[Download 0.1.13](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Contacts/compose-contacts-0.1.13.xpi) · [Package checksum](compose-contacts-0.1.13.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Compose Contacts** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Compose Contacts exists

Address books can diverge when a contact is edited on a phone, in Google Contacts or in Thunderbird. Compose Contacts shows those differences before changing either address book, so you can keep the better record for each person.

## Compare and apply

1. Open **Tools → Compose Contacts**.
2. Connect a Google account through Google Manager. The advanced standalone connection can be used with a registered Google Desktop client.
3. Choose the Google account, a writable local address book and one of the available directions. Choose **Preview changes**.
4. Review the proposed match or create action for each contact. Each action starts at **Skip**.
5. Choose **Apply selected changes** when the preview matches what you intend to change.

Email addresses establish unique matches. Duplicate or ambiguous address matches need manual review. Contacts without an email address can be created explicitly. Review those records for existing copies in the destination before applying the selection.

[Google Manager setup](../Google-Manager/)

## Fields and limits

The add-on compares names, email addresses, phone numbers, plain-text notes and website addresses. Existing destination data outside these fields, such as a contact photo, is retained. It works with Google's main contacts collection and a local Thunderbird book. The workflow offers explicit creates and updates and does not delete contacts or run scheduled synchronization. Completed writes remain in the destination if a later write fails.

## Data handling

The preview reads the contact collections you choose. Read and write requests go to those address books, and the preview is kept in memory while it is open. Google Manager keeps the tokens for shared connections. For standalone connections, Compose Contacts stores Google credentials through Thunderbird. Thunderbird requests local address-book access and native access for the standalone authorization flow.

## Support

Include Compose Contacts, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
