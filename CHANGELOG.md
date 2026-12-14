# Changelog

## [0.5.0](https://github.com/jakeryderv/talkviz/compare/v0.4.0...v0.5.0) (2026-12-14)


### Features

* make replies conversational and move data caveats to a note under the chart ([#37](https://github.com/jakeryderv/talkviz/issues/37)) ([a18b03c](https://github.com/jakeryderv/talkviz/commit/a18b03c3573b456227fcb9c154b113c3cf6f13b2))
* more suggested questions in a new chat, with a shuffle button ([#40](https://github.com/jakeryderv/talkviz/issues/40)) ([4273577](https://github.com/jakeryderv/talkviz/commit/42735773543eafe6c70832f0793f7cfd3a2a43ce))

## [0.4.0](https://github.com/jakeryderv/talkviz/compare/v0.3.0...v0.4.0) (2026-11-21)


### Features

* filtering a sub-chart makes a sibling with both filters ([#35](https://github.com/jakeryderv/talkviz/issues/35)) ([fb92ecf](https://github.com/jakeryderv/talkviz/commit/fb92ecf78366b33fb579342a4577f07696d396b8))
* undo a change to a chart, by voice or from a versions menu ([#34](https://github.com/jakeryderv/talkviz/issues/34)) ([10c9130](https://github.com/jakeryderv/talkviz/commit/10c9130712deb54963d8032f6806b3fd7efaaa1a))


### Bug Fixes

* follow-ups mean the chart on screen, the router sees series names, and connections are closed ([#32](https://github.com/jakeryderv/talkviz/issues/32)) ([fed18a4](https://github.com/jakeryderv/talkviz/commit/fed18a428dc2f1639c614d588409a9eb04dd326f))
* say each caveat once, and give the reply model computed facts ([#31](https://github.com/jakeryderv/talkviz/issues/31)) ([8fe777c](https://github.com/jakeryderv/talkviz/commit/8fe777c89971c4f656fed9b4ab62f3a586cdbe89))

## [0.3.0](https://github.com/jakeryderv/talkviz/compare/v0.2.0...v0.3.0) (2026-11-19)


### Features

* charts fill their pane, with collapsible side columns and a resizable conversation ([#28](https://github.com/jakeryderv/talkviz/issues/28)) ([f646493](https://github.com/jakeryderv/talkviz/commit/f646493d4b31b18e488a3a92c5ce2828238f0068))
* per-chat settings for models, reasoning effort, and the fast path ([#25](https://github.com/jakeryderv/talkviz/issues/25)) ([ebecd58](https://github.com/jakeryderv/talkviz/commit/ebecd583038ae8891c49062b73d87f3bf2fab565))
* restyle form controls, add hover labels, and make small text readable ([#29](https://github.com/jakeryderv/talkviz/issues/29)) ([b0d5ad6](https://github.com/jakeryderv/talkviz/commit/b0d5ad6fc32b63f095fcb2b8f74d70c95ba6e884))
* staged progress, chats grouped by day with search, and chart icons ([#30](https://github.com/jakeryderv/talkviz/issues/30)) ([4938518](https://github.com/jakeryderv/talkviz/commit/4938518519c810fe1d6ac2afca1b5f4e27c17565))
* voice mode with hold-to-talk, a live waveform, and spoken replies ([#26](https://github.com/jakeryderv/talkviz/issues/26)) ([a068ff4](https://github.com/jakeryderv/talkviz/commit/a068ff40cf983ac7b49bd78d99591fb763014f8d))

## [0.2.0](https://github.com/jakeryderv/talkviz/compare/v0.1.0...v0.2.0) (2026-11-19)


### Features

* add web app with chats, live charts, and a conversation feed ([#5](https://github.com/jakeryderv/talkviz/issues/5)) ([f71e718](https://github.com/jakeryderv/talkviz/commit/f71e7187c87f4e5b85cdf14f24a46415d0e16c39))
* answer questions about a chart in words from its data ([#16](https://github.com/jakeryderv/talkviz/issues/16)) ([e00b176](https://github.com/jakeryderv/talkviz/commit/e00b176606204c11f5297ab5a16ce2df4d9e9ba2))
* draw charts with Plotly, with switchable views and downloads ([#8](https://github.com/jakeryderv/talkviz/issues/8)) ([e9a5551](https://github.com/jakeryderv/talkviz/commit/e9a55510227b89afb444ea09248f2cb8b1d45492))
* filters make lettered sub-charts instead of rewriting the chart ([#15](https://github.com/jakeryderv/talkviz/issues/15)) ([44b0210](https://github.com/jakeryderv/talkviz/commit/44b0210af9feae9b6ecbc1d21ec50bcc31199678))
* handle redraw and show-again requests without a language model ([#9](https://github.com/jakeryderv/talkviz/issues/9)) ([10667b5](https://github.com/jakeryderv/talkviz/commit/10667b575ed573d0d54b3819cef64e545df7675b))
* show up to four charts side by side ([#12](https://github.com/jakeryderv/talkviz/issues/12)) ([57c91e9](https://github.com/jakeryderv/talkviz/commit/57c91e9be4e262a0325d0da01d40f79ba058cf3a))
* zoom, hide series, and reset by voice without changing the data ([#14](https://github.com/jakeryderv/talkviz/issues/14)) ([94195ba](https://github.com/jakeryderv/talkviz/commit/94195bafad86acfcf5ef3c90872f85f685c82a21))


### Bug Fixes

* accept decades in replies and say why a reply is unverified ([#13](https://github.com/jakeryderv/talkviz/issues/13)) ([a7dd646](https://github.com/jakeryderv/talkviz/commit/a7dd646bf9072fd7c057004edef06e33f0f663ef))


### Performance Improvements

* default to a fast planner and a separate reply model ([#7](https://github.com/jakeryderv/talkviz/issues/7)) ([b9bf3f3](https://github.com/jakeryderv/talkviz/commit/b9bf3f3159442ecbeb981b374e843d0c1c01d210))

## 0.1.0 (2026-11-19)


### Features

* add query engine, command line, and release automation ([#1](https://github.com/jakeryderv/talkviz/issues/1)) ([713e928](https://github.com/jakeryderv/talkviz/commit/713e92849fe155d8899b7eba9d658bbcc7fb0876))
