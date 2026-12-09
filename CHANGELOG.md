## [0.1.29](https://github.com/timoa/workflow-metrics/compare/v0.1.28...v0.1.29) (2026-12-09)


### Bug Fixes

* **deps:** patch minimatch, ws, cross-spawn advisories via override floors ([#105](https://github.com/timoa/workflow-metrics/issues/105)) ([b4929e2](https://github.com/timoa/workflow-metrics/commit/b4929e228e9dbefaed2bb93ce6cabaeb8574b951))

## [0.1.28](https://github.com/timoa/workflow-metrics/compare/v0.1.27...v0.1.28) (2026-11-27)


### Bug Fixes

* **deps:** patch SvelteKit/adapter-cloudflare advisories, unpin vulnerable yaml in fuzz build ([#103](https://github.com/timoa/workflow-metrics/issues/103)) ([d1859cc](https://github.com/timoa/workflow-metrics/commit/d1859cc33fe911270a2e81732d374eeba569d6c6))

## [0.1.27](https://github.com/timoa/workflow-metrics/compare/v0.1.26...v0.1.27) (2026-11-05)


### Bug Fixes

* **deps:** pin minimatch >=11.0.1 and drop stale audit suppression ([#100](https://github.com/timoa/workflow-metrics/issues/100)) ([91c25be](https://github.com/timoa/workflow-metrics/commit/91c25be5146392136f249b0409ba27e375bbf8c2)), closes [hi#severity](https://github.com/hi/issues/severity)

## [0.1.26](https://github.com/timoa/workflow-metrics/compare/v0.1.25...v0.1.26) (2026-10-25)


### Bug Fixes

* **deps:** update dependency @ai-sdk/mistral to v3.0.70 ([#87](https://github.com/timoa/workflow-metrics/issues/87)) ([53f78fd](https://github.com/timoa/workflow-metrics/commit/53f78fda6704714d9879f9565983cc885438170e))

## [0.1.25](https://github.com/timoa/workflow-metrics/compare/v0.1.24...v0.1.25) (2026-10-24)


### Bug Fixes

* **auth:** allow external redirects required by SvelteKit 3 ([6a06b14](https://github.com/timoa/workflow-metrics/commit/6a06b14e5a7ac2f7bb7af13f8d2a84c9867e4a62))
* **deps:** clear 32 high/critical advisories found by TIM-450 audit ([9fcf8da](https://github.com/timoa/workflow-metrics/commit/9fcf8da7db430892a76252bcda65ec7cc185b7b5))
* **deps:** patch 10 advisories (2 critical tinypool, high zod/undici, SvelteKit 3, Vitest 4) ([722a90a](https://github.com/timoa/workflow-metrics/commit/722a90acbf3c48831c6b915ae9ce7d0fd4e1005e))

## [0.1.24](https://github.com/timoa/workflow-metrics/compare/v0.1.23...v0.1.24) (2026-06-28)


### Bug Fixes

* **deps:** address TIM-44 moderate vulnerabilities from TIM-37 audit ([73c3db9](https://github.com/timoa/workflow-metrics/commit/73c3db95736b09c00a0c4a8082842e723472e1c5))
* **deps:** scope brace-expansion override to minimatch paths ([d96c63d](https://github.com/timoa/workflow-metrics/commit/d96c63d2137b4b6a27d78deb07cf076c3585548d))

## [0.1.23](https://github.com/timoa/workflow-metrics/compare/v0.1.22...v0.1.23) (2026-06-22)


### Bug Fixes

* **deps:** patch high-severity vulnerabilities (ws, undici, vite) ([9ee9a87](https://github.com/timoa/workflow-metrics/commit/9ee9a8709e9d7a01d91baddb8959ce3c997792a2)), closes [hi#severity](https://github.com/hi/issues/severity)
* **deps:** update dependency yaml to v2.9.0 ([f4d6417](https://github.com/timoa/workflow-metrics/commit/f4d64177d2906ed1eebd12fafe6641247d8132d7))

## [0.1.22](https://github.com/timoa/workflow-metrics/compare/v0.1.21...v0.1.22) (2026-06-13)


### Bug Fixes

* **build:** migrate pnpm config to pnpm-workspace.yaml ([e3b8475](https://github.com/timoa/workflow-metrics/commit/e3b8475ac680428aacf517bd0cd4340d0bb04719))
* **deps:** override esbuild to 0.28.1 (GHSA-gv7w-rqvm-qjhr) ([551c2a2](https://github.com/timoa/workflow-metrics/commit/551c2a21d2f332184aa924199f66038cfcf1dd23))

## [0.1.21](https://github.com/timoa/workflow-metrics/compare/v0.1.20...v0.1.21) (2026-06-12)


### Bug Fixes

* **deps:** clear vitest critical and devalue high vulnerabilities ([7b6a89d](https://github.com/timoa/workflow-metrics/commit/7b6a89d6bae109dbfe11a5fe2b1db7091c94570d))

## [0.1.20](https://github.com/timoa/workflow-metrics/compare/v0.1.19...v0.1.20) (2026-05-05)


### Bug Fixes

* **deps:** fix high vulnerabilities ([bc3f228](https://github.com/timoa/workflow-metrics/commit/bc3f2289d8356298043db764c8e7cfd5e6cab665))

## [0.1.19](https://github.com/timoa/workflow-metrics/compare/v0.1.18...v0.1.19) (2026-03-17)


### Bug Fixes

* **config:** add config file to choose the Mistral model [#110](https://github.com/timoa/workflow-metrics/issues/110) ([7558e21](https://github.com/timoa/workflow-metrics/commit/7558e21ca1461941079f09fa809611188daabf5e))
* **config:** fix nitpick comments from CodeRabbit [#110](https://github.com/timoa/workflow-metrics/issues/110) ([a74251c](https://github.com/timoa/workflow-metrics/commit/a74251cda772491f93d7328767878429ba400f73))
* **config:** fix tests and use Mistral Small 4 by default [#110](https://github.com/timoa/workflow-metrics/issues/110) ([52ab1e0](https://github.com/timoa/workflow-metrics/commit/52ab1e076e448eac43c48a2751c4686dee99aae3))
* **config:** handling the case where local override file has invalid structure [#110](https://github.com/timoa/workflow-metrics/issues/110) ([1161deb](https://github.com/timoa/workflow-metrics/commit/1161debdba0cc14ea2c5b01f7a8407cb6c081732))
* **deps:** fix dependency vulnerabilities ([4399afa](https://github.com/timoa/workflow-metrics/commit/4399afa5b90461585e000d6a185825dbc6c8fb80))
* **tests:** fix tests on the app config [#110](https://github.com/timoa/workflow-metrics/issues/110) ([d83d7b0](https://github.com/timoa/workflow-metrics/commit/d83d7b0ce93f7f7ace33004464568e55396fba9a))

## [0.1.18](https://github.com/timoa/workflow-metrics/compare/v0.1.17...v0.1.18) (2026-03-11)


### Bug Fixes

* **workflow:** add missing test cases [#29](https://github.com/timoa/workflow-metrics/issues/29) ([8986057](https://github.com/timoa/workflow-metrics/commit/898605767cff9ba9edb279ef0f69696129a1c7d8))
* **workflow:** hide the reusable workflows from the metrics [#29](https://github.com/timoa/workflow-metrics/issues/29) ([33a831a](https://github.com/timoa/workflow-metrics/commit/33a831aa5bc85f751f157e511edd617edc23fa8a))

## [0.1.17](https://github.com/timoa/workflow-metrics/compare/v0.1.16...v0.1.17) (2026-03-10)


### Bug Fixes

* **dora:** fix a few issues on DORA metrics [#37](https://github.com/timoa/workflow-metrics/issues/37) ([f59cb1d](https://github.com/timoa/workflow-metrics/commit/f59cb1d1531f8d76b7d5ec10f0705777ed02d638))
* **dora:** fix issues on DORA ([a966d6a](https://github.com/timoa/workflow-metrics/commit/a966d6ab2b20949cc93faff6acce84ddadb3c5cb))
* **dora:** fix typo ([d23ec96](https://github.com/timoa/workflow-metrics/commit/d23ec96d47c0b3835c04414ca1ed4686bb9725e5))
* **dora:** select production workflows for DORA metrics [#37](https://github.com/timoa/workflow-metrics/issues/37) ([ef019d0](https://github.com/timoa/workflow-metrics/commit/ef019d0cb73ad02639ac6a1c87aa7013d5d79cc2))

## [0.1.16](https://github.com/timoa/workflow-metrics/compare/v0.1.15...v0.1.16) (2026-03-03)


### Bug Fixes

* **deps:** update dependency @supabase/ssr to v0.8.0 ([706b81e](https://github.com/timoa/workflow-metrics/commit/706b81e1194d9d3a245f885fa2dd4f4e73c3059e))

## [0.1.15](https://github.com/timoa/workflow-metrics/compare/v0.1.14...v0.1.15) (2026-03-03)


### Bug Fixes

* **deps:** fix the Zod version and pnpm-lock.yaml file ([44ba143](https://github.com/timoa/workflow-metrics/commit/44ba143ea3340e31c754af38a4402c3ed12dba25))
* **deps:** update dependency zod to v4 ([8391a81](https://github.com/timoa/workflow-metrics/commit/8391a81838f0b0eddcf4b388d365951fb838ec36))

## [0.1.14](https://github.com/timoa/workflow-metrics/compare/v0.1.13...v0.1.14) (2026-03-03)


### Bug Fixes

* **deps:** pin all the version in workflows and package.json ([b99374f](https://github.com/timoa/workflow-metrics/commit/b99374f18e3b2134b6b467dfd4553f35f3d12539))

## [0.1.13](https://github.com/timoa/workflow-metrics/compare/v0.1.12...v0.1.13) (2026-03-02)


### Bug Fixes

* **cicd:** enforce filtering egress traffic ([93637ce](https://github.com/timoa/workflow-metrics/commit/93637cee79f658111c32adfa53d7eed73147b7fc))

## [0.1.12](https://github.com/timoa/workflow-metrics/compare/v0.1.11...v0.1.12) (2026-03-02)


### Bug Fixes

* **db:**  fix function public.update_updated_at_column has a role mutable search_path ([3e5ce7e](https://github.com/timoa/workflow-metrics/commit/3e5ce7ee0622789f788052acf40f5431ca457fa6))

## [0.1.11](https://github.com/timoa/workflow-metrics/compare/v0.1.10...v0.1.11) (2026-03-02)


### Bug Fixes

* **docs:** update README to mention Workflow Editor ([f204043](https://github.com/timoa/workflow-metrics/commit/f204043b67cc1faede91db2cc5f6793dd72d42f0))

## [0.1.10](https://github.com/timoa/workflow-metrics/compare/v0.1.9...v0.1.10) (2026-03-01)


### Bug Fixes

* **login:** fix login icons ([a8e90a6](https://github.com/timoa/workflow-metrics/commit/a8e90a6f4518677e5eca716c46238a19fcdeae38))

## [0.1.9](https://github.com/timoa/workflow-metrics/compare/v0.1.8...v0.1.9) (2026-03-01)


### Bug Fixes

* **login:** redesign the login page ([b8207d2](https://github.com/timoa/workflow-metrics/commit/b8207d2b9ff819d4ca0efc7c81d1f7280de1c761))

## [0.1.8](https://github.com/timoa/workflow-metrics/compare/v0.1.7...v0.1.8) (2026-03-01)


### Bug Fixes

* **workflow:** remove unused lib ([640c2d7](https://github.com/timoa/workflow-metrics/commit/640c2d7607409816037b7d201956008b2392cdc7))

## [0.1.7](https://github.com/timoa/workflow-metrics/compare/v0.1.6...v0.1.7) (2026-02-28)


### Bug Fixes

* **flowchart:** fix an issue with FlowChart + update README ([2c179dd](https://github.com/timoa/workflow-metrics/commit/2c179dd207b5bfa153a1ec2b3208ba7db670f548))

## [0.1.6](https://github.com/timoa/workflow-metrics/compare/v0.1.5...v0.1.6) (2026-02-28)


### Bug Fixes

* **deps:** update dependency ai to v6 ([2b72aad](https://github.com/timoa/workflow-metrics/commit/2b72aad98416098e0845600eb0a7ef3b6eff72d1))
* **deps:** update to AI v6 and AI SDK Mistral v3 ([916c1a8](https://github.com/timoa/workflow-metrics/commit/916c1a8d6fa6ccf573213b4ca0728e9b80856b96))

## [0.1.5](https://github.com/timoa/workflow-metrics/compare/v0.1.4...v0.1.5) (2026-02-28)


### Bug Fixes

* **deps:** update dependency @octokit/rest to v22 ([012ac9b](https://github.com/timoa/workflow-metrics/commit/012ac9bcc0b17528aada1927c38693cfdb60d71d))

## [0.1.4](https://github.com/timoa/workflow-metrics/compare/v0.1.3...v0.1.4) (2026-02-28)


### Bug Fixes

* **cicd:** fix deploy workflow with missing Cloudflare ENV vars ([7d0c7ef](https://github.com/timoa/workflow-metrics/commit/7d0c7efb2e0118b679362ae80ae27665d3c5679a))

## [0.1.3](https://github.com/timoa/workflow-metrics/compare/v0.1.2...v0.1.3) (2026-02-28)


### Bug Fixes

* **workflow:** fix the workflow dashboard loading ([c5ff2d4](https://github.com/timoa/workflow-metrics/commit/c5ff2d44ac8b9f750f21acdbae2764fe223f9292))

## [0.1.2](https://github.com/timoa/workflow-metrics/compare/v0.1.1...v0.1.2) (2026-02-28)


### Bug Fixes

* **deps:** fix vulnerabilities [#7](https://github.com/timoa/workflow-metrics/issues/7) ([8059f2d](https://github.com/timoa/workflow-metrics/commit/8059f2d0908b76c24b14845be37e89261f949ed7))

## [0.1.1](https://github.com/timoa/workflow-metrics/compare/v0.1.0...v0.1.1) (2026-02-28)


### Bug Fixes

* **cicd:** fix the deploy workflow ([c15b3fb](https://github.com/timoa/workflow-metrics/commit/c15b3fbe8e26cf17b522255cbdc55d6ad0d58e49))

# [0.1.0](https://github.com/timoa/workflow-metrics/compare/v0.0.1...v0.1.0) (2026-02-28)


### Bug Fixes

* **ai:** change the default commit message + PR title ([d32a4d0](https://github.com/timoa/workflow-metrics/commit/d32a4d00d4a7edfbdcd48dc1fbfa11279d6ff788))
* **auth:** fix the GitHub auth and AI optimisation PR ([00bac71](https://github.com/timoa/workflow-metrics/commit/00bac710769d3efb40fd8c8bcc32a3dccaa63cfa))
* **cicd:** add the workflows to deploy the app ([b14fde0](https://github.com/timoa/workflow-metrics/commit/b14fde088398254f7a5174de3b4ae1cb9d4a08cd))
* **deps:** fix ESLint minimatch vulnerability ([7bf0cdb](https://github.com/timoa/workflow-metrics/commit/7bf0cdb89292073a8eebf6a95cc0e747da1f5a50))
* **deps:** fix minimatch vulnerability ([0a36b60](https://github.com/timoa/workflow-metrics/commit/0a36b6079c2d2dac20fe6365986ade83c418cfd6))
* **deps:** update the pnpm-lock file ([3fdcfc2](https://github.com/timoa/workflow-metrics/commit/3fdcfc236f71e5f0dc64759e5462f614e86aeec8))
* **lint:** fix eslint issues ([00db6fd](https://github.com/timoa/workflow-metrics/commit/00db6fdc9b2190d1a1db6cb80e1ba8f3bb9870ef))
* **lint:** fix lint issues ([2437851](https://github.com/timoa/workflow-metrics/commit/24378518da20d4d1b2c2021d07a10f1d159d1bf3))
* **settings:** fix list of GitHub orgs in the settings ([b246f73](https://github.com/timoa/workflow-metrics/commit/b246f7322b876457a799b4e2e3f8c061cb1967bc))
* **test:** add missing test commands ([d9c091d](https://github.com/timoa/workflow-metrics/commit/d9c091d72d5a62d2bfd4701f35ad80b9a5748432))
* **tests:** add missing test + code coverage ([bb981ae](https://github.com/timoa/workflow-metrics/commit/bb981ae05083e251b9c29fd27c9779e768658612))
* **ui:** improve the AI optimisation UI + add history for the results ([1ff8f77](https://github.com/timoa/workflow-metrics/commit/1ff8f7773d54bbd6af63a6b713cc46265a1e3299))
* **ui:** improve UI ([122ccee](https://github.com/timoa/workflow-metrics/commit/122ccee930911d17de46cbecb8bfed3849daa70a))
* **ui:** refactor the dashboard + add Workflow flowchart ([60e4539](https://github.com/timoa/workflow-metrics/commit/60e45391dcff808f058bbd9aef2c6555ada8f85f))
* **ui:** update the color system ([499e9a7](https://github.com/timoa/workflow-metrics/commit/499e9a702a3535401021d1590832add3a1495c85))
* **workflow-detail:** fix the load of the page in the bottom ([2f009bd](https://github.com/timoa/workflow-metrics/commit/2f009bda63a491b2bfee9f576ab3b0275cd1a90d))
* **workflows:** add pagination for the recent runs ([e543895](https://github.com/timoa/workflow-metrics/commit/e5438955d2e36c022bfa8c5460a32926e1f23f01))


### Features

* **cache:** add caching support + multiple improvements ([850a12e](https://github.com/timoa/workflow-metrics/commit/850a12e19231ea62c8f41a76b0e66f9e44ccc478))
* dashboard performance & UX — SWR, tiered loading, SSE progress ([0eb6191](https://github.com/timoa/workflow-metrics/commit/0eb619148b5147f83cb59edce77a358a48b4c609))
* **metrics:** add the billable hours based on the runner type (estimate) + more charts ([76ba694](https://github.com/timoa/workflow-metrics/commit/76ba694399d3368b1f3dd4c6b4627d81fbfc5656))
