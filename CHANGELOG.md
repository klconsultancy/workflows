# Changelog

## [1.1.0](https://github.com/klconsultancy/workflows/compare/v1.0.1...v1.1.0) (2026-12-07)


### Features

* **renovate:** look up private ghcr.io images with the job's token ([#26](https://github.com/klconsultancy/workflows/issues/26)) ([bfd1867](https://github.com/klconsultancy/workflows/commit/bfd186728f4391427737b0455d69484fb09b9ad2))

## [1.0.1](https://github.com/klconsultancy/workflows/compare/v1.0.0...v1.0.1) (2026-11-17)


### Bug Fixes

* **release-please:** attach assets to a draft, then publish it, for immutable releases ([#23](https://github.com/klconsultancy/workflows/issues/23)) ([1338ba4](https://github.com/klconsultancy/workflows/commit/1338ba45c8e766f3f4e53cfcc6136e1aefb9827d))

## 1.0.0 (2026-11-17)


### ⚠ BREAKING CHANGES

* **release-please:** check every release-candidate tag; create-prerelease replaces release-candidates ([#19](https://github.com/klconsultancy/workflows/issues/19))

### Features

* **claude-review:** guidelines and show-full-output inputs ([#2](https://github.com/klconsultancy/workflows/issues/2)) ([d40a490](https://github.com/klconsultancy/workflows/commit/d40a4908fabe645419a8b500925303b000320d51))
* **home-assistant:** reusable hassfest and HACS validation ([#13](https://github.com/klconsultancy/workflows/issues/13)) ([4a7396e](https://github.com/klconsultancy/workflows/commit/4a7396e65eebb7a99c0a2c0b322588f83375b5e6))
* **pr-title:** report on a merge queue's merge group ([#10](https://github.com/klconsultancy/workflows/issues/10)) ([78f13c9](https://github.com/klconsultancy/workflows/commit/78f13c92a7d630ff602a5497ed6bbe6e68e2dd0e))
* **pr-title:** reusable Conventional Commit title check ([#3](https://github.com/klconsultancy/workflows/issues/3)) ([0418436](https://github.com/klconsultancy/workflows/commit/041843665465ec9834b71e233e6190bb22262de9))
* **python-uv:** reusable lint, type-check, test and build for a uv project ([#12](https://github.com/klconsultancy/workflows/issues/12)) ([e15f5c8](https://github.com/klconsultancy/workflows/commit/e15f5c8edf500e8d7c48adff04bdfda9098ede12))
* release with tags, so callers pin a version instead of main ([#21](https://github.com/klconsultancy/workflows/issues/21)) ([25318ba](https://github.com/klconsultancy/workflows/commit/25318ba04d7144bbcdf5c2a0ecf7e8d614b72def))
* **release-please:** build and attach release assets ([#17](https://github.com/klconsultancy/workflows/issues/17)) ([6d3966c](https://github.com/klconsultancy/workflows/commit/6d3966cda724c8842fd2185f372eacc6c6c2474e))
* **release-please:** check every release-candidate tag; create-prerelease replaces release-candidates ([#19](https://github.com/klconsultancy/workflows/issues/19)) ([5488c03](https://github.com/klconsultancy/workflows/commit/5488c03eb4249425edfe6a692185ab73fa748df3))
* **release-please:** release from the pushed branch, for maintenance branches ([#18](https://github.com/klconsultancy/workflows/issues/18)) ([dd6b6cf](https://github.com/klconsultancy/workflows/commit/dd6b6cfd8b6060ff5cecd1f9330b5dbe8300b737))
* **release-please:** reusable release-please with release-candidate pre-releases ([#16](https://github.com/klconsultancy/workflows/issues/16)) ([c950259](https://github.com/klconsultancy/workflows/commit/c9502596494c47704b890d5cc66de73c06ba93d8))
* **renovate:** reusable Renovate workflow, a preset for callers, and Renovate here ([#15](https://github.com/klconsultancy/workflows/issues/15)) ([6c49a2c](https://github.com/klconsultancy/workflows/commit/6c49a2c4893a3d66bb36ab527abb1627066582a0))
* **shell:** reusable shellcheck, zsh -n, gitleaks and bats ([#14](https://github.com/klconsultancy/workflows/issues/14)) ([71e06fb](https://github.com/klconsultancy/workflows/commit/71e06fb7b127bd243ff4d02b78d4ffc4b1365b66))
* **zizmor:** reusable zizmor workflow, run on this repository too ([#11](https://github.com/klconsultancy/workflows/issues/11)) ([8d1b722](https://github.com/klconsultancy/workflows/commit/8d1b7221e875dc32d829f8f194dbd690effe8040))


### Bug Fixes

* **claude-review:** deny every tool the review isn't allowed ([#9](https://github.com/klconsultancy/workflows/issues/9)) ([71b80d5](https://github.com/klconsultancy/workflows/commit/71b80d54ec71ca7d3026193615abaa8e37d3fa2c))
* **claude-review:** review every push for real, against the base's rules ([#6](https://github.com/klconsultancy/workflows/issues/6)) ([4816bc1](https://github.com/klconsultancy/workflows/commit/4816bc17480029f3d560c1b8c4c38be8248fa54d))
