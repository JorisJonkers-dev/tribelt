# Changelog

## [0.12.3](https://github.com/JorisJonkers-dev/tribelt/compare/v0.12.2...v0.12.3) (2026-12-31)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#72](https://github.com/JorisJonkers-dev/tribelt/issues/72)) ([fe58f40](https://github.com/JorisJonkers-dev/tribelt/commit/fe58f409a3766ec8f09dce3f1b418ee62f968d88))
* **deps:** update minor and patch dependencies ([#102](https://github.com/JorisJonkers-dev/tribelt/issues/102)) ([a6b0a95](https://github.com/JorisJonkers-dev/tribelt/commit/a6b0a954c3961c85ffb263fa956b443545e04074))
* **deps:** update minor and patch dependencies ([#71](https://github.com/JorisJonkers-dev/tribelt/issues/71)) ([a9b5994](https://github.com/JorisJonkers-dev/tribelt/commit/a9b59943a07f7f348fceb7a30833715d9c7667aa))
* **deps:** update minor and patch dependencies ([#94](https://github.com/JorisJonkers-dev/tribelt/issues/94)) ([3eeb5cc](https://github.com/JorisJonkers-dev/tribelt/commit/3eeb5cc198ddbe25c0944b0caf5faf6f49df8e48))
* **deps:** update minor and patch dependencies ([#98](https://github.com/JorisJonkers-dev/tribelt/issues/98)) ([cff73d4](https://github.com/JorisJonkers-dev/tribelt/commit/cff73d41267e1ead8d3ba8a727ccc7b5b5a70f4f))

## [0.12.2](https://github.com/JorisJonkers-dev/tribelt/compare/v0.12.1...v0.12.2) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#69](https://github.com/JorisJonkers-dev/tribelt/issues/69)) ([741cdd7](https://github.com/JorisJonkers-dev/tribelt/commit/741cdd788bf6da283623565c067609bda774fc6c))

## [0.12.1](https://github.com/JorisJonkers-dev/tribelt/compare/v0.12.0...v0.12.1) (2026-11-10)


### Bug Fixes

* **deps:** update minor and patch dependencies ([#43](https://github.com/JorisJonkers-dev/tribelt/issues/43)) ([a1997d8](https://github.com/JorisJonkers-dev/tribelt/commit/a1997d828caeaa86f099df5a8d36523d109f3891))

## [0.12.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.11.0...v0.12.0) (2026-10-23)


### Features

* **stats:** export everything the mirror records, except secrets ([#39](https://github.com/JorisJonkers-dev/tribelt/issues/39)) ([20d18d6](https://github.com/JorisJonkers-dev/tribelt/commit/20d18d652dc672897423a3320bb057a77eb78903))

## [0.11.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.10.0...v0.11.0) (2026-10-21)


### Features

* the images lock records the image's software version, through the shared lock step ([#37](https://github.com/JorisJonkers-dev/tribelt/issues/37)) ([2af8bc2](https://github.com/JorisJonkers-dev/tribelt/commit/2af8bc2efa8f0f06268740465c81411aa8f26930))

## [0.10.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.9.0...v0.10.0) (2026-10-16)


### Features

* sign in to Postgres with the rotating login the edge derives ([#33](https://github.com/JorisJonkers-dev/tribelt/issues/33)) ([8f298f0](https://github.com/JorisJonkers-dev/tribelt/commit/8f298f061c4949701a3fb56cb375dc1a0c1712e8))

## [0.9.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.8.2...v0.9.0) (2026-10-16)


### Features

* let the Vault policy job generate the session and visitor keys ([#30](https://github.com/JorisJonkers-dev/tribelt/issues/30)) ([af6f02f](https://github.com/JorisJonkers-dev/tribelt/commit/af6f02f6d467d45d259c0d710415395e25fa942a))

## [0.8.2](https://github.com/JorisJonkers-dev/tribelt/compare/v0.8.1...v0.8.2) (2026-10-15)


### Bug Fixes

* leave out the search-console keys Vault does not hold ([#28](https://github.com/JorisJonkers-dev/tribelt/issues/28)) ([973c3c9](https://github.com/JorisJonkers-dev/tribelt/commit/973c3c9a305b1d94184d307a75c4bdab8ebe6cd9))

## [0.8.1](https://github.com/JorisJonkers-dev/tribelt/compare/v0.8.0...v0.8.1) (2026-10-15)


### Bug Fixes

* let Publish Fragment take the release's own commit ([#25](https://github.com/JorisJonkers-dev/tribelt/issues/25)) ([42fabf5](https://github.com/JorisJonkers-dev/tribelt/commit/42fabf5a4a9f2ff1db3f8ed628111e78379da318))

## [0.8.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.7.0...v0.8.0) (2026-10-15)


### Features

* publish an Intent Fragment as the Project tribelt ([#23](https://github.com/JorisJonkers-dev/tribelt/issues/23)) ([383ff3d](https://github.com/JorisJonkers-dev/tribelt/commit/383ff3dbf30cc082b9acdbedcece353e34fa2f95))

## [0.7.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.6.0...v0.7.0) (2026-10-01)


### Features

* **site:** larger test-site bar and pill, served only to people browsing ([#16](https://github.com/JorisJonkers-dev/tribelt/issues/16)) ([4b3799e](https://github.com/JorisJonkers-dev/tribelt/commit/4b3799e0e020d4efcb70a8ec2357028503face5d))

## [0.6.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.5.0...v0.6.0) (2026-10-01)


### Features

* **auth:** local accounts with live roles from auth-api and tribelt-only sign-out ([#14](https://github.com/JorisJonkers-dev/tribelt/issues/14)) ([7b1c22f](https://github.com/JorisJonkers-dev/tribelt/commit/7b1c22f5c1857d685d7e3c8af81fc57d6d527425))

## [0.5.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.4.0...v0.5.0) (2026-10-01)


### Features

* **stats:** admin Integrations page for Search Console, Bing, IndexNow and Cloudflare ([#11](https://github.com/JorisJonkers-dev/tribelt/issues/11)) ([051688f](https://github.com/JorisJonkers-dev/tribelt/commit/051688f782264bae144bbe349713da50c2ec7523))

## [0.4.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.3.0...v0.4.0) (2026-10-01)


### Features

* **stats:** dark redesign with resource tracking, App Version and release tags ([#9](https://github.com/JorisJonkers-dev/tribelt/issues/9)) ([9c62aef](https://github.com/JorisJonkers-dev/tribelt/commit/9c62aef629c8223488448abd5cedd0f6f3b46a2b))

## [0.3.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.2.0...v0.3.0) (2026-10-01)


### Features

* **site:** design pass, dismissible notice pill and a release-PR Content Release gate ([#7](https://github.com/JorisJonkers-dev/tribelt/issues/7)) ([24898cd](https://github.com/JorisJonkers-dev/tribelt/commit/24898cd2e2c3ecea256ea00d255b268849dc9286))

## [0.2.0](https://github.com/JorisJonkers-dev/tribelt/compare/v0.1.0...v0.2.0) (2026-10-01)


### Features

* **site:** redesign the public pages after tribelt.nl ([#5](https://github.com/JorisJonkers-dev/tribelt/issues/5)) ([7154c92](https://github.com/JorisJonkers-dev/tribelt/commit/7154c920ac489a6d2807fc6ca3c67786785b049c))

## 0.1.0 (2026-09-30)

First release, tagged and published by hand before release-please took over.
