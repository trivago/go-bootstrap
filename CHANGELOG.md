# Changelog

## [2.0.1](https://github.com/trivago/go-bootstrap/compare/v2.0.0...v2.0.1) (2026-12-10)


### Miscellaneous

* **deps:** bump the minor-and-patch group across 1 directory with 3 updates ([#27](https://github.com/trivago/go-bootstrap/issues/27)) ([bea5156](https://github.com/trivago/go-bootstrap/commit/bea515625e177e4589bb0ec61f4688598d507bf4))

## [2.0.0](https://github.com/trivago/go-bootstrap/compare/v1.3.2...v2.0.0) (2026-07-31)


### ⚠ BREAKING CHANGES

* Add net/http, Gin, and fasthttp server support ([#23](https://github.com/trivago/go-bootstrap/issues/23))

### Features

* Add net/http, Gin, and fasthttp server support ([#23](https://github.com/trivago/go-bootstrap/issues/23)) ([f631b1b](https://github.com/trivago/go-bootstrap/commit/f631b1b7e3e1a543b9a8759681d762acae04bc36))
* **httpserver:** add Gin constructors for minimal migration ([f631b1b](https://github.com/trivago/go-bootstrap/commit/f631b1b7e3e1a543b9a8759681d762acae04bc36))


### Bug Fixes

* **httpserver:** bound Listen graceful shutdown to 30s ([6ce0aef](https://github.com/trivago/go-bootstrap/commit/6ce0aefe19fb75c95f2fc58b15269ddb276607c9))
* **httpserver:** resolve clientip via X-Forwarded-For then X-Real-IP ([514b46d](https://github.com/trivago/go-bootstrap/commit/514b46d9f8659f3379ea1fe7aff3eef0d7f0ce0f))
* **httpserver:** use exact case-sensitive DisableAccessLogFor matching ([6d0291e](https://github.com/trivago/go-bootstrap/commit/6d0291ea44eec5408241cb779af2dff16ee78268))


### Miscellaneous

* **deps:** bump versions ([ad318a4](https://github.com/trivago/go-bootstrap/commit/ad318a4207694b934d7558c818ba172f7b5acbc6))
* **deps:** update Go dependencies and add fasthttp ([f631b1b](https://github.com/trivago/go-bootstrap/commit/f631b1b7e3e1a543b9a8759681d762acae04bc36))
* **docs:** document server usage and migration paths ([f631b1b](https://github.com/trivago/go-bootstrap/commit/f631b1b7e3e1a543b9a8759681d762acae04bc36))
* **httpserver:** add server and framework integration tests ([f631b1b](https://github.com/trivago/go-bootstrap/commit/f631b1b7e3e1a543b9a8759681d762acae04bc36))
* **httpserver:** replace magic ports and cert cache duration with named constants ([d5d3ce2](https://github.com/trivago/go-bootstrap/commit/d5d3ce20972a30da7ba7982d0a3393a5735b3e70))

## [1.3.2](https://github.com/trivago/go-bootstrap/compare/v1.3.1...v1.3.2) (2026-01-29)


### Bug Fixes

* **security:** bump github.com/quic-go/quic-go from 0.54.1 to 0.57.0 ([#19](https://github.com/trivago/go-bootstrap/issues/19)) ([67051b7](https://github.com/trivago/go-bootstrap/commit/67051b791dfffeb86e0428ad37f7259b6d9f0aad))
* **security:** bump golang.org/x/crypto from 0.42.0 to 0.45.0 ([#18](https://github.com/trivago/go-bootstrap/issues/18)) ([7795d4b](https://github.com/trivago/go-bootstrap/commit/7795d4b5741f536429640a67ddcc275eba970319))

## [1.3.1](https://github.com/trivago/go-bootstrap/compare/v1.3.0...v1.3.1) (2025-10-02)


### Bug Fixes

* unhandled errors in config module ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* update all dependencies ([#16](https://github.com/trivago/go-bootstrap/issues/16)) ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* update protobuf dependency ([332d410](https://github.com/trivago/go-bootstrap/commit/332d410aef6099c522daccf4e6819f131ca72300))


### Miscellaneous

* add auto-labeling for PRs ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* enable coderabbit ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* fix issues with pre-commit runs in github actions ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* **main:** release 1.3.1 ([#15](https://github.com/trivago/go-bootstrap/issues/15)) ([9e0cdd2](https://github.com/trivago/go-bootstrap/commit/9e0cdd2ddd7c02d8d2d4c4cd35763992828c96ef))
* prepare open source publishing ([dcf8f22](https://github.com/trivago/go-bootstrap/commit/dcf8f220c04446f6c7802f7ed4f97524f3e4a89b))

## [1.3.1](https://github.com/trivago/go-bootstrap/compare/v1.3.0...v1.3.1) (2025-09-30)


### Bug Fixes

* unhandled errors in config module ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* update all dependencies ([#16](https://github.com/trivago/go-bootstrap/issues/16)) ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))


### Miscellaneous

* add auto-labeling for PRs ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* enable coderabbit ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* fix issues with pre-commit runs in github actions ([ebc05ef](https://github.com/trivago/go-bootstrap/commit/ebc05eff913d016b334b1c013393a83909726e23))
* prepare open source publishing ([dcf8f22](https://github.com/trivago/go-bootstrap/commit/dcf8f220c04446f6c7802f7ed4f97524f3e4a89b))

## [1.3.0](https://github.com/trivago/go-bootstrap/compare/v1.2.4...v1.3.0) (2025-06-18)


### Features

* allow defining custom path that should be excluded from access logs ([e7905f8](https://github.com/trivago/go-bootstrap/commit/e7905f878a0d86d1be575d0fa3518f9c80a158ee))


### Bug Fixes

* update dependencies ([aad6f1d](https://github.com/trivago/go-bootstrap/commit/aad6f1dde60adc51cafe2b9501512cf774420c27))

## [1.2.4](https://github.com/trivago/go-bootstrap/compare/v1.2.3...v1.2.4) (2025-01-27)


### Bug Fixes

* Make certificate reload handling more robust ([a100cf8](https://github.com/trivago/go-bootstrap/commit/a100cf8623e865f99c3a884519e84b826eab181f))
* **security:** calling sprintf on an external string variable as format ([a902997](https://github.com/trivago/go-bootstrap/commit/a902997f28f48b002619cf49ed7760ab8110e5a0))
* SIGKILL cannot be trapped ([f1bb5a5](https://github.com/trivago/go-bootstrap/commit/f1bb5a52dd03371a3b421f21b1ab810e5bf6f32a))


### Miscellaneous

* add renovate.json ([84b60b5](https://github.com/trivago/go-bootstrap/commit/84b60b5f139ca7859977d3351000f6b4f568db1d))
* update dependencies ([3e0b886](https://github.com/trivago/go-bootstrap/commit/3e0b886cdefa5b7d6e65b9c084b207accdc6ea4e))

## [1.2.3](https://github.com/trivago/go-bootstrap/compare/v1.2.2...v1.2.3) (2025-01-08)


### Bug Fixes

* reload certificate when file has changed ([0b8572e](https://github.com/trivago/go-bootstrap/commit/0b8572e8840d4955ef5315cb8010f5ae30d0ea49))


### Miscellaneous

* add nix lock file ([79f3ac4](https://github.com/trivago/go-bootstrap/commit/79f3ac455d2d6da67f4aa9dbd9e4bb178755a0e8))
* add pre-commit hooks ([b818237](https://github.com/trivago/go-bootstrap/commit/b818237fc25e3e680e78002d30e16c5970686d8a))
* **deps:** bump golang.org/x/net from 0.19.0 to 0.23.0 ([#9](https://github.com/trivago/go-bootstrap/issues/9)) ([0e1dc2f](https://github.com/trivago/go-bootstrap/commit/0e1dc2f4020ca70fdac81d3b104f615fd32811b3))

## [1.2.2](https://github.com/trivago/go-bootstrap/compare/v1.2.1...v1.2.2) (2024-03-28)


### Miscellaneous

* **deps:** bump golang.org/x/crypto from 0.16.0 to 0.17.0 ([#6](https://github.com/trivago/go-bootstrap/issues/6)) ([6939604](https://github.com/trivago/go-bootstrap/commit/6939604851f70564e7927d7f8442218869e66ce6))
* **deps:** bump google.golang.org/protobuf from 1.31.0 to 1.33.0 ([#7](https://github.com/trivago/go-bootstrap/issues/7)) ([ddb331a](https://github.com/trivago/go-bootstrap/commit/ddb331ae5637b99a7c14f9133aa949989767e68f))

## [1.2.1](https://github.com/trivago/go-bootstrap/compare/v1.2.0...v1.2.1) (2023-12-01)


### Bug Fixes

* crash on 2nd call to GetCertificate ([a589200](https://github.com/trivago/go-bootstrap/commit/a58920038421ce278f45abc59dc0b4d1bb49f725))
* verify client cert before returning it ([9879a80](https://github.com/trivago/go-bootstrap/commit/9879a805635c3fb06376a8e33365521231ee81e0))


### Miscellaneous

* add localhost certificate for testing ([335d504](https://github.com/trivago/go-bootstrap/commit/335d504c204a6ee16f57b34e2072c1e4787e52b2))

## [1.2.0](https://github.com/trivago/go-bootstrap/compare/v1.1.1...v1.2.0) (2023-12-01)


### Features

* let httpserver.New return errors ([9d48bec](https://github.com/trivago/go-bootstrap/commit/9d48bec95c8a61baab064a8a9bdd13c4e19b450e))


### Bug Fixes

* make cert reloading thread safe ([f717cf9](https://github.com/trivago/go-bootstrap/commit/f717cf968e8717b567d72ef021ccb6d63883c3ed))


### Miscellaneous

* fix go build action ([cebf956](https://github.com/trivago/go-bootstrap/commit/cebf9564ec2db5f575935052b7f16962494afa9f))

## [1.1.1](https://github.com/trivago/go-bootstrap/compare/v1.1.0...v1.1.1) (2023-12-01)


### Bug Fixes

* update dependencies ([60b8780](https://github.com/trivago/go-bootstrap/commit/60b878006bbea5c187c330f355b3981b78549310))


### Miscellaneous

* add codeowners ([19051ea](https://github.com/trivago/go-bootstrap/commit/19051eae7d875148276d0d8b6f59f8dda5fac074))

## [1.1.0](https://github.com/trivago/go-bootstrap/compare/v1.0.0...v1.1.0) (2023-12-01)


### Features

* add TLS support to httpserver ([474c5d1](https://github.com/trivago/go-bootstrap/commit/474c5d18c8b5899c03cbcd952d1978fb9a9ca211))
