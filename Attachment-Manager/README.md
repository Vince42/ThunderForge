# Attachment Manager

Save attachments from selected messages, automate recurring local downloads with sender rules, and import calendar invitations or contact cards into a chosen Google account after review.

[Download 0.1.14](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Attachment-Manager/attachment-manager-0.1.14.xpi) · [Package checksum](attachment-manager-0.1.14.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Attachment Manager** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Attachment Manager exists

Attachments arrive as documents to file, calendar events to schedule and contact details to keep. Attachment Manager makes those actions available from the message and gives each a clear destination. It also removes repetitive downloads when a known sender regularly delivers the same kind of file.

## Save files

1. Select one or more messages in Thunderbird.
2. Open **Tools → Attachment Manager** and choose **Load selected messages**.
3. Choose the attachments and the local destination folder. Existing files are kept, and a name collision produces a unique filename.

Use **Automatic saves** to add an exact From address or an exact domain, choose a local destination, and optionally limit the rule by filename extension. A domain rule covers that domain only. Rules act on new messages. The From header is the matching input, so it can be spoofed.

## Import events and contacts

For one attached calendar item, open its context menu and choose **Attachment Manager: Review calendar import…**. Select the connected account and a writable calendar, supply a time zone when an event needs one, and confirm after reviewing the event. A calendar import creates a private copy and does not send an invitation response.

Select a vCard in the manager to preview the contact and confirm the Google destination. The add-on tracks completed imports in this profile. It does not merge an imported card into an existing Google contact. Automatic sender rules save files locally and never trigger a Google import.

[Google Manager setup](../Google-Manager/)

## Permissions and limits

Local file saving is available without a Google account. Google imports require an explicitly configured connection. You can use Google Manager as a shared provider or configure the standalone Google connection in the add-on. The add-on needs message access to read selected attachments and native Thunderbird access for folder selection, saving and standalone account authorization. It sends event or contact data to the chosen Google account only when you confirm the import. The current attachment limit is 100 MiB per file.

## Support

Include Attachment Manager, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
