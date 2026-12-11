## [24.0.1](https://github.com/xItsSky/nx-sonar/compare/v24.0.0...v24.0.1) (2026-12-11)

### Bug Fixes

* **deps:** bump the nx group with 8 updates ([#43](https://github.com/xItsSky/nx-sonar/issues/43)) ([d6a7198](https://github.com/xItsSky/nx-sonar/commit/d6a7198660d88073c75dc71c5d3d6fe5a44f1278))

## [24.0.0](https://github.com/xItsSky/nx-sonar/compare/v23.0.2...v24.0.0) (2026-11-16)

### ⚠ BREAKING CHANGES

* **nx-sonar:** the plugin now requires @nx/devkit ^24.0.0 and Node
22.12.0 or later. Node 22.12 is the floor because sonarqube-scanner 5 is
ESM-only while this package ships CommonJS, so loading it needs a Node
with require(esm) support. Workspaces on Nx 23 or Node 20 should stay on
the plugin's 23.x line.

### Features

* **nx-sonar:** support nx 24 and clear dependency advisories ([#39](https://github.com/xItsSky/nx-sonar/issues/39)) ([fbd7d91](https://github.com/xItsSky/nx-sonar/commit/fbd7d91e5975ed5fe5089f52d744528af4b89ae0))

## [23.0.2](https://github.com/xItsSky/nx-sonar/compare/v23.0.1...v23.0.2) (2026-09-28)

### Bug Fixes

* **deps:** pin patched adm-zip and smol-toml via overrides ([#21](https://github.com/xItsSky/nx-sonar/issues/21)) ([9451612](https://github.com/xItsSky/nx-sonar/commit/9451612c63942be7115d59a2e5c9a1530f4cc237))

## [23.0.1](https://github.com/xItsSky/nx-sonar/compare/v23.0.0...v23.0.1) (2026-09-03)

### Bug Fixes

* **coverage:** emit lcov report for codecov ([#18](https://github.com/xItsSky/nx-sonar/issues/18)) ([bb246e7](https://github.com/xItsSky/nx-sonar/commit/bb246e70cdb3b3331c46fc610555edd39149999d))

## [23.0.0](https://github.com/xItsSky/nx-sonar/compare/v22.0.2...v23.0.0) (2026-07-07)

### ⚠ BREAKING CHANGES

* **nx-sonar:** @itssky/nx-sonar 23.x requires Nx 23 (@nx/devkit ^23).

### Features

* **nx-sonar:** support nx 23 ([#12](https://github.com/xItsSky/nx-sonar/issues/12)) ([f97f0dc](https://github.com/xItsSky/nx-sonar/commit/f97f0dc346004e96b9eda981db09a9dbbdfa1c16)), closes [#11](https://github.com/xItsSky/nx-sonar/issues/11)

## [22.0.2](https://github.com/xItsSky/nx-sonar/compare/v22.0.1...v22.0.2) (2026-07-06)

### Bug Fixes

* **nx-sonar-e2e:** make sample lib generation self-contained ([#9](https://github.com/xItsSky/nx-sonar/issues/9)) ([2607635](https://github.com/xItsSky/nx-sonar/commit/2607635d40f3ebf3e98240f8cea906273c843164))

## [22.0.1](https://github.com/xItsSky/nx-sonar/compare/v22.0.0...v22.0.1) (2026-07-06)

### Bug Fixes

* **nx-sonar:** stop executor schema defaults from shadowing nx.json config ([#8](https://github.com/xItsSky/nx-sonar/issues/8)) ([e4d4c00](https://github.com/xItsSky/nx-sonar/commit/e4d4c008a662ebff1a9bdd36c7db8a372466a117))

## [22.0.0](https://github.com/xItsSky/nx-sonar/compare/v21.0.0...v22.0.0) (2026-07-03)

### ⚠ BREAKING CHANGES

* **nx-sonar:** @nx/devkit peer dependency is now ^22.0.0; nx 23+
workspaces must wait for the matching 23.x release.

Co-authored-by: Claude Code <noreply@anthropic.com>

### Features

* **nx-sonar:** align plugin major version with supported nx major ([#6](https://github.com/xItsSky/nx-sonar/issues/6)) ([472f62f](https://github.com/xItsSky/nx-sonar/commit/472f62f15c34ab57fd3fc92a68ec13e58bc77d9c))

### Bug Fixes

* **nx-sonar:** send token as sonar.login for SonarQube <= 9.x servers ([#5](https://github.com/xItsSky/nx-sonar/issues/5)) ([4b3b1c7](https://github.com/xItsSky/nx-sonar/commit/4b3b1c7ca29cf6b84a52001044f8260f0e9c1f0b))

## 1.0.0 (2026-05-13)

### Features

* initialize nx sonar plugin ([71a1f7e](https://github.com/xItsSky/nx-sonar/commit/71a1f7ebd87345a7f27c81269616fdeb1ac8ac19))

### Bug Fixes

* **nx-sonar-e2e:** do not pre-create workspace dir before create-nx-workspace ([#1](https://github.com/xItsSky/nx-sonar/issues/1)) ([e9ba3a8](https://github.com/xItsSky/nx-sonar/commit/e9ba3a84a405e768b77b9c4b99179cebaa6a71b5))
