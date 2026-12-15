# Unified Folder Manager

Manage Thunderbird saved searches across accounts, find source folders that a search misses and build a unified archive view. Choose a flame icon for a combined Junk or Spam search.

[Download 0.1.13](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Unified-Folder-Manager/unified-folder-manager-0.1.13.xpi) · [Package checksum](unified-folder-manager-0.1.13.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Unified Folder Manager** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Unified Folder Manager exists

A saved search can show folders from several accounts in one place. As accounts and folders change, it becomes difficult to tell which sources a search actually includes. Unified Folder Manager exposes that membership and makes gaps visible.

## Review a saved search

1. Open **Tools → Unified Folder Manager**.
2. Select an existing saved search. Review its included folders across accounts.
3. Filter the list, select the exact folders you want, then choose **Save sources**.

Selecting a parent folder applies to that folder only. Select the children you want explicitly. The **Folders outside saved searches** view shows folders whose coverage needs review. The manager works with source membership. A saved search's own criteria can still exclude individual messages.

Choose **Folder icon** to select a standard folder or a flame. **Automatic** uses the flame for a Junk or Spam search that combines junk sources from multiple accounts.

## Discover folders and manage archives

Opening the manager starts discovery on available Internet Message Access Protocol (IMAP) accounts. The pass can subscribe to selectable, unsubscribed non-archive folders. Use **Cancel and continue with known folders** to stop further discovery and work with the available results.

The **Archives** tab lists archive folders across accounts. Choose the folders and review the selection before saving a unified archive search. An unsubscribed archive folder can be inspected and subscribed explicitly when you want to include it.

## Permissions and data

The add-on uses Thunderbird's native saved-search definitions, properties and folder subscription functions. It needs native Thunderbird access for that work. Search membership changes the view over existing folders and does not move messages. Internet Message Access Protocol folder discovery uses Thunderbird's existing authenticated sessions and the normal mail servers for those accounts.

## Support

Include Unified Folder Manager, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
