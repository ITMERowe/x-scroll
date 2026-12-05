# X Scroll

Based on [x-scroll-mode](https://github.com/maiki74/x-scroll-mode) by maiki74 (MIT, see `LICENSE`).

X's mobile app has a full-screen video feed where you scroll down to the next video. X's website has the
same feed, but no way to open it from a timeline on desktop. X Scroll opens it.

- On x.com, put any video in a post in full screen: instead, that video opens in the feed, which fills the
  window. The video grows out of the timeline into the feed while the page dims, and carries on from the
  second it was at.
- In the feed, X's own controls work: scroll, its up/down arrows, the arrow keys, j / k or Page Up / Down move
  between videos, Space pauses. The likes / replies / reposts / views / bookmarks / share column beside the
  video is hidden and the video is bigger. Videos in the replies only play when you click them.
- Closing the feed (X's close button, Back or Esc) returns you to where you were in the timeline; the video
  shrinks back into its post and carries on from the feed's time. With reduced motion turned on in the
  system, it only fades.

It runs only on x.com and twitter.com, changes only the page's address and look, and sends nothing anywhere.
It relies on X's internal names, so an X update can break it.

## Install

### Zen Browser (Sine mod)

Needs [Sine](https://github.com/CosmoCreeper/Sine) with unsafe JavaScript allowed. In Sine, add the mod by
this repository's link: `https://github.com/ITMERowe/x-scroll`.

### Any browser (userscript)

Install a userscript manager ([Violentmonkey](https://violentmonkey.github.io) or
[Tampermonkey](https://www.tampermonkey.net)), then open
[`x-scroll.user.js`](https://raw.githubusercontent.com/ITMERowe/x-scroll/main/x-scroll.user.js) and confirm
the install. The script must run in the page itself (`@grant none`, `@inject-into page`).

Tested in Zen only so far. In Firefox, x.com's content rules may stop a userscript manager from running a
script inside the page; on Firefox-based browsers the Zen/Sine mod avoids that.

## Files

- `x-scroll.user.js`: all of it; the userscript, and what the Zen mod runs.
- `x-scroll.uc.mjs`, `XScroll.sys.mjs`, `theme.json`: the Zen mod, which runs `x-scroll.user.js` in x.com
  pages without a userscript manager.
