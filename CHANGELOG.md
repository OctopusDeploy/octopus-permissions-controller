# Changelog

## [1.3.3](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.3.2...v1.3.3) (2026-12-14)


### Bug Fixes

* **deps:** Bump Go to 1.26.12 and golang.org/x/net to 0.64.0 ([#113](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/113)) ([9086495](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/9086495f15019b6dad1a577a183b5034d5c5c630))

## [1.3.2](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.3.1...v1.3.2) (2026-12-08)


### Bug Fixes

* **deps:** Bump Go and dependencies with known vulnerabilities ([#104](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/104)) ([514fe76](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/514fe763ab5fd9030e6a28b250e6673bdc23bfee))

## [1.3.1](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.3.0...v1.3.1) (2026-10-21)


### Bug Fixes

* rebuild with non-impacted SSL certificates ([0f440a0](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/0f440a05895af09d6377d6bb334e376fa3b7aaa7))

## [1.3.0](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.2.1...v1.3.0) (2026-08-25)


### Features

* Allow for multiple replicas ([#84](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/84)) ([7b304cb](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/7b304cb54001f15ff4c4ea793cba5709d3073c8c))

## [1.2.1](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.2.0...v1.2.1) (2026-04-20)


### Bug Fixes

* update chart name ([#79](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/79)) ([7859df9](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/7859df9065409b5e413ec3d9a46df25f4e0daca4))

## [1.2.0](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.1.2...v1.2.0) (2026-04-17)


### Features

* update helm chart ([#75](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/75)) ([b12ff22](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/b12ff22ed2f9172678854a22696a13c734ec4131))

## [1.1.2](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.1.1...v1.1.2) (2026-02-19)


### Bug Fixes

* add project group to service account annotations ([#68](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/68)) ([3b034b3](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/3b034b3879bfcf68bf4d4c74ed2b3c5a216527ae))

## [1.1.1](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.1.0...v1.1.1) (2026-02-19)


### Bug Fixes

* regenerate helm templates ([#66](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/66)) ([864e3d0](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/864e3d079b692a0bbfac2b30d793131f615145ed))

## [1.1.0](https://github.com/OctopusDeploy/octopus-permissions-controller/compare/v1.0.0...v1.1.0) (2026-02-18)


### Features

* add octopus-permissions-controller-system ns UID to metrics ([#60](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/60)) ([f97dd51](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/f97dd5188d762f694b90b5d6adb7aa20ef63f1ab))
* add project groups to scope ([#65](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/65)) ([bd3346f](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/bd3346fe71239cf4bb1133f196928945d18a38e5))


### Bug Fixes

* resolve deadlock and performance issues by batching more aggressively ([#56](https://github.com/OctopusDeploy/octopus-permissions-controller/issues/56)) ([fb4e1b7](https://github.com/OctopusDeploy/octopus-permissions-controller/commit/fb4e1b7014eb810b42bf73ab981395feb74b342a))
