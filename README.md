# Quick Delete for SillyTavern

A trash button on each message (under the avatar, or in the message buttons): **Delete From Here** or **Delete After Here**, always with confirmation.

## Install
Upload `manifest.json`, `index.js`, `delete.js` and `style.css` to the top level of a Git repository,
then use Extensions > Install extension with its URL.

## Button position
In the extension settings: **Automatic** (under the avatar, moving to the message buttons if a theme hides
the avatar column), **Under the avatar**, or **In the message buttons**.

## Notes
- Written against SillyTavern 1.19.1. Deletion uses the native `deleteMessage()` and then saves.
- Deletion is permanent. Export or branch the chat first if you may want it back.
- The range is exact: starting at a reply that used tools keeps the earlier tool-call messages.
- Blocked while generating, swiping or editing a message.
  
