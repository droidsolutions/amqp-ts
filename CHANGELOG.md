## [4.0.9](https://github.com/droidsolutions/amqp-ts/compare/v4.0.8...v4.0.9) (2026-12-15)

### Bug Fixes

* **deps:** require amqplib 2.4.4 or newer ([4bf8bdf](https://github.com/droidsolutions/amqp-ts/commit/4bf8bdf4ef260db78d903437ea648a74f8143485))

## [4.0.8](https://github.com/droidsolutions/amqp-ts/compare/v4.0.7...v4.0.8) (2026-12-15)

### Bug Fixes

* **deps:** bump amqplib from 2.4.3 to 2.4.4 ([18f3eab](https://github.com/droidsolutions/amqp-ts/commit/18f3eab8bdf89eda90e98d9077bd3e16716bcbb2))

## [4.0.7](https://github.com/droidsolutions/amqp-ts/compare/v4.0.6...v4.0.7) (2026-12-07)

### Bug Fixes

* **deps:** bump amqplib from 2.4.2 to 2.4.3 ([538adff](https://github.com/droidsolutions/amqp-ts/commit/538adff9f99336e6a2a4f2a99ee9a67d0959dc3c))

## [4.0.6](https://github.com/droidsolutions/amqp-ts/compare/v4.0.5...v4.0.6) (2026-11-30)

### Bug Fixes

* **deps:** bump amqplib from 2.4.1 to 2.4.2 ([550bd25](https://github.com/droidsolutions/amqp-ts/commit/550bd25eb3d614f2e782ad1db91544ad3764b5fe))
* **deps:** require amqplib 2.4.2 or newer ([daad27a](https://github.com/droidsolutions/amqp-ts/commit/daad27aa55136430f11069fa1e48a0eef181befa))

## [4.0.5](https://github.com/droidsolutions/amqp-ts/compare/v4.0.4...v4.0.5) (2026-11-26)

### Bug Fixes

* **deps:** bump amqplib from 2.4.0 to 2.4.1 ([2cb2e1b](https://github.com/droidsolutions/amqp-ts/commit/2cb2e1b10344fa6cb3249720f85ec9342b6279f2))

## [4.0.4](https://github.com/droidsolutions/amqp-ts/compare/v4.0.3...v4.0.4) (2026-11-23)

### Bug Fixes

* **deps:** bump amqplib from 2.3.1 to 2.4.0 ([7eb17f6](https://github.com/droidsolutions/amqp-ts/commit/7eb17f69d90cb8832fd83ec2f4b7ff9c7b8926ab))
* **deps:** require amqplib 2.4.0 or newer ([8134c71](https://github.com/droidsolutions/amqp-ts/commit/8134c7114e60a980d8129a340bab8dbcdd5ed912))

## [4.0.3](https://github.com/droidsolutions/amqp-ts/compare/v4.0.2...v4.0.3) (2026-11-17)


### Bug Fixes

* declare an exclusive queue again that is still locked after a reconnect ([deb9aee](https://github.com/droidsolutions/amqp-ts/commit/deb9aeeb17e383e239ba8f965601d074a9e36ff4))

## [4.0.2](https://github.com/droidsolutions/amqp-ts/compare/v4.0.1...v4.0.2) (2026-11-12)


### Bug Fixes

* **deps:** bump amqplib from 2.2.1 to 2.3.1 ([d908ff9](https://github.com/droidsolutions/amqp-ts/commit/d908ff9643bad6a0a53c4edcd2c9d9ce907231f4))
* **deps:** require amqplib 2.3.1 for GHSA-37f9-7m79-6866 ([ad55fee](https://github.com/droidsolutions/amqp-ts/commit/ad55fee1d32360441cded833987754da81f79354))

## [4.0.1](https://github.com/droidsolutions/amqp-ts/compare/v4.0.0...v4.0.1) (2026-11-05)


### Bug Fixes

* **deps:** bump amqplib from 2.2.0 to 2.2.1 ([4d27f9a](https://github.com/droidsolutions/amqp-ts/commit/4d27f9a03f81909142aa5ab21019fb5cac96ffe9))

# [4.0.0](https://github.com/droidsolutions/amqp-ts/compare/v3.0.4...v4.0.0) (2026-10-27)


### Bug Fixes

* create every binding on a channel of its own ([bfc3e02](https://github.com/droidsolutions/amqp-ts/commit/bfc3e0289069720cda057d375576a571a1fd4d3e))
* delete a binding on its own channel, once, and settle it ([84a6a34](https://github.com/droidsolutions/amqp-ts/commit/84a6a346a018b96a6e2027ad7496d70992f76191))
* delete the configuration in phases ([c5003d6](https://github.com/droidsolutions/amqp-ts/commit/c5003d6e23600f7f629d4f90b4b5338af58db165))
* **deps:** update amqplib to 2.x ([c305f1b](https://github.com/droidsolutions/amqp-ts/commit/c305f1b12ecee63175f15d08fbab87d09120b11d))
* emit error_connection for every entity and consumer failure ([727075b](https://github.com/droidsolutions/amqp-ts/commit/727075b2b4f3921b1a207c73f8287ef2a2c333bc))
* isolate failing entities during recovery and settle pending work on close ([c59a521](https://github.com/droidsolutions/amqp-ts/commit/c59a52142b1660be6ea9b7196cd86e005b3c0ca7))
* keep a message sent while a cancelled consumer's channel closes ([09f10a8](https://github.com/droidsolutions/amqp-ts/commit/09f10a88a91ac7fdb7e3646d15ab5ed34cd0d8ea))
* keep a refused consumer rejected when its channel is repaired ([a85352f](https://github.com/droidsolutions/amqp-ts/commit/a85352f3c25829411fdc1b321dd59c5ac131c6cc))
* keep bindings whose re-bind fails until either end is declared again ([37048ab](https://github.com/droidsolutions/amqp-ts/commit/37048abede257105df3ce87558684b6e8330429d))
* keep cross-connection bindings on the source's own connection ([38ac06e](https://github.com/droidsolutions/amqp-ts/commit/38ac06e6508071644dd017a10b5e110daf139746))
* leave no orphaned consumer behind when stopping one ([bedd530](https://github.com/droidsolutions/amqp-ts/commit/bedd530c805d5c06412e3d6ce24849d16337777b))
* leave the newer binding alone when deleting a replaced one ([36c142e](https://github.com/droidsolutions/amqp-ts/commit/36c142e218c78a62834a8e67ceebefd98b7d2459))
* let a refused consumer be stopped, and its queue closed or deleted ([c747437](https://github.com/droidsolutions/amqp-ts/commit/c74743732e070c28bbfb360ea37d481f6ac46c08))
* make completeConfiguration reject while something failed ([aba41d2](https://github.com/droidsolutions/amqp-ts/commit/aba41d2fcc518d13873245d4418ba48d8ad37cd3))
* publish again a message sent while amqplib closes the connection ([9528534](https://github.com/droidsolutions/amqp-ts/commit/952853424a601d125803961ba8e31f46895909b0))
* report a consumer that the broker cancels in a loop ([fa572d2](https://github.com/droidsolutions/amqp-ts/commit/fa572d2c203bb22a296c0044f9f84b591c35f087))
* report consumers refused during recovery and isolate every event listener ([a93b78f](https://github.com/droidsolutions/amqp-ts/commit/a93b78f9823d144ac185746a31667eab2375008c))
* resolve unbind of a binding that does not exist ([b7c2a22](https://github.com/droidsolutions/amqp-ts/commit/b7c2a22cad83e98c6b36c9dcc8702f675f3e7965))
* restore bindings and broker-cancelled consumers without a reconnect ([f7b1b00](https://github.com/droidsolutions/amqp-ts/commit/f7b1b00415647cfe6f6a07672b88cadee3378ce7))
* stop registering a refused consumer again and again ([f9a18d0](https://github.com/droidsolutions/amqp-ts/commit/f9a18d0a80541445f8e0a352bdaba4aedf6ac4a1))


### Features

* remove rpc helpers and hide internals from typings ([6b1a9b4](https://github.com/droidsolutions/amqp-ts/commit/6b1a9b495e7f1c5215b2e46992eddc8b3ca50041))
* ship as ES module and require Node 22.13 ([9de4f0f](https://github.com/droidsolutions/amqp-ts/commit/9de4f0f3dc24d7816ea8c97ea91c554609362b40))
* use amqplib promise API and built-in connection recovery ([a380269](https://github.com/droidsolutions/amqp-ts/commit/a38026965c174d9cae27056808a7a3f5f177e047))


### BREAKING CHANGES

* Exchange.rpc and Queue.rpc were removed. Exchange.rpc only
resolved the first call with its reply and lost its reply consumer after a
reconnect. Send with replyTo/correlationId and consume the reply queue
instead (see README). Underscore-prefixed members are no longer part of the
published typings.
* the third Connection argument is now amqplib's
RecoveryOptions (initialDelay, maxDelay, factor, jitter, maxRetries,
initialMaxRetries, calculateDelay) instead of ReconnectStrategy.
ReconnectStrategy { retries: 0 } (retry forever) is the default
maxRetries: Infinity; { retries: n } becomes { maxRetries: n }. The fixed
interval is replaced by exponential backoff with jitter.
Connection.connection is no longer public; getConnection returns the
current amqplib ChannelModel. Connection.tryToConnect was removed.
* **deps:** amqplib 2 treats heartbeat: 0 as "disable heartbeats"
instead of "use the server's value". Omit the option to keep the old
behaviour. Full upstream changelog:
https://github.com/amqp-node/amqplib/blob/main/CHANGELOG.md
@types/amqplib is no longer needed, amqplib ships its own types.
* the package is ESM-only. CommonJS consumers can still
require() it on Node >= 22.13 (TypeScript: module node20/nodenext).
Deep imports into lib/ are no longer possible; import from the package root.
Node < 22.13 is no longer supported.

# [4.0.0-develop.1](https://github.com/droidsolutions/amqp-ts/compare/v3.0.4...v4.0.0-develop.1) (2026-10-19)


* feat!: remove rpc helpers and hide internals from typings ([6b1a9b4](https://github.com/droidsolutions/amqp-ts/commit/6b1a9b495e7f1c5215b2e46992eddc8b3ca50041))
* feat!: ship as ES module and require Node 22.13 ([9de4f0f](https://github.com/droidsolutions/amqp-ts/commit/9de4f0f3dc24d7816ea8c97ea91c554609362b40))
* feat!: use amqplib promise API and built-in connection recovery ([a380269](https://github.com/droidsolutions/amqp-ts/commit/a38026965c174d9cae27056808a7a3f5f177e047))
* fix(deps)!: update amqplib to 2.x ([c305f1b](https://github.com/droidsolutions/amqp-ts/commit/c305f1b12ecee63175f15d08fbab87d09120b11d))


### Bug Fixes

* create every binding on a channel of its own ([bfc3e02](https://github.com/droidsolutions/amqp-ts/commit/bfc3e0289069720cda057d375576a571a1fd4d3e))
* delete a binding on its own channel, once, and settle it ([84a6a34](https://github.com/droidsolutions/amqp-ts/commit/84a6a346a018b96a6e2027ad7496d70992f76191))
* delete the configuration in phases ([c5003d6](https://github.com/droidsolutions/amqp-ts/commit/c5003d6e23600f7f629d4f90b4b5338af58db165))
* emit error_connection for every entity and consumer failure ([727075b](https://github.com/droidsolutions/amqp-ts/commit/727075b2b4f3921b1a207c73f8287ef2a2c333bc))
* isolate failing entities during recovery and settle pending work on close ([c59a521](https://github.com/droidsolutions/amqp-ts/commit/c59a52142b1660be6ea9b7196cd86e005b3c0ca7))
* keep a message sent while a cancelled consumer's channel closes ([09f10a8](https://github.com/droidsolutions/amqp-ts/commit/09f10a88a91ac7fdb7e3646d15ab5ed34cd0d8ea))
* keep a refused consumer rejected when its channel is repaired ([a85352f](https://github.com/droidsolutions/amqp-ts/commit/a85352f3c25829411fdc1b321dd59c5ac131c6cc))
* keep bindings whose re-bind fails until either end is declared again ([37048ab](https://github.com/droidsolutions/amqp-ts/commit/37048abede257105df3ce87558684b6e8330429d))
* keep cross-connection bindings on the source's own connection ([38ac06e](https://github.com/droidsolutions/amqp-ts/commit/38ac06e6508071644dd017a10b5e110daf139746))
* leave no orphaned consumer behind when stopping one ([bedd530](https://github.com/droidsolutions/amqp-ts/commit/bedd530c805d5c06412e3d6ce24849d16337777b))
* leave the newer binding alone when deleting a replaced one ([36c142e](https://github.com/droidsolutions/amqp-ts/commit/36c142e218c78a62834a8e67ceebefd98b7d2459))
* let a refused consumer be stopped, and its queue closed or deleted ([c747437](https://github.com/droidsolutions/amqp-ts/commit/c74743732e070c28bbfb360ea37d481f6ac46c08))
* make completeConfiguration reject while something failed ([aba41d2](https://github.com/droidsolutions/amqp-ts/commit/aba41d2fcc518d13873245d4418ba48d8ad37cd3))
* publish again a message sent while amqplib closes the connection ([9528534](https://github.com/droidsolutions/amqp-ts/commit/952853424a601d125803961ba8e31f46895909b0))
* report a consumer that the broker cancels in a loop ([fa572d2](https://github.com/droidsolutions/amqp-ts/commit/fa572d2c203bb22a296c0044f9f84b591c35f087))
* report consumers refused during recovery and isolate every event listener ([a93b78f](https://github.com/droidsolutions/amqp-ts/commit/a93b78f9823d144ac185746a31667eab2375008c))
* resolve unbind of a binding that does not exist ([b7c2a22](https://github.com/droidsolutions/amqp-ts/commit/b7c2a22cad83e98c6b36c9dcc8702f675f3e7965))
* restore bindings and broker-cancelled consumers without a reconnect ([f7b1b00](https://github.com/droidsolutions/amqp-ts/commit/f7b1b00415647cfe6f6a07672b88cadee3378ce7))
* stop registering a refused consumer again and again ([f9a18d0](https://github.com/droidsolutions/amqp-ts/commit/f9a18d0a80541445f8e0a352bdaba4aedf6ac4a1))


### BREAKING CHANGES

* Exchange.rpc and Queue.rpc were removed. Exchange.rpc only
resolved the first call with its reply and lost its reply consumer after a
reconnect. Send with replyTo/correlationId and consume the reply queue
instead (see README). Underscore-prefixed members are no longer part of the
published typings.
* the third Connection argument is now amqplib's
RecoveryOptions (initialDelay, maxDelay, factor, jitter, maxRetries,
initialMaxRetries, calculateDelay) instead of ReconnectStrategy.
ReconnectStrategy { retries: 0 } (retry forever) is the default
maxRetries: Infinity; { retries: n } becomes { maxRetries: n }. The fixed
interval is replaced by exponential backoff with jitter.
Connection.connection is no longer public; getConnection returns the
current amqplib ChannelModel. Connection.tryToConnect was removed.
* amqplib 2 treats heartbeat: 0 as "disable heartbeats"
instead of "use the server's value". Omit the option to keep the old
behaviour. Full upstream changelog:
https://github.com/amqp-node/amqplib/blob/main/CHANGELOG.md
@types/amqplib is no longer needed, amqplib ships its own types.
* the package is ESM-only. CommonJS consumers can still
require() it on Node >= 22.13 (TypeScript: module node20/nodenext).
Deep imports into lib/ are no longer possible; import from the package root.
Node < 22.13 is no longer supported.

## [3.0.4](https://github.com/droidsolutions/amqp-ts/compare/v3.0.3...v3.0.4) (2026-06-23)


### Bug Fixes

* **deps:** bump tar and npm ([2720ea1](https://github.com/droidsolutions/amqp-ts/commit/2720ea1d30bf957be2b81ca9a2e889051cdc799b))

## [3.0.3](https://github.com/droidsolutions/amqp-ts/compare/v3.0.2...v3.0.3) (2026-06-23)


### Bug Fixes

* **deps:** bump uuid and istanbul-lib-processinfo ([b107af7](https://github.com/droidsolutions/amqp-ts/commit/b107af78e2a97699ee87f862badef3ef6cdef943))

## [3.0.2](https://github.com/droidsolutions/amqp-ts/compare/v3.0.1...v3.0.2) (2026-05-08)


### Bug Fixes

* **deps:** bump amqplib from 1.0.4 to 1.0.6 ([0c31e8a](https://github.com/droidsolutions/amqp-ts/commit/0c31e8a3dd1068950e8ed42e168b1a59f163091c))

## [3.0.1](https://github.com/droidsolutions/amqp-ts/compare/v3.0.0...v3.0.1) (2026-05-05)


### Bug Fixes

* **deps:** bump amqplib from 1.0.3 to 1.0.4 ([904c0fb](https://github.com/droidsolutions/amqp-ts/commit/904c0fb11577b62feb5ae666fba888da06800210))

# [3.0.0](https://github.com/droidsolutions/amqp-ts/compare/v2.6.25...v3.0.0) (2026-04-14)


### Bug Fixes

* **deps:** bump amqplib from 0.10.9 to 1.0.3 ([fccfdde](https://github.com/droidsolutions/amqp-ts/commit/fccfdde8cd394cc9b6bb6983e74477c53ccb7f8e))


### chore

* update minimum Node version to 18 ([84de626](https://github.com/droidsolutions/amqp-ts/commit/84de62624f06579aa5359fb7f594503d082540e4))


### BREAKING CHANGES

* Raise minimum supported Node version to 18
Following the major release of amqplib
See https://github.com/amqp-node/amqplib/blob/main/CHANGELOG.md for amqplib changelog

## [2.6.25](https://github.com/droidsolutions/amqp-ts/compare/v2.6.24...v2.6.25) (2026-04-07)


### Bug Fixes

* **deps:** bump lodash from 4.17.23 to 4.18.1 ([69ddecd](https://github.com/droidsolutions/amqp-ts/commit/69ddecd27ca128945e421e47740406a067e72def))

## [2.6.24](https://github.com/droidsolutions/amqp-ts/compare/v2.6.23...v2.6.24) (2026-03-26)


### Bug Fixes

* **deps:** bump picomatch ([977d324](https://github.com/droidsolutions/amqp-ts/commit/977d3247cfeb621c1d85a1c0f18cc258bfe9881f))

## [2.6.23](https://github.com/droidsolutions/amqp-ts/compare/v2.6.22...v2.6.23) (2026-03-13)


### Bug Fixes

* **deps:** bump tar and npm ([dd86f71](https://github.com/droidsolutions/amqp-ts/commit/dd86f713127a5fcd289290d1a191e865e820e93a))

## [2.6.22](https://github.com/droidsolutions/amqp-ts/compare/v2.6.21...v2.6.22) (2026-02-21)


### Bug Fixes

* **deps:** bump tar and npm ([bf8c870](https://github.com/droidsolutions/amqp-ts/commit/bf8c8707650f429bf06744ef71c1b6f88190eb63))

## [2.6.21](https://github.com/droidsolutions/amqp-ts/compare/v2.6.20...v2.6.21) (2026-01-29)


### Bug Fixes

* **deps:** bump lodash from 4.17.21 to 4.17.23 ([6710ecd](https://github.com/droidsolutions/amqp-ts/commit/6710ecd3406e00f4a8d2fd815db40c184e79590d))

## [2.6.20](https://github.com/droidsolutions/amqp-ts/compare/v2.6.19...v2.6.20) (2025-12-01)


### Bug Fixes

* **deps:** bump tar and npm ([1f946b4](https://github.com/droidsolutions/amqp-ts/commit/1f946b4703b3cc391fcc386e932e2c265f7d0f0f))

## [2.6.19](https://github.com/droidsolutions/amqp-ts/compare/v2.6.18...v2.6.19) (2025-11-18)


### Bug Fixes

* **deps:** bump js-yaml ([30bb6c1](https://github.com/droidsolutions/amqp-ts/commit/30bb6c1b85122be62b645407033c6ca44d28abcc))

## [2.6.18](https://github.com/droidsolutions/amqp-ts/compare/v2.6.17...v2.6.18) (2025-09-11)


### Bug Fixes

* raise minimum amqplib version for fix ([76c6278](https://github.com/droidsolutions/amqp-ts/commit/76c62781924c55f9293a10420c6edfce389d6b40))

## [2.6.17](https://github.com/droidsolutions/amqp-ts/compare/v2.6.16...v2.6.17) (2025-09-04)


### Bug Fixes

* **deps:** bump amqplib from 0.10.8 to 0.10.9 ([faff747](https://github.com/droidsolutions/amqp-ts/commit/faff747fc1eea087ed1c54d0a670044c7c34f441))

## [2.6.16](https://github.com/droidsolutions/amqp-ts/compare/v2.6.15...v2.6.16) (2025-05-09)


### Bug Fixes

* **deps:** bump amqplib from 0.10.7 to 0.10.8 ([5404fe8](https://github.com/droidsolutions/amqp-ts/commit/5404fe87154d0589b8cfd77ef93d87d98d2e3a38))

## [2.6.15](https://github.com/droidsolutions/amqp-ts/compare/v2.6.14...v2.6.15) (2025-03-31)


### Bug Fixes

* **deps:** bump amqplib from 0.10.5 to 0.10.7 ([1348832](https://github.com/droidsolutions/amqp-ts/commit/13488322d031aa6b9a73f4315108a3e1b19b15ec))

## [2.6.14](https://github.com/droidsolutions/amqp-ts/compare/v2.6.13...v2.6.14) (2024-11-25)


### Bug Fixes

* **deps:** bump amqplib from 0.10.4 to 0.10.5 ([6784562](https://github.com/droidsolutions/amqp-ts/commit/6784562b6275d1c7818fee073dc6ffbeeac638bb))

## [2.6.13](https://github.com/droidsolutions/amqp-ts/compare/v2.6.12...v2.6.13) (2024-04-12)


### Bug Fixes

* **deps:** bump amqplib from 0.10.3 to 0.10.4 ([5da4df4](https://github.com/droidsolutions/amqp-ts/commit/5da4df4711fcb0d684acd85a6546341bd167c5e5))

## [2.6.12](https://github.com/droidsolutions/amqp-ts/compare/v2.6.11...v2.6.12) (2023-02-08)


### Bug Fixes

* **deps:** bump json5 from 2.1.3 to 2.2.3 ([2d266c5](https://github.com/droidsolutions/amqp-ts/commit/2d266c52d50dc50c4f11b7234f28dfc06200e4f8))

## [2.6.11](https://github.com/droidsolutions/amqp-ts/compare/v2.6.10...v2.6.11) (2022-09-02)


### Bug Fixes

* **deps:** bump amqplib from 0.10.2 to 0.10.3 ([9de5477](https://github.com/droidsolutions/amqp-ts/commit/9de5477e1259d90fea12e3eae5d3a210ead937ee))

## [2.6.10](https://github.com/droidsolutions/amqp-ts/compare/v2.6.9...v2.6.10) (2022-08-22)


### Bug Fixes

* **deps:** bump amqplib from 0.10.1 to 0.10.2 ([e7205cd](https://github.com/droidsolutions/amqp-ts/commit/e7205cd0c3784ad0762bc428aa262b700e7d9f18))

## [2.6.9](https://github.com/droidsolutions/amqp-ts/compare/v2.6.8...v2.6.9) (2022-07-27)


### Bug Fixes

* **deps:** bump amqplib from 0.10.0 to 0.10.1 ([2819b0d](https://github.com/droidsolutions/amqp-ts/commit/2819b0d7220fc89b83a8ba553f5390dd878f7f88))

## [2.6.8](https://github.com/droidsolutions/amqp-ts/compare/v2.6.7...v2.6.8) (2022-06-08)


### Bug Fixes

* **deps:** bump semver-regex from 3.1.3 to 3.1.4 ([695c272](https://github.com/droidsolutions/amqp-ts/commit/695c272eba2ed9948781924272bbde6923ff6b54))

## [2.6.7](https://github.com/droidsolutions/amqp-ts/compare/v2.6.6...v2.6.7) (2022-06-03)


### Bug Fixes

* **deps:** bump amqplib from 0.9.1 to 0.10.0 ([c3d989c](https://github.com/droidsolutions/amqp-ts/commit/c3d989c5c0d4fb1473c75b824e231a5053b887cf))

## [2.6.6](https://github.com/droidsolutions/amqp-ts/compare/v2.6.5...v2.6.6) (2022-05-23)


### Bug Fixes

* **deps:** bump amqplib from 0.9.0 to 0.9.1 ([08b63b0](https://github.com/droidsolutions/amqp-ts/commit/08b63b08efe0f7603d1ef78bb312aee4e38d43f1))

## [2.6.5](https://github.com/droidsolutions/amqp-ts/compare/v2.6.4...v2.6.5) (2022-05-11)


### Bug Fixes

* **deps:** bump amqplib from 0.8.0 to 0.9.0 ([fe254d6](https://github.com/droidsolutions/amqp-ts/commit/fe254d687a68f4784401e70665a4dda0a28d74f8))

## [2.6.4](https://github.com/droidsolutions/amqp-ts/compare/v2.6.3...v2.6.4) (2022-04-04)


### Bug Fixes

* **deps:** bump minimist from 1.2.5 to 1.2.6 ([fdc830a](https://github.com/droidsolutions/amqp-ts/commit/fdc830a2b67028520bae0af3f512bb34f1bd2766))

## [2.6.3](https://github.com/droidsolutions/amqp-ts/compare/v2.6.2...v2.6.3) (2022-02-28)


### Bug Fixes

* **deps:** bump node-fetch from 2.6.2 to 2.6.7 ([0256384](https://github.com/droidsolutions/amqp-ts/commit/025638421b856efce76bc462b4728b5e05aeef88))

## [2.6.2](https://github.com/droidsolutions/amqp-ts/compare/v2.6.1...v2.6.2) (2022-02-28)


### Bug Fixes

* **deps:** bump url-parse from 1.5.7 to 1.5.10 ([e232a35](https://github.com/droidsolutions/amqp-ts/commit/e232a35561ea2084e992a4b128352e9a2e309818))

## [2.6.1](https://github.com/droidsolutions/amqp-ts/compare/v2.6.0...v2.6.1) (2022-02-21)


### Bug Fixes

* **deps:** bump url-parse from 1.5.3 to 1.5.7 ([d05e581](https://github.com/droidsolutions/amqp-ts/commit/d05e5813e4e0aeb80ef043f60c949e9f3793987f))

# [2.6.0](https://github.com/droidsolutions/amqp-ts/compare/v2.5.1...v2.6.0) (2021-09-24)


### Features

* add basic metrics to the connection instance ([88cba45](https://github.com/droidsolutions/amqp-ts/commit/88cba45ea8756ac8a16c6f8a51e0cf7962d0ed1a))

## [2.5.1](https://github.com/droidsolutions/amqp-ts/compare/v2.5.0...v2.5.1) (2021-07-16)


### Bug Fixes

* **npm:** include js and d.ts files in NPM package ([5174079](https://github.com/droidsolutions/amqp-ts/commit/51740791a5204b32bad989fef0cea6d93afe5a95))

## [2.5.1-develop.1](https://github.com/droidsolutions/amqp-ts/compare/v2.5.0...v2.5.1-develop.1) (2021-07-16)


### Bug Fixes

* **npm:** include js and d.ts files in NPM package ([5174079](https://github.com/droidsolutions/amqp-ts/commit/51740791a5204b32bad989fef0cea6d93afe5a95))

# [2.5.0](https://github.com/droidsolutions/amqp-ts/compare/v2.4.2...v2.5.0) (2021-07-15)


### Features

* update amqplib to 0.8.0 ([9ef47cf](https://github.com/droidsolutions/amqp-ts/commit/9ef47cf36782b99ca069dfee73eb64add2a154c7))

## [2.4.2](https://github.com/droidsolutions/amqp-ts/compare/v2.4.1...v2.4.2) (2021-05-11)


### Bug Fixes

* **deps:** run npm audit fix ([5fef092](https://github.com/droidsolutions/amqp-ts/commit/5fef0925f15d35719f609b36cd24bbcabb290e04))

## [2.4.1](https://github.com/droidsolutions/amqp-ts/compare/v2.4.0...v2.4.1) (2021-03-22)


### Bug Fixes

* update typescript type for options in activateConsumer ([acfd9db](https://github.com/droidsolutions/amqp-ts/commit/acfd9dba949ca0add030ba800fa40c010dfab484))

# [2.4.0](https://github.com/droidsolutions/amqp-ts/compare/v2.3.0...v2.4.0) (2021-03-22)


### Features

* add message properties to consumer options ([6d73eb5](https://github.com/droidsolutions/amqp-ts/commit/6d73eb518144602abbfb8db20bf030076895ce9c))

# [2.3.0](https://github.com/droidsolutions/amqp-ts/compare/v2.2.1...v2.3.0) (2021-03-12)


### Features

* set Timestamp of message when not given by user ([b576a56](https://github.com/droidsolutions/amqp-ts/commit/b576a56dc273e4d6803a0bff7473bda9c4cbe3db))

## [2.2.1](https://github.com/droidsolutions/amqp-ts/compare/v2.2.0...v2.2.1) (2021-03-10)


### Bug Fixes

* don't send auto reply when consumer handler does not return a value ([aa0a6e1](https://github.com/droidsolutions/amqp-ts/commit/aa0a6e1b7d2ba701f43fe6c29415f62e94aebad4))

# [2.2.0](https://github.com/droidsolutions/amqp-ts/compare/v2.1.0...v2.2.0) (2021-03-09)


### Features

* add declareQueueAsync and declareExchangeAsync ([0e52d9a](https://github.com/droidsolutions/amqp-ts/commit/0e52d9a071aafae540abc00a78b46bf51bcc9ce8))

# [2.1.0](https://github.com/droidsolutions/amqp-ts/compare/v2.0.0...v2.1.0) (2021-03-03)


### Bug Fixes

* check process.argv length before determining app name ([f7d0a18](https://github.com/droidsolutions/amqp-ts/commit/f7d0a18193e631bd3f4dfc4eb1ada889a36d8bd2)), closes [abreits/amqp-ts/#62](https://github.com/abreits/amqp-ts//issues/62)


### Features

* add ExchangeType to prevent wrong exchange type ([e80a01e](https://github.com/droidsolutions/amqp-ts/commit/e80a01e98e7b773503f24009beda3ecb1291e3ce))

# [2.0.0](https://github.com/droidsolutions/amqp-ts/compare/v1.3.2...v2.0.0) (2021-02-01)


### Code Refactoring

* replac eunused options interface with amqplib interface ([679359c](https://github.com/droidsolutions/amqp-ts/commit/679359c2579d24b00ce3a74773353efe63632f09))


### BREAKING CHANGES

* removes StartConsumerOptions export.
* Queue.activateConsumer and Exchange.activateConsumer now takes the
AmqpLib.Options.Consume interface
instead of the StartConsumerOptions. The interfaces look the same so no special actions should be
needed.

Also adds JSDOC comments on public queue methods and properties.

## [1.3.2](https://github.com/droidsolutions/amqp-ts/compare/v1.3.1...v1.3.2) (2020-11-20)


### Bug Fixes

* export ReconnectStrategy ([c9baa02](https://github.com/droidsolutions/amqp-ts/commit/c9baa0213c3b3068fbcb925f932c682bf46bb41a))

## [1.3.1](https://github.com/droidsolutions/amqp-ts/compare/v1.3.0...v1.3.1) (2020-10-15)


### Bug Fixes

* suppress "content is not a buffer" ([284b492](https://github.com/droidsolutions/amqp-ts/commit/284b492ad4b3cd3491d809fcc01813ef50f224d2))

# [1.3.0](https://github.com/droidsolutions/amqp-ts/compare/v1.2.1...v1.3.0) (2020-09-28)


### Features

* emit jsdoc in transpiled js ([27c5619](https://github.com/droidsolutions/amqp-ts/commit/27c561917999edddc8cbab80e0a9216d11327d85))

## [1.2.1](https://github.com/droidsolutions/amqp-ts/compare/v1.2.0...v1.2.1) (2020-09-28)


### Bug Fixes

* implement AmqpProperties for librrary consumers and add documentation ([e28d535](https://github.com/droidsolutions/amqp-ts/commit/e28d53538a722a89b6c0e7d8884506d686ffe6c3))

# [1.2.0](https://github.com/droidsolutions/amqp-ts/compare/v1.1.1...v1.2.0) (2020-09-28)


### Features

* add generic getJsonContent method to Message ([931d40e](https://github.com/droidsolutions/amqp-ts/commit/931d40eac304e67d9c0bd649495cec301e393563))

## [1.1.1](https://github.com/droidsolutions/amqp-ts/compare/v1.1.0...v1.1.1) (2020-09-28)


### Bug Fixes

* re-export Amqp property type ([2b8b887](https://github.com/droidsolutions/amqp-ts/commit/2b8b887e45b69dcc6da65ef15e944b919fe26022))

# [1.1.0](https://github.com/droidsolutions/amqp-ts/compare/v1.0.3...v1.1.0) (2020-09-28)


### Features

* set type of Message properties ([b7c965c](https://github.com/droidsolutions/amqp-ts/commit/b7c965c64e24fe48ff34010f1089544a8d9e07dd))
* **deps:** update amqplib to 0.6.0 ([8106b1c](https://github.com/droidsolutions/amqp-ts/commit/8106b1c0a2c8bd0dd2afaa3a34156d0c5dc224e7))

## [1.0.3](https://github.com/droidsolutions/amqp-ts/compare/v1.0.2...v1.0.3) (2020-05-25)


### Bug Fixes

* update amqlib to 0.5.6 ([e254676](https://github.com/droidsolutions/amqp-ts/commit/e254676df29b9c8ce7e369bf58ba8c356f99d4bc))

## [1.0.2](https://github.com/droidsolutions/amqp-ts/compare/v1.0.1...v1.0.2) (2020-04-15)


### Bug Fixes

* make message content public again ([8f19be1](https://github.com/droidsolutions/amqp-ts/commit/8f19be18ea0e591308ddfd72dcc5cc955133fa03))
* make properties of Message public again ([7b3b6ef](https://github.com/droidsolutions/amqp-ts/commit/7b3b6efb24944eefa55c447c2573985bbfc4c1e2))
* make type constructor arg for Exchange optional again ([6cbeae5](https://github.com/droidsolutions/amqp-ts/commit/6cbeae5296b4befa907352ff8e8dde77fb254d40))

## [1.0.1](https://github.com/droidsolutions/amqp-ts/compare/v1.0.0...v1.0.1) (2020-04-14)


### Bug Fixes

* add publishConfig to mark to package public ([a97ba95](https://github.com/droidsolutions/amqp-ts/commit/a97ba95b18dc005af88af4e3c60ccf599bb4e867))

# 1.0.0 (2020-04-14)


### Features

* remove winston and add logger factory ([75c5cd1](https://github.com/droidsolutions/amqp-ts/commit/75c5cd131d0c5458e107c62a95d3c344e91bcf6e))
* update amqplib to 0.5.5 ([ffc3d42](https://github.com/droidsolutions/amqp-ts/commit/ffc3d42583a965c4e2e6d313692054c965c3cc95))
