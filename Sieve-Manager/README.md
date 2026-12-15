# Sieve Manager

Open, edit, validate and activate server-side Sieve scripts over ManageSieve. Review routing suggestions from messages and run server-side refiltering where the mail server provides the required service.

[Download 0.3.1](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Sieve-Manager/sieve-manager-0.3.1.xpi) · [Package checksum](sieve-manager-0.3.1.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Sieve Manager** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Sieve Manager exists

Server-side Sieve rules run even when Thunderbird is closed. Sieve Manager brings the active script and its includes into Thunderbird so you can review routing decisions, make a small change in the right list and validate it with the server.

## Connect and edit

1. Open **Tools → Sieve Manager**.
2. Add the ManageSieve connection provided by your mail administrator. Use the connection's secure transport setting and select the account it belongs to.
3. Fetch the server's scripts and open the one you want to edit. The editor reads the server copy when it opens and displays the saved copy after a verified save.
4. Edit and validate the script before saving it. Choose activation separately when you intend to change the active script.

Edits in the open editor are held in memory while you work. ManageSieve credentials use Thunderbird's credential storage. Server script changes may change how newly delivered mail is filed.

## Use messages to review rules

Select one or more messages and use the Sieve Manager context menu to trace processing or request a routing rule proposal. The proposal looks for repeat patterns in recipients and senders and compatible lists in the active scripts. Review the proposed value and destination, choose another candidate, or open the editor. Saving a proposal updates the server script only after confirmation and validation.

The trace is an inspection tool. Refiltering selected messages, a folder, or the Inbox after a confirmed rule save is performed by the mail server. That action requires a server configured with the compatible refilter service and an explicitly mapped mailbox. ManageSieve editing works with the ManageSieve service alone.

## Permissions and source

Native Thunderbird access supplies the ManageSieve transport and access to Thunderbird credentials. Message access supports proposals and refiltering initiated from Thunderbird. The scripts and message delivery decisions reside on the mail server.

Sieve Manager is distributed under the GNU Affero General Public License version 3. The corresponding source for this exact version includes the extension, the WebAssembly engine, vendored dependencies and build instructions. [License](COPYING.txt)

[Corresponding source for 0.3.1](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Sieve-Manager/sieve-manager-0.3.1-source.zip) · [Source checksum](sieve-manager-0.3.1-source.zip.sha256)

## Support

Include Sieve Manager, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
