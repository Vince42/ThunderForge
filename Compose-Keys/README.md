# Compose Keys 0.1.17

Keyboard shortcuts for the compose toolbar, Thunderbird’s native attachment saving, and HTML message formatting.

[Download Compose Keys 0.1.17](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Keys/compose-keys-0.1.17.xpi) · [SHA-256 checksum](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Keys/compose-keys-0.1.17.xpi.sha256)

[All ThunderForge add-ons](../README.md#add-ons)

## Why Compose Keys exists

Compose Keys keeps common actions within a keyboard workflow. It lets you format a draft, activate a visible toolbar control, or open the attachment dialog without reaching for the mouse. The actions use Thunderbird’s editor and native file dialog.

## Install

1. Download `compose-keys-0.1.17.xpi`.
2. In Thunderbird, open **Add-ons and Themes**. Open the gear menu and choose **Install Add-on From File**.
3. Select the downloaded file and confirm the installation.

Requires Thunderbird 140.0 or later. File installation was verified on Thunderbird 162.0 for Windows.

## Default shortcuts

| Where | Shortcut | Action |
| --- | --- | --- |
| Compose toolbar | `Alt+1` through `Alt+9`, then `Alt+0` | Activate one of the first ten visible toolbar controls in their current order. |
| Single message view | `Ctrl+Shift+S` | Open Thunderbird’s **Save All Attachments** dialog from the preview pane, a message tab, or a separate message window. |
| HTML message body on Windows | `Ctrl+=` | Set Paragraph. |
| HTML message body on Linux | `Ctrl+Shift+0` | Set Paragraph. |
| HTML message body on macOS | `Command+Shift+0` | Set Paragraph. |
| HTML message body | `Ctrl+Shift+1` through `Ctrl+Shift+6` | Set Heading 1 through Heading 6. |
| HTML message body | `Ctrl+Shift+7` | Toggle a numbered list. |
| HTML message body | `Ctrl+Shift+8` | Toggle a bulleted list. |

On a German Windows keyboard, press `Ctrl+Shift+0` for `Ctrl+=`. `Ctrl+Plus` and `Ctrl+Minus` zoom the composer. For the other formatting and attachment shortcuts on macOS, use Command in place of Ctrl. Active toolbar switches such as **Return Receipt** use Thunderbird’s current selection accent.

In a compose window, **Tools → Compose Keys** opens **Format message** for paragraphs, headings, lists, and indentation. It applies formatting at the caret or to the selected paragraphs and supports Thunderbird’s Undo. Indentation shortcuts can be assigned in settings and start unassigned.

In the main window, **Tools → Compose Keys** opens the options. They show the current command shortcuts and link to Thunderbird’s shortcut settings.

## Privacy and license

Compose Keys works locally. It uses the message format and editor selection for formatting and the toolbar order and state for keyboard navigation. Thunderbird opens the attachment dialog and writes files to the location you choose. Compose Keys sends no message, attachment, or usage data and loads no remote code.

The code and keyboard icon are available under the [MIT license](LICENSE). Copyright (c) 2026 ThunderForge.

## Previous release

[Download Compose Keys 0.1.16](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Keys/compose-keys-0.1.16.xpi) · [SHA-256 checksum](https://github.com/Vince42/ThunderForge/raw/refs/heads/main/Compose-Keys/compose-keys-0.1.16.xpi.sha256)

## Support

Include the Compose Keys version, your Thunderbird version and operating system, and the shortcut or toolbar control involved. [Report an issue or request a feature](https://github.com/Vince42/ThunderForge/issues)
