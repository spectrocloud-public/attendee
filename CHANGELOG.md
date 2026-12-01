# Changelog

## [1.105.2-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.97.1-sp.1...v1.105.2-sp.1) (2026-12-01)


### Features

* Add case of host muting bot to room sync ([#1149](https://github.com/spectrocloud-public/attendee/issues/1149)) ([f80156f](https://github.com/spectrocloud-public/attendee/commit/f80156fb12f1b193c3a9e411bbc8fd274f6023d6))
* add support for async jobs for elevenlabs for grouped utterances ([8e4f3fc](https://github.com/spectrocloud-public/attendee/commit/8e4f3fce022edd79be015fd072e24030c30ea31d))
* Add thread_id and is_thread to Zoom web bot chat messages ([7d99505](https://github.com/spectrocloud-public/attendee/commit/7d995058c662d569fb689f2ceaa8de993961926d))
* Capture per participant video frames at a point in time over HTTP ([429b668](https://github.com/spectrocloud-public/attendee/commit/429b668d53d07828a29b47b3326aabd961db0eff)), closes [#1169](https://github.com/spectrocloud-public/attendee/issues/1169)
* Capture per participant video frames at a point in time over HTTP ([#1172](https://github.com/spectrocloud-public/attendee/issues/1172)) ([7cd3f10](https://github.com/spectrocloud-public/attendee/commit/7cd3f10dd3389782acd2799ff8b5a70ada71c6a3))
* Clear the image of a scheduled bot ([#1173](https://github.com/spectrocloud-public/attendee/issues/1173)) ([801e941](https://github.com/spectrocloud-public/attendee/commit/801e9416ae72c19e0e9b4aeef53e61f3989a5d7c))
* Detect per-participant audio capture failures ([3649e5a](https://github.com/spectrocloud-public/attendee/commit/3649e5a097716d043dc7a61ca8eff0a42dbc2d13))
* Detect per-participant audio capture failures ([#1157](https://github.com/spectrocloud-public/attendee/issues/1157)) ([8211b63](https://github.com/spectrocloud-public/attendee/commit/8211b631bdde6dd518333acc3eb3c957871659e4))
* Eleven labs grouped utterances noah version ([#1154](https://github.com/spectrocloud-public/attendee/issues/1154)) ([382948d](https://github.com/spectrocloud-public/attendee/commit/382948dba05a235407f78203fef9e02228ad1452))
* React to chat messages from Zoom web SDK bots ([221cfe8](https://github.com/spectrocloud-public/attendee/commit/221cfe879703c40f35b5bc5ce6ae13b19984db42))
* React to chat messages from Zoom web SDK bots ([#1171](https://github.com/spectrocloud-public/attendee/issues/1171)) ([d386210](https://github.com/spectrocloud-public/attendee/commit/d38621041ef1b76975184f78bb09b604ccd3062f))
* Reply in chat threads from Zoom bots ([#1168](https://github.com/spectrocloud-public/attendee/issues/1168)) ([301c250](https://github.com/spectrocloud-public/attendee/commit/301c250f1cdd68c1fb1d371d461742947467bfc7))
* Reply in chat threads from Zoom web bots ([cb8dd12](https://github.com/spectrocloud-public/attendee/commit/cb8dd121072e581554dba20dd8d8b766338fc9b8))
* Upgrade to chrome 157 ([#1127](https://github.com/spectrocloud-public/attendee/issues/1127)) ([d786ef9](https://github.com/spectrocloud-public/attendee/commit/d786ef9113c1be36d20c6bfd4e662d76d3710736))


### Bug Fixes

* add allowlist for chat msg reactions ([dff8701](https://github.com/spectrocloud-public/attendee/commit/dff870168052ccfffd41929702137fe427f75f5d))
* Add allowlist for chat msg reactions ([#1175](https://github.com/spectrocloud-public/attendee/issues/1175)) ([3993694](https://github.com/spectrocloud-public/attendee/commit/3993694ae1ad5820b5db920ba2ffba1c7be6ea57))
* Add new case for teams sign in required ([1c77c5d](https://github.com/spectrocloud-public/attendee/commit/1c77c5dac506997d575298f169fc9e9b9104bffd))
* Add new case for teams sign in required ([#1163](https://github.com/spectrocloud-public/attendee/issues/1163)) ([7d7f051](https://github.com/spectrocloud-public/attendee/commit/7d7f0519955e24a392572bb9cd4f531e6f271567))
* Add TEAMS_ADMISSION_CONFIRMATION_SECONDS to confirm Teams admission ([#1180](https://github.com/spectrocloud-public/attendee/issues/1180)) ([ced7387](https://github.com/spectrocloud-public/attendee/commit/ced7387e881c4d976aca2a7e39f5f6f8a34868f0))
* Add verification and retries for teams closed caption enablement ([#1150](https://github.com/spectrocloud-public/attendee/issues/1150)) ([8e69462](https://github.com/spectrocloud-public/attendee/commit/8e69462e54745d47117631513d3a2a14c25cede0))
* address PR review — trim docs, add IN_PROGRESS state, enforce one-at-a-time via DB ([2effc3e](https://github.com/spectrocloud-public/attendee/commit/2effc3efab8c9226662bafba9f2d43d079f3f010))
* Capture per-participant webcam video from Zoom web active speaker stream ([7230464](https://github.com/spectrocloud-public/attendee/commit/72304648dac2601f4d7cc1bb1981f4f394ded2ab))
* Capture per-participant webcam video from Zoom web active speaker stream ([#1174](https://github.com/spectrocloud-public/attendee/issues/1174)) ([6a6c063](https://github.com/spectrocloud-public/attendee/commit/6a6c06301d616387d2583eb1e38173b96e818be8))
* directly set cookie for signed in google meet bots ([12a7f6a](https://github.com/spectrocloud-public/attendee/commit/12a7f6af639a66b1fd39bb5e84024a5be3c096e3))
* directly set cookie for signed in google meet bots ([#1183](https://github.com/spectrocloud-public/attendee/issues/1183)) ([82203d3](https://github.com/spectrocloud-public/attendee/commit/82203d3f57c298ee56fbc54a458453fa2215bf5a))
* Do case insensitive lookup for call id header in ms teams ([#1160](https://github.com/spectrocloud-public/attendee/issues/1160)) ([b2637a5](https://github.com/spectrocloud-public/attendee/commit/b2637a5186f075260cc12eddb47094575fd1af76))
* Do not throw UiWaitingRoomTransitionFailedException if call state shows we were in the lobby ([ece50bd](https://github.com/spectrocloud-public/attendee/commit/ece50bdbb4ffc9c6d81c0a4f684425edc1244cd8))
* Do not throw UiWaitingRoomTransitionFailedException if call state shows we were in the lobby ([#1164](https://github.com/spectrocloud-public/attendee/issues/1164)) ([2e1e367](https://github.com/spectrocloud-public/attendee/commit/2e1e367af7b784e23dcef2ff420ac029ca2c27aa))
* Don't crash calendar sync error handling on timeouts or non-JSON error bodies ([e9201a8](https://github.com/spectrocloud-public/attendee/commit/e9201a8ae571221e3eafd98eb63584084c627fab))
* drop exists() gate, loop all ENQUEUED requests, fix log message, add tests ([af0b1af](https://github.com/spectrocloud-public/attendee/commit/af0b1af3a0cd906c8acf4515648ceafa4d999d73))
* Enable software WebGL for Zoom web gallery view ([7714c55](https://github.com/spectrocloud-public/attendee/commit/7714c55a099b3f02f6aa45a7df8051a5e1ecf04e))
* improve check for whether incoming video is disabled ([54accf0](https://github.com/spectrocloud-public/attendee/commit/54accf049938ba7d59f69932fb98d3b3f197dcbe))
* Improve check for whether incoming video was disabled gmeet ([#1161](https://github.com/spectrocloud-public/attendee/issues/1161)) ([e7a0b82](https://github.com/spectrocloud-public/attendee/commit/e7a0b829867b6f6413a0118878a81ddb327b7681))
* Make a few changes for per participant video snapshot ([#1177](https://github.com/spectrocloud-public/attendee/issues/1177)) ([f442439](https://github.com/spectrocloud-public/attendee/commit/f442439c7ef0da97e8933a5798ade8bc07c95575))
* Make calendar sync error handling and retries hold up during provider outages ([#1159](https://github.com/spectrocloud-public/attendee/issues/1159)) ([1f03acf](https://github.com/spectrocloud-public/attendee/commit/1f03acfe53a5e4d14bb3e041cd6d4f491bb655db))
* Mark Zoom web SDK chat messages sent privately to the bot as to_bot ([#1170](https://github.com/spectrocloud-public/attendee/issues/1170)) ([e0f9339](https://github.com/spectrocloud-public/attendee/commit/e0f9339cce05c59228e0880ae7da38f3047f9106))
* pin sentry-sdk below 3 so init_sentry does not crash ([ba0644a](https://github.com/spectrocloud-public/attendee/commit/ba0644a88600dbb1134cbd8da95ad9fbec3a1cd0))
* Pin sentry-sdk to 2.x.x ([#1162](https://github.com/spectrocloud-public/attendee/issues/1162)) ([d65673d](https://github.com/spectrocloud-public/attendee/commit/d65673d773469ff2e70ce8655d19752f8a7f7597))
* remove is_single_emoji import and tests after validation was dropped ([fd62a7a](https://github.com/spectrocloud-public/attendee/commit/fd62a7a3074bbe9e4bcf760f98556d05b16fc6d4))
* renumber migration to 0101 to avoid conflict with 0100_botchatmessagereactionrequest ([6395d46](https://github.com/spectrocloud-public/attendee/commit/6395d46c418bc4a8c0f6d65c72361bfa2d08c47b))
* rule out cases where network call says bot requested it mute itself ([f3814de](https://github.com/spectrocloud-public/attendee/commit/f3814de0109fcdc1b3cdd4d18c72de396bec4038))
* rule out cases where network call says bot requested it mute itself ([#1158](https://github.com/spectrocloud-public/attendee/issues/1158)) ([3b4fe69](https://github.com/spectrocloud-public/attendee/commit/3b4fe69ebb93b1f81f75ff4b749ea81d0fba787d))
* simplify emoji validation and remove extra webhook docs ([fa1d31f](https://github.com/spectrocloud-public/attendee/commit/fa1d31fba36ddd1495dd70aa3bb3b56c850cc3e9))
* sync upstream main into spectrocloud ([#33](https://github.com/spectrocloud-public/attendee/issues/33)) ([583bf25](https://github.com/spectrocloud-public/attendee/commit/583bf2544c31c145eb81d065e28bca722012c149))
* teams homoglyphiziation ([f8fb1c0](https://github.com/spectrocloud-public/attendee/commit/f8fb1c0d673b27216831cf93a22d867296cbb86f))
* transition through IN_PROGRESS in test helper before calling set_request_fulfilled ([f02fc41](https://github.com/spectrocloud-public/attendee/commit/f02fc412c5b385a19246bb2a6e820bf4de83a07c))
* Tweak teams homoglyphicization ([#1165](https://github.com/spectrocloud-public/attendee/issues/1165)) ([834e5de](https://github.com/spectrocloud-public/attendee/commit/834e5de4f189d8f3a8669235f09f27b8f0886be5))
* use PER_PARTICIPANT_VIDEO_RESOLUTION_CHOICES in WEBSOCKET_SETTINGS_SCHEMA ([fa6e882](https://github.com/spectrocloud-public/attendee/commit/fa6e882225a026c46709ec88464e057f791e85b6))
* Use WebRTC video mode for Zoom web gallery view instead of SwiftShader ([f9ca1a4](https://github.com/spectrocloud-public/attendee/commit/f9ca1a4939bcbdf6851de39f66f9aba6da8173a0))

## [1.97.1-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.97.1...v1.97.1-sp.1) (2026-11-19)


### Bug Fixes

* sync upstream main into spectrocloud ([#31](https://github.com/spectrocloud-public/attendee/issues/31)) ([5eaa6db](https://github.com/spectrocloud-public/attendee/commit/5eaa6db6b6f09a26aa0d2b2566bb373afff8dcc4))

## [1.91.0-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.89.3-sp.1...v1.91.0-sp.1) (2026-11-10)


### Features

* Add ability to disable transcription ([#932](https://github.com/spectrocloud-public/attendee/issues/932)) ([653a3bd](https://github.com/spectrocloud-public/attendee/commit/653a3bd81bb93bc5527c3ec121beaf2fe9f5b9c4))
* start silence detection on participant join and warn before silence auto-leave ([46b20a2](https://github.com/spectrocloud-public/attendee/commit/46b20a2b62e34ffe47aac0ea36de7ecc645b5b5b))
* start silence detection on participant join and warn before silence auto-leave ([#1121](https://github.com/spectrocloud-public/attendee/issues/1121)) ([7c29d33](https://github.com/spectrocloud-public/attendee/commit/7c29d33244760ff76869fa152378acca2464efa1))


### Bug Fixes

* add alternate label for gmeet chat msg panel open ([f52da79](https://github.com/spectrocloud-public/attendee/commit/f52da791c4ceaab9fbb1f23b7d10041ce8c22713))
* add alternate label for gmeet chat msg panel open ([#1116](https://github.com/spectrocloud-public/attendee/issues/1116)) ([5c65f7d](https://github.com/spectrocloud-public/attendee/commit/5c65f7d1c0405c711eeacf704552edfba0d2b103))
* Reduce cpu usage for room sync audio ([#1115](https://github.com/spectrocloud-public/attendee/issues/1115)) ([d099ca4](https://github.com/spectrocloud-public/attendee/commit/d099ca431576be986802a7af31751cdd96a86593))
* sync upstream main into spectrocloud ([#29](https://github.com/spectrocloud-public/attendee/issues/29)) ([5cf5df9](https://github.com/spectrocloud-public/attendee/commit/5cf5df952c01018acc62609004dae83d2a1aa7fd))
* **teams:** don't treat lobby participants as speaking ([5e1d5d5](https://github.com/spectrocloud-public/attendee/commit/5e1d5d559e64629ead28e5f706fad0dc0a64face))
* **teams:** don't treat lobby participants as speaking ([#1119](https://github.com/spectrocloud-public/attendee/issues/1119)) ([d941947](https://github.com/spectrocloud-public/attendee/commit/d941947b10862f2bed5dafb9eb467a8dd32712af))


### Documentation

* list auto_leave_silence_pending in bot_logs.update entry types ([bb04f87](https://github.com/spectrocloud-public/attendee/commit/bb04f87bc419c5ecdc9804a72150047643cfdbb1))

## [1.89.3-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.88.0-sp.1...v1.89.3-sp.1) (2026-11-05)


### Features

* add Webex bot support ([#1076](https://github.com/spectrocloud-public/attendee/issues/1076)) ([bb77dec](https://github.com/spectrocloud-public/attendee/commit/bb77dec54ef212544cefa52073d5bc219f7a7f66))


### Bug Fixes

* Drop recurring series masters fetched by id in Google Calendar sync ([0c91049](https://github.com/spectrocloud-public/attendee/commit/0c91049199b349bfdf3d34e186caefc3f49db9e8))
* Drop recurring series masters fetched by id in Google Calendar sync ([#1113](https://github.com/spectrocloud-public/attendee/issues/1113)) ([d18b3de](https://github.com/spectrocloud-public/attendee/commit/d18b3dede1992723cd95f9410818cb606829f04a))
* Handle some edge cases for livekit room sync ([#1110](https://github.com/spectrocloud-public/attendee/issues/1110)) ([eaacec1](https://github.com/spectrocloud-public/attendee/commit/eaacec16f2939b595f196b3957a717bbb0ed23e9))
* Small changes to webex bot ([#1109](https://github.com/spectrocloud-public/attendee/issues/1109)) ([a013cf0](https://github.com/spectrocloud-public/attendee/commit/a013cf0b6227ff7b8a91131a1ccacfc94b079451))
* sync upstream main into spectrocloud ([#27](https://github.com/spectrocloud-public/attendee/issues/27)) ([a0f3919](https://github.com/spectrocloud-public/attendee/commit/a0f3919523b137427e4210f7416d13c4317baf83))

## [1.88.0-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.88.0...v1.88.0-sp.1) (2026-10-29)


### Bug Fixes

* sync upstream main into spectrocloud ([#24](https://github.com/spectrocloud-public/attendee/issues/24)) ([9d0cc6e](https://github.com/spectrocloud-public/attendee/commit/9d0cc6e5b7ae7e88d34c8a7782e84bc03ceda785))

## [1.86.1-sp.2](https://github.com/spectrocloud-public/attendee/compare/v1.86.1-sp.1...v1.86.1-sp.2) (2026-10-29)


### Features

* add start_time_lt and attendee_email filters to calendar_events ([9ea38c9](https://github.com/spectrocloud-public/attendee/commit/9ea38c9e0f7b9099d149387f88e3aad7c1bc83c1))


### Bug Fixes

* add start_time_lt and attendee_email filters to calendar_events ([#22](https://github.com/spectrocloud-public/attendee/issues/22)) ([bac7c0d](https://github.com/spectrocloud-public/attendee/commit/bac7c0d47092c5f4ee66d8a294b974ebbaf48d0f))

## [1.86.1-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.82.3-sp.1...v1.86.1-sp.1) (2026-10-27)


### Features

* add gladia model, custom vocabulary and custom spelling settings ([985b1ac](https://github.com/spectrocloud-public/attendee/commit/985b1ac80bd7631a49841371a0b2be4a88328ea3))
* assemblyai multi-language support ([#1072](https://github.com/spectrocloud-public/attendee/issues/1072)) ([183bf35](https://github.com/spectrocloud-public/attendee/commit/183bf35b88f77a9e6b35977a010ab5a188ca8c8b))
* Gladia language config ([#1096](https://github.com/spectrocloud-public/attendee/issues/1096)) ([9ca1e16](https://github.com/spectrocloud-public/attendee/commit/9ca1e1696b97c17fb5c82183fc99c1c5076c464c))
* Gladia vocabulary spelling model ([#1097](https://github.com/spectrocloud-public/attendee/issues/1097)) ([5acfb99](https://github.com/spectrocloud-public/attendee/commit/5acfb995494dc03f15a4bf9ca39aca73cb716b64))
* screenshare ([#699](https://github.com/spectrocloud-public/attendee/issues/699)) ([57dd873](https://github.com/spectrocloud-public/attendee/commit/57dd87368c71923aabf455757f350029d0ff6cd2))
* send gladia language settings as language_config and store the detected language ([3d0b00a](https://github.com/spectrocloud-public/attendee/commit/3d0b00a1a553eb02c62eecf0e50b93c210d6cb1d))


### Bug Fixes

* accept RTMS websocket messages over 1 MiB ([6626809](https://github.com/spectrocloud-public/attendee/commit/66268093642fda8a4cdcdf574087a7fab0ec12b5))
* accept RTMS websocket messages over 1 MiB ([#1085](https://github.com/spectrocloud-public/attendee/issues/1085)) ([e60de7b](https://github.com/spectrocloud-public/attendee/commit/e60de7bc2ab6d1bd3ac7f88cc7243a7d3e208e43))
* add additional entries to google domain allowlist ([#1068](https://github.com/spectrocloud-public/attendee/issues/1068)) ([a47e084](https://github.com/spectrocloud-public/attendee/commit/a47e0841f4dbd9c017c33b913f77b02d63b59297))
* bump certifi ([#1103](https://github.com/spectrocloud-public/attendee/issues/1103)) ([b62cce3](https://github.com/spectrocloud-public/attendee/commit/b62cce3b46859bebfc41d9f7027afd61c4660e4c))
* fix env var name OTKA_DOMAIN -&gt; OKTA_BOT_LOGIN_DOMAIN ([#1083](https://github.com/spectrocloud-public/attendee/issues/1083)) ([cddeef2](https://github.com/spectrocloud-public/attendee/commit/cddeef207bccdb00d0a001926a8ca267e1e85ca1))
* Handle captions and translation variant for gmeet ([#1089](https://github.com/spectrocloud-public/attendee/issues/1089)) ([2a519be](https://github.com/spectrocloud-public/attendee/commit/2a519bebc379e431054ec0fc699ac58b5ecfb46b))
* keep the meeting code for meet.google.com/meet/&lt;code&gt; links ([c8dae2d](https://github.com/spectrocloud-public/attendee/commit/c8dae2d5bd544923b3139252baad60f3905ba3a2))
* keep the meeting code for meet.google.com/meet/&lt;code&gt; links ([#1094](https://github.com/spectrocloud-public/attendee/issues/1094)) ([a8ca651](https://github.com/spectrocloud-public/attendee/commit/a8ca651b0d2f6555e3d5776281d5977abf45c58a))
* let the OS assign the websocket server port ([#1084](https://github.com/spectrocloud-public/attendee/issues/1084)) ([292f318](https://github.com/spectrocloud-public/attendee/commit/292f318fe4d0dcb3ffed0888ca2ca238894f1a38))
* Look for disabled incoming video confirmation earlier in the join ([#1066](https://github.com/spectrocloud-public/attendee/issues/1066)) ([4246315](https://github.com/spectrocloud-public/attendee/commit/42463152f82d0c828697c13ff58acba2abb00359))
* Look for meeting not found in name input step gmeet ([#1065](https://github.com/spectrocloud-public/attendee/issues/1065)) ([3cbeb69](https://github.com/spectrocloud-public/attendee/commit/3cbeb69fb838bbcb9ef6915f4c1e04b5a1c08e2c))
* lower send rate for mixed audio via rtms ([#1060](https://github.com/spectrocloud-public/attendee/issues/1060)) ([ce53d04](https://github.com/spectrocloud-public/attendee/commit/ce53d04ebe736bbcc57690c8355e61dbf30478ba))
* remove parens from teams bot names ([#1090](https://github.com/spectrocloud-public/attendee/issues/1090)) ([94976b9](https://github.com/spectrocloud-public/attendee/commit/94976b9dca695a0dae82d8d2a79b53d24052fe42))
* report the waiting room for web bots ([#990](https://github.com/spectrocloud-public/attendee/issues/990)) ([6e8ad6f](https://github.com/spectrocloud-public/attendee/commit/6e8ad6fed79879a990ec1a1e2c7a724ab1bd5505))
* request RTMS audio and chat with a media type Zoom accepts ([f363c2c](https://github.com/spectrocloud-public/attendee/commit/f363c2c31e902cabd72cad72e4ce9fb6c0176bcc))
* RTMS media type handshake and utterance splitting at pauses ([#1059](https://github.com/spectrocloud-public/attendee/issues/1059)) ([f246561](https://github.com/spectrocloud-public/attendee/commit/f2465610430261699628b47c9510a3a40f8f2fe9))
* split per-participant utterances at real pauses ([c59cabf](https://github.com/spectrocloud-public/attendee/commit/c59cabf9100a75d2952a32243ba3555199488004))
* sync upstream main into spectrocloud ([#18](https://github.com/spectrocloud-public/attendee/issues/18)) ([14791db](https://github.com/spectrocloud-public/attendee/commit/14791db402d999ce18ec943c6ef3764061bb0eb0))
* When deleting audio chunks in bulk, do not load the audio blob data into memory ([#1086](https://github.com/spectrocloud-public/attendee/issues/1086)) ([b89e8cc](https://github.com/spectrocloud-public/attendee/commit/b89e8cc6373a2b615e88de1861f6029f640de0a5))


### Documentation

* remove ambiguity in voice agent docs around simultaneous screenshare and webcam ([#1087](https://github.com/spectrocloud-public/attendee/issues/1087)) ([bda8ce4](https://github.com/spectrocloud-public/attendee/commit/bda8ce438b0980b454805a87d647bb949db47a13))

## [1.82.3-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.81.1-sp.2...v1.82.3-sp.1) (2026-10-05)


### Bug Fixes

* Add robustness for concurrent credit transactions ([#1056](https://github.com/spectrocloud-public/attendee/issues/1056)) ([d9c4773](https://github.com/spectrocloud-public/attendee/commit/d9c47735b7cce6f2b8c63fc9601ec7982a122979))
* sync upstream main into spectrocloud ([de7f8e5](https://github.com/spectrocloud-public/attendee/commit/de7f8e5dc1a3a4218cb6955bcd8c5395ba08e3a8))

## [1.81.1-sp.2](https://github.com/spectrocloud-public/attendee/compare/v1.81.1-sp.1...v1.81.1-sp.2) (2026-10-03)


### Bug Fixes

* prefix tricorder redis data ([a66f5ec](https://github.com/spectrocloud-public/attendee/commit/a66f5ec80e3f1370930793283eaefbf5b03114db))
* prefix tricorder redis data ([a66f5ec](https://github.com/spectrocloud-public/attendee/commit/a66f5ec80e3f1370930793283eaefbf5b03114db))
* prefix tricorder redis data ([32ddcfa](https://github.com/spectrocloud-public/attendee/commit/32ddcfabc4e694e839f3d1f12283820af12dc6d2))

## [1.81.1-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.80.0-sp.1...v1.81.1-sp.1) (2026-09-29)


### Bug Fixes

* sync main into spectrocloud ([#8](https://github.com/spectrocloud-public/attendee/issues/8)) ([dc77ee7](https://github.com/spectrocloud-public/attendee/commit/dc77ee73755951a3be7efbde9f2b4253eb57ef0c))

## [1.80.0-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.79.4-sp.2...v1.80.0-sp.1) (2026-09-29)


### Bug Fixes

* updated fork ([#5](https://github.com/spectrocloud-public/attendee/issues/5)) ([6761154](https://github.com/spectrocloud-public/attendee/commit/67611542e435a13373de6bec4cde5a7631f77a9a))

## [1.79.4-sp.2](https://github.com/spectrocloud-public/attendee/compare/v1.79.4-sp.1...v1.79.4-sp.2) (2026-09-28)


### Bug Fixes

* add release CI/CD ([#3](https://github.com/spectrocloud-public/attendee/issues/3)) ([20d97e9](https://github.com/spectrocloud-public/attendee/commit/20d97e9cd148da8270b504d83632c42255d04e94))

## [1.79.4-sp.1](https://github.com/spectrocloud-public/attendee/compare/v1.79.4...v1.79.4-sp.1) (2026-09-25)


### Bug Fixes

* add release CI/CD ([2c2481d](https://github.com/spectrocloud-public/attendee/commit/2c2481dd411906b56c5de9f322f6043e10cfd099))
