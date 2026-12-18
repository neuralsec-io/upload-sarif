# Changelog

## [2.1.3](https://github.com/neuralsec-io/upload-sarif/compare/v2.1.2...v2.1.3) (2026-12-18)


### Bug Fixes

* **deps:** update module github.com/spf13/afero to v1.16.1 ([#109](https://github.com/neuralsec-io/upload-sarif/issues/109)) ([9a507fe](https://github.com/neuralsec-io/upload-sarif/commit/9a507fe19519d5418979da4918e6a41160865076))

## [2.1.2](https://github.com/neuralsec-io/upload-sarif/compare/v2.1.1...v2.1.2) (2026-09-08)


### Bug Fixes

* **ci:** automerge majors too, and describe the ghcr package ([#6](https://github.com/neuralsec-io/upload-sarif/issues/6)) ([5321e96](https://github.com/neuralsec-io/upload-sarif/commit/5321e96422954eb1ebbce7ed386766e6d9128145))

## [2.1.1](https://github.com/neuralsec-io/upload-sarif/compare/v2.1.0...v2.1.1) (2026-09-08)


### Bug Fixes

* **ci:** stop the auto-merge step failing the release job ([#3](https://github.com/neuralsec-io/upload-sarif/issues/3)) ([210c919](https://github.com/neuralsec-io/upload-sarif/commit/210c919db96754ec753233b47321287168562bfb))

## [2.1.0](https://github.com/neuralsec-io/upload-sarif/compare/v2.0.4...v2.1.0) (2026-09-08)


### Features

* **ci:** move automation onto neuralsec-ci-bot and stop merging by hand ([#1](https://github.com/neuralsec-io/upload-sarif/issues/1)) ([e2dcbdc](https://github.com/neuralsec-io/upload-sarif/commit/e2dcbdcff4fe2c5c0b6979468a24258a7049c3bf))

## [2.0.4](https://github.com/neuralsec-io/upload-sarif/compare/v2.0.3...v2.0.4) (2026-09-03)


### Bug Fixes

* **ci:** let release-please open its PR with the App token ([21c162e](https://github.com/neuralsec-io/upload-sarif/commit/21c162e5ff1cb2f9775b020fb23e8ab6146596f1))
* **deps:** update module github.com/stretchr/testify to v1.12.1 ([#28](https://github.com/neuralsec-io/upload-sarif/issues/28)) ([cc3e873](https://github.com/neuralsec-io/upload-sarif/commit/cc3e873ddef6ddc2a9aa2f7ab38781c1c7a9d123))

## [2.0.3](https://github.com/neuralsec-io/upload-sarif/compare/v2.0.2...v2.0.3) (2026-08-12)


### Bug Fixes

* correct stale test-summary/action version comment ([#21](https://github.com/neuralsec-io/upload-sarif/issues/21)) ([3e9dd3a](https://github.com/neuralsec-io/upload-sarif/commit/3e9dd3a9e8387408c54f438626dc7dda3aabea3d))
* **test:** stop TestParseFlags racing on the process environment ([#22](https://github.com/neuralsec-io/upload-sarif/issues/22)) ([009146f](https://github.com/neuralsec-io/upload-sarif/commit/009146f138bae9a137de246a1c9f1d86179f227c))
* unblock Renovate install and pin its node runtime ([#16](https://github.com/neuralsec-io/upload-sarif/issues/16)) ([b479738](https://github.com/neuralsec-io/upload-sarif/commit/b47973871a757f55ddafe5b676bbdd18b81a5f8e))

## [2.0.2](https://github.com/neuralsec-io/upload-sarif/compare/v2.0.1...v2.0.2) (2026-08-12)


### Bug Fixes

* repair action signature and checksum verification ([#13](https://github.com/neuralsec-io/upload-sarif/issues/13)) ([376f117](https://github.com/neuralsec-io/upload-sarif/commit/376f117d5cda915024cfab51e0115827b45d9e7b))

## [2.0.1](https://github.com/neuralsec-io/upload-sarif/compare/v2.0.0...v2.0.1) (2026-08-12)


### Dependencies

* **deps:** bump actions/checkout from 6.0.2 to 6.0.3 ([#18](https://github.com/neuralsec-io/upload-sarif/issues/18)) ([5cde7ad](https://github.com/neuralsec-io/upload-sarif/commit/5cde7ad7323f7fc152ea78c0702bbd699dbee020))
* **deps:** bump actions/checkout from 6.0.3 to 7.0.0 ([#20](https://github.com/neuralsec-io/upload-sarif/issues/20)) ([8303ef4](https://github.com/neuralsec-io/upload-sarif/commit/8303ef4c1b1a9cb0c8f367ba2433ca6ec35ecff2))
* **deps:** bump actions/setup-go from 6.4.0 to 6.5.0 ([#3](https://github.com/neuralsec-io/upload-sarif/issues/3)) ([e2ccf25](https://github.com/neuralsec-io/upload-sarif/commit/e2ccf252ed07c2f00f0559495b16e4936deae1db))
* **deps:** bump docker/login-action from 4.1.0 to 4.2.0 ([#16](https://github.com/neuralsec-io/upload-sarif/issues/16)) ([7533411](https://github.com/neuralsec-io/upload-sarif/commit/7533411d65963541e228b5eabb55017cd49b72c7))
* **deps:** bump docker/login-action from 4.2.0 to 4.3.0 ([#5](https://github.com/neuralsec-io/upload-sarif/issues/5)) ([0f951c9](https://github.com/neuralsec-io/upload-sarif/commit/0f951c9f9700205691821dcb96ac3a3c0006a8c2))
* **deps:** bump docker/setup-buildx-action from 4.0.0 to 4.1.0 ([#15](https://github.com/neuralsec-io/upload-sarif/issues/15)) ([1578506](https://github.com/neuralsec-io/upload-sarif/commit/1578506a5af8fb4740358cc92e2cb521d4cded98))
* **deps:** bump docker/setup-buildx-action from 4.1.0 to 4.2.0 ([#4](https://github.com/neuralsec-io/upload-sarif/issues/4)) ([5fb4377](https://github.com/neuralsec-io/upload-sarif/commit/5fb4377740fc5d068b409d3da6c817b8d0acf22c))
* **deps:** bump docker/setup-qemu-action from 4.0.0 to 4.1.0 ([#17](https://github.com/neuralsec-io/upload-sarif/issues/17)) ([e0e98a5](https://github.com/neuralsec-io/upload-sarif/commit/e0e98a55d1dcf501fbe13737a0cb34d102be82a4))
* **deps:** bump docker/setup-qemu-action from 4.1.0 to 4.2.0 ([#2](https://github.com/neuralsec-io/upload-sarif/issues/2)) ([5becd77](https://github.com/neuralsec-io/upload-sarif/commit/5becd77725022f676a67ab4b425aaba3ae2ba517))
* **deps:** bump golangci/golangci-lint-action from 9.2.0 to 9.2.1 ([#14](https://github.com/neuralsec-io/upload-sarif/issues/14)) ([ecdd728](https://github.com/neuralsec-io/upload-sarif/commit/ecdd7285c0a4ca8c03efe4251ac6e944cc09cca1))
* **deps:** bump golangci/golangci-lint-action from 9.2.1 to 9.3.0 ([#23](https://github.com/neuralsec-io/upload-sarif/issues/23)) ([298abc4](https://github.com/neuralsec-io/upload-sarif/commit/298abc435fdfc01748ce242c6f1742d293380ab8))
* **deps:** bump goreleaser/goreleaser-action from 7.1.0 to 7.2.1 ([#10](https://github.com/neuralsec-io/upload-sarif/issues/10)) ([29f6f96](https://github.com/neuralsec-io/upload-sarif/commit/29f6f965b3578d66d7d2bcb8375defa5774d89f1))
* **deps:** bump goreleaser/goreleaser-action from 7.2.1 to 7.2.2 ([#13](https://github.com/neuralsec-io/upload-sarif/issues/13)) ([75ccafb](https://github.com/neuralsec-io/upload-sarif/commit/75ccafbe6d9a21551b24aa7f913a1e82800c04d5))
* **deps:** bump goreleaser/goreleaser-action from 7.2.2 to 7.2.3 ([#1](https://github.com/neuralsec-io/upload-sarif/issues/1)) ([ba23e7e](https://github.com/neuralsec-io/upload-sarif/commit/ba23e7efd591db7e785711cb67c73ba86afa26ac))
* **deps:** bump test-summary/action from 2.4 to 2.5 ([#11](https://github.com/neuralsec-io/upload-sarif/issues/11)) ([c46e648](https://github.com/neuralsec-io/upload-sarif/commit/c46e6483df885ef84df73c3ac9dbfb2e08702cb1))
* **deps:** bump test-summary/action from 2.5 to 2.6 ([#12](https://github.com/neuralsec-io/upload-sarif/issues/12)) ([45b06e3](https://github.com/neuralsec-io/upload-sarif/commit/45b06e3b3250e90641c754ba66654571dd1d5ade))
