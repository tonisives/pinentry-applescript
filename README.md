# pinentry-applescript

Drop-in pinentry replacement for macOS using AppleScript.

A small shell script that speaks the GnuPG [Assuan/pinentry protocol](https://www.gnupg.org/documentation/manuals/gnupg/Invoking-GPG_002dAGENT.html) and uses AppleScript's `display dialog` for the PIN prompt instead of `pinentry-mac`.

![Pinentry dialog](docs/screenshot.png)

## Why

`pinentry-mac` (and other macOS pinentry variants) use `NSSecureTextField`. macOS has a system-wide setting called Secure Event Input that, when held by some other app (1Password, a stuck sudo prompt, a focused browser password field), blocks keystrokes from reaching `NSSecureTextField` instances in other apps. The dialog appears, the cursor blinks, but every keystroke is silently dropped.

There are other ways to hit this:
- Synthetic keyboard events via Hammerspoon, AppleScript `keystroke`, or any accessibility API are blocked by Secure Event Input by design (it's the anti-keylogger feature).
- Some users see the field stop accepting input intermittently with no obvious culprit (`ioreg` and `log show` show nothing holding Secure Input).

This script sidesteps the whole problem. AppleScript's `display dialog ... with hidden answer` uses a regular `NSWindow` text field, not `NSSecureTextField`. Input is masked as dots, but typing works normally regardless of Secure Event Input state.

## How it works

GnuPG's `gpg-agent` doesn't care whether `pinentry-program` is a binary or a script - it just speaks the [Assuan protocol](https://www.gnupg.org/documentation/manuals/assuan/) over stdio. Lines like `SETDESC <text>`, `SETPROMPT <text>`, `GETPIN`, `BYE`. The pinentry replies `OK`, or for `GETPIN` returns `D <pin>` followed by `OK`.

This script handles the protocol in ~50 lines of bash and shells out to `osascript` on `GETPIN`.

```
gpg/ssh op
   -> gpg-agent
       -> spawns pinentry-applescript
           -> SETDESC "Please unlock the card..."
           -> GETPIN
               -> osascript display dialog (masked input)
               -> returns PIN to gpg-agent
```

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/tonisives/pinentry-applescript/main/pinentry-applescript \
  -o ~/.local/bin/pinentry-applescript
chmod +x ~/.local/bin/pinentry-applescript
```

Point `gpg-agent` at it. In `~/.gnupg/gpg-agent.conf`:

```
pinentry-program /Users/YOU/.local/bin/pinentry-applescript
```

Reload the agent:

```sh
gpgconf --kill gpg-agent && gpg-connect-agent /bye
```

Test:

```sh
echo test | gpg --clearsign
```

The AppleScript dialog should appear with a masked text field.

## Cache TTLs

Unrelated to this script but worth pairing with it - `gpg-agent`'s SSH cache TTLs default to 30 minutes / 2 hours and are separate from the GPG cache. Add to `~/.gnupg/gpg-agent.conf`:

```
default-cache-ttl 86400
max-cache-ttl 86400
default-cache-ttl-ssh 86400
max-cache-ttl-ssh 86400
```

## Debugging

The script logs to `/tmp/pinentry-applescript.log`. Each protocol line received from `gpg-agent` is recorded.

```sh
tail -f /tmp/pinentry-applescript.log
```

If the dialog doesn't appear, check that the script is executable and the path in `gpg-agent.conf` is absolute.

## Limitations

- Touch policy on YubiKey-backed keys is independent of the pinentry. If `ykman openpgp keys info` shows `Touch policy: On`, you'll still get a touch prompt per use. `cached` makes it touch once per cache window.
- The dialog is modal but not pinned to a specific app. It activates System Events; on busy systems the focus jump can be noticeable.
- No Touch ID. Use [pinentry-touchid](https://github.com/jorgelbg/pinentry-touchid) if you want that flow.

## License

MIT
