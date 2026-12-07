> Maintained in [chirag127/tiktok-india-unlock-userscript](https://github.com/chirag127/tiktok-india-unlock-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-india-unlock-userscript/main/tiktok-india-unlock.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok India Unlock

Hands a TikTok link to a working mirror when tiktok.com is blocked or region-gated, with an editable mirror list.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/tiktok-india-unlock-userscript/main/tiktok-india-unlock.user.js
```

## Usage

- Press the globe chip, press Alt+U, or use the manager menu entry "Open through a mirror".
- Click Open on a mirror row to open the current video or profile there.
- Or paste a TikTok link in the panel and press Enter. It opens in the first mirror.
- Mirrors are templates with `{id}` and `{user}`. Add one with "+ add mirror".

It runs on www.tiktok.com, www.tiktokv.com, urlebird.com, tikwm.com and ssstik.io.

## Configuration

The mirror list is stored with `GM_setValue("mirrors")`. Defaults: urlebird (video), tikwm, ssstik, urlebird (profile).

## Run and test

No build and no dependencies. Syntax check:

```
node --check tiktok-india-unlock.user.js
```

This checks syntax only, not live-site behavior.

## Project layout

- `tiktok-india-unlock.user.js` - the userscript (the product).
- `tiktok-india-unlock-userscript.user.js` - identical copy of the same file.
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.
- `LICENSE` - MIT license.

## Limits

- A userscript cannot run on a domain that never loads, so this is a handoff, not a tunnel
- Mirrors die often, edit the list
- No login on mirrors

## Risk

Gray: third-party mirrors, same content.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).
