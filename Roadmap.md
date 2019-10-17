This is a living document that outlines the team's high-level priorities for 2019. The purpose of this document is to let the community know where xterm.js is going and to help the team focus on the priorities.

## Improving the API

- [x] Finalize and ship the new Addons API [#1128](https://github.com/xtermjs/xterm.js/issues/1128)
- [ ] New APIs
  - ~~Renderer (for WebGL renderer addon)~~ We decided against this because the xterm.js team would likely be the only consumers
  - [ ] Buffer access (for search addon) [#2075](https://github.com/xtermjs/xterm.js/issues/2075)

## Building the fastest JS terminal

- [x] Finishing off improvements to the buffer [#1920](https://github.com/xtermjs/xterm.js/issues/1920)
- [x] Introduce a WebGL renderer addon [#1790](https://github.com/xtermjs/xterm.js/pull/1790)

## Providing a rich feature set

- [ ] Add the ability to decorate ranges of text [#1852](https://github.com/xtermjs/xterm.js/issues/1852)
- [ ] Provide different unicode definitions as addons [#1709](https://github.com/xtermjs/xterm.js/issues/1709)
- [x] Support true color [#484](https://github.com/xtermjs/xterm.js/issues/484)

## Lowering the maintenance burden

- [x] Automate the release process [#1921](https://github.com/xtermjs/xterm.js/issues/1921)
- [ ] Improve code separation with new layering model [#1507](https://github.com/xtermjs/xterm.js/issues/1507)
- [ ] Enable TypeScript's strict mode across the whole codebase [#1507](https://github.com/xtermjs/xterm.js/issues/1507)
