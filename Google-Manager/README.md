# Google Manager

Connect several Google accounts once and reuse the connections in Attachment Manager and Compose Contacts. Manage account authorization centrally while each add-on keeps its own workflow.

[Download 0.1.11](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Google-Manager/google-manager-0.1.11.xpi) · [Package checksum](google-manager-0.1.11.xpi.sha256) · [All ThunderForge add-ons](../README.md#add-ons)

## Install

Download the XPI package above. In Thunderbird 140.0 or later, open **Add-ons and Themes**, open the gear menu, and choose **Install Add-on From File…**. Select the downloaded file and review Thunderbird’s permission prompt. Open **Tools → Google Manager** to find the add-on. [Thunderbird installation guide](https://support.mozilla.org/kb/installing-addon-thunderbird)

## Why Google Manager exists

Importing calendar events and reviewing contact changes should not require setting up the same Google account in two places. Google Manager keeps verified accounts and their authorization together and lets the companion add-ons request only the Google actions they support.

## Configure a Google client

1. Create or select your Google Cloud project and enable the **Google Calendar API** and **People API**.
2. Configure the Google Auth platform consent screen, audience and data access. For an external project in testing, add the accounts you want to use as test users.
3. Create an OAuth client of type **Desktop app**. Open **Tools → Google Manager** and enter its client ID and secret, or import its downloaded Desktop configuration.
4. Choose **Connect Google account**. Complete Google sign-in and consent in your browser. The connection is ready when the account appears in Google Manager.

The add-on uses the desktop application's loopback callback. Google and an organization's Workspace administrator control who can grant access. Use the same Google Cloud project for the client and the enabled services. [Google desktop authorization](https://developers.google.com/identity/protocols/oauth2/native-app)

## Use and remove connections

In a companion add-on, choose **Google Manager** as the provider and select a connected account. Attachment Manager can then import to its calendar or contacts. Compose Contacts can preview and apply contact changes for the selected account. Removing a connection in Google Manager removes local authorization for both add-ons when they use it. You can revoke the grant at Google from your account's third-party connections.

[Attachment Manager](../Attachment-Manager/) · [Compose Contacts](../Compose-Contacts/)

## Data and permissions

Thunderbird's credential storage holds the client configuration and refresh credentials. Short-lived access tokens stay in Google Manager. The companion add-ons receive the results of their supported Google operations. Native Thunderbird access provides credential storage, the browser launch and the temporary local callback. Contact and calendar data remain in the selected services and clients.

## Support

Include Google Manager, the add-on version, your Thunderbird version and operating system, and the steps that reproduce the problem. Use sample data when reporting issues. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
