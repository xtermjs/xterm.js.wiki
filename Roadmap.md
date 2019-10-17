This is a living document that outlines the team's high-level priorities for 2019. The purpose of this document is to let the community know where xterm.js is going and to help the team focus on the priorities.

## Improving the API

- [x] Finalize and ship the new Addons API https://github.com/xtermjs/xterm.js/issues/1128
- [ ] New APIs
  - ~~Renderer (for WebGL renderer addon)~~ We decided against this because the xterm.js team would likely be the only consumers
  - [ ] Buffer access (for search addon)
    - Update this is partially done, see https://github.com/xtermjs/xterm.js/pull/2369
  - [ ] Unicode provider (for unicode addons)

## Building the fastest JS terminal

- [x] Finishing off improvements to the buffer https://github.com/xtermjs/xterm.js/issues/1920
- [x] Introduce a WebGL renderer addon https://github.com/xtermjs/xterm.js/pull/1790

## Providing a rich feature set

- [ ] Add the ability to decorate ranges of text https://github.com/xtermjs/xterm.js/issues/1852
- [ ] Provide different unicode definitions as addons https://github.com/xtermjs/xterm.js/issues/1709
- [x] Support true color https://github.com/xtermjs/xterm.js/issues/484

## Lowering the maintenance burden

- [x] Automate the release process https://github.com/xtermjs/xterm.js/issues/1921
- [ ] Improve code separation with new layering model https://github.com/xtermjs/xterm.js/issues/1507
- [ ] Enable TypeScript's strict mode across the whole codebase https://github.com/xtermjs/xterm.js/issues/1507
