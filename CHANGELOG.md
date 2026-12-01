## [0.7.6](https://github.com/sot1986/appsync-precognition/compare/v0.7.5...v0.7.6) (2026-12-01)


### Bug Fixes

* **rules:** avoid Infinity defaults in betweenRule ([d7c7078](https://github.com/sot1986/appsync-precognition/commit/d7c70785e2145d1f06406c700315aafca789597f))

## [0.7.5](https://github.com/sot1986/appsync-precognition/compare/v0.7.4...v0.7.5) (2026-08-03)


### Bug Fixes

* **middy:** normalize validation error path to dot-separated string ([b7808c1](https://github.com/sot1986/appsync-precognition/commit/b7808c1780e5c56b21a91e7ff0e908e5a114613e))

## [0.7.4](https://github.com/sot1986/appsync-precognition/compare/v0.7.3...v0.7.4) (2026-08-03)


### Bug Fixes

* **middy:** remove non-appsync event branch and enforce appsync event structure ([8554df8](https://github.com/sot1986/appsync-precognition/commit/8554df891d5157fe19a5d11aeabde36fad84d7a8))

## [0.7.3](https://github.com/sot1986/appsync-precognition/compare/v0.7.2...v0.7.3) (2026-08-03)


### Bug Fixes

* **middy:** align AppSync error type and errorsCount property with VTL template ([fce79cd](https://github.com/sot1986/appsync-precognition/commit/fce79cd06b648ad260049ccbd434254b35fa74db))

## [0.7.2](https://github.com/sot1986/appsync-precognition/compare/v0.7.1...v0.7.2) (2026-08-02)


### Bug Fixes

* **middy:** improve error mapping and handling ([55c1aeb](https://github.com/sot1986/appsync-precognition/commit/55c1aebaa69f0c4f333d80d255766ad7afb048a2))

# [0.7.0](https://github.com/sot1986/appsync-precognition/compare/v0.6.3...v0.7.0) (2026-08-02)


### Features

* **middy:** add Middy middleware integration for AppSync and Precognition ([f4ddcda](https://github.com/sot1986/appsync-precognition/commit/f4ddcdaaed55df139d167421f7001f16059da987))

## [0.6.3](https://github.com/sot1986/appsync-precognition/compare/v0.6.2...v0.6.3) (2026-06-11)


### Bug Fixes

* make more robust :attr replacing in error messages ([39e2a24](https://github.com/sot1986/appsync-precognition/commit/39e2a24daee22bbe01b6c3361034ce9f10df7966))

## [0.6.2](https://github.com/sot1986/appsync-precognition/compare/v0.6.1...v0.6.2) (2026-06-11)


### Bug Fixes

* compare dates as simple strings ([b4fd3c5](https://github.com/sot1986/appsync-precognition/commit/b4fd3c5a209a1d766dbbe8dcf3bf29d5be2bd3aa))
* merge with deployed version ([f2af59e](https://github.com/sot1986/appsync-precognition/commit/f2af59eba8e7a9348476983d420aaa0f2c1c9751))

## [0.6.1](https://github.com/sot1986/appsync-precognition/compare/v0.6.0...v0.6.1) (2026-06-04)


### Bug Fixes

* merge with deployed step ([2eeada3](https://github.com/sot1986/appsync-precognition/commit/2eeada32ecd8dbb60f901229b4ece1d9b2fd92af))
* simplify switch case for predefined regex rules ([f0e4e7a](https://github.com/sot1986/appsync-precognition/commit/f0e4e7a19f4641af5cdd349ae1a3512e65f3b8df))

# [0.6.0](https://github.com/sot1986/appsync-precognition/compare/v0.5.20...v0.6.0) (2026-06-04)


### Bug Fixes

* ensure getNestedArray is used only when the parent is present ([cdf4561](https://github.com/sot1986/appsync-precognition/commit/cdf456195a3d616801ce2b3574ca0dad5e97fdf6))


### Features

* add unique rule ([476ee79](https://github.com/sot1986/appsync-precognition/commit/476ee79bb13ddbcef70bfdbecc35ed02d94c2581))

## [0.5.20](https://github.com/sot1986/appsync-precognition/compare/v0.5.19...v0.5.20) (2026-06-04)


### Bug Fixes

* augment type definition of NestedKeyOf ([c69cdbb](https://github.com/sot1986/appsync-precognition/commit/c69cdbb9a2a7930514d97bdcd06ac86c36c9d301))
* resolve peer dependency conflict for @aws-appsync/eslint-plugin by downgrading eslint and typescript ([ab2e812](https://github.com/sot1986/appsync-precognition/commit/ab2e81267f5cc058de9e0e483d55ad2bbdbe76c4))
* update node deps ([47821af](https://github.com/sot1986/appsync-precognition/commit/47821af8496c09b56b1dcc0ae40256893ce95292))
* update npm package deps ([a808264](https://github.com/sot1986/appsync-precognition/commit/a808264438533b9c877570e7956673066b0134b0))

## [0.5.19](https://github.com/sot1986/appsync-precognition/compare/v0.5.18...v0.5.19) (2026-05-12)


### Bug Fixes

* update regex error message ([7198f6c](https://github.com/sot1986/appsync-precognition/commit/7198f6c2c056d0033d6258d27ec8be14c5067d76))

## [0.5.18](https://github.com/sot1986/appsync-precognition/compare/v0.5.17...v0.5.18) (2026-05-12)


### Bug Fixes

* change bundling strategy ([9491e9c](https://github.com/sot1986/appsync-precognition/commit/9491e9c06d618bb4cc78f16cde7f34b8047b6c1b))

## [0.5.17](https://github.com/sot1986/appsync-precognition/compare/v0.5.16...v0.5.17) (2026-05-12)


### Bug Fixes

* prevent shadowing on regex rules ([e071188](https://github.com/sot1986/appsync-precognition/commit/e07118817110a7c837be91984efe94bf585b63e5))

## [0.5.16](https://github.com/sot1986/appsync-precognition/compare/v0.5.15...v0.5.16) (2026-05-12)


### Bug Fixes

* update regex rule ([d615e7f](https://github.com/sot1986/appsync-precognition/commit/d615e7f60af076b770b33f1858e64de1adcc5d5b))

## [0.5.15](https://github.com/sot1986/appsync-precognition/compare/v0.5.14...v0.5.15) (2026-05-12)


### Bug Fixes

* use of validationError utility functions ([33d795a](https://github.com/sot1986/appsync-precognition/commit/33d795ac29f7005ca0a7ae9629ab29e93521d039))

## [0.5.14](https://github.com/sot1986/appsync-precognition/compare/v0.5.13...v0.5.14) (2026-05-11)


### Bug Fixes

* add custom validation helpers ([afb44cb](https://github.com/sot1986/appsync-precognition/commit/afb44cb1d212f1734d98dfcdb0fde00cc57177af))
* merged with latest release ([30c973d](https://github.com/sot1986/appsync-precognition/commit/30c973dcbb561cbcc7723a8a127a5fd86e180554))

## [0.5.13](https://github.com/sot1986/appsync-precognition/compare/v0.5.12...v0.5.13) (2026-04-30)


### Bug Fixes

* improve sometimes as per JS runtime constraint ([70abb44](https://github.com/sot1986/appsync-precognition/commit/70abb44949dd72e2dda77c2bb3afa0d11fe0d876))
* merge with main origin ([3a02973](https://github.com/sot1986/appsync-precognition/commit/3a0297391e58f135ad14d74467c96a5de9379e31))

## [0.5.12](https://github.com/sot1986/appsync-precognition/compare/v0.5.11...v0.5.12) (2026-04-17)


### Bug Fixes

* improve NestedKeyOf to handle partials ([41505c3](https://github.com/sot1986/appsync-precognition/commit/41505c31e6c872a80f8749b0a94f1faa03891e28))

## [0.5.11](https://github.com/sot1986/appsync-precognition/compare/v0.5.10...v0.5.11) (2026-03-19)


### Bug Fixes

* remove any contraint to have best autocompletion ([64461f7](https://github.com/sot1986/appsync-precognition/commit/64461f76fc678728040a69f46e9ea1b24e97a96a))

## [0.5.10](https://github.com/sot1986/appsync-precognition/compare/v0.5.9...v0.5.10) (2026-03-19)


### Bug Fixes

* add support for multiple wildcard in same validation rule ([f321e98](https://github.com/sot1986/appsync-precognition/commit/f321e98ce2222b637332c4c239ef5ffe552701bf))
* merge with local changes ([bb470c6](https://github.com/sot1986/appsync-precognition/commit/bb470c6dc224c275a8f71ea74f71a4d202e90348))

## [0.5.9](https://github.com/sot1986/appsync-precognition/compare/v0.5.8...v0.5.9) (2026-01-09)


### Bug Fixes

* add testing for assertValidated ([a32f026](https://github.com/sot1986/appsync-precognition/commit/a32f026dfaa900a3768766b22dd11a7461c9245f))

## [0.5.8](https://github.com/sot1986/appsync-precognition/compare/v0.5.7...v0.5.8) (2026-01-09)


### Bug Fixes

* prevent updating context args ([c358bce](https://github.com/sot1986/appsync-precognition/commit/c358bce8115753b1d60843897749cb267b806630))

## [0.5.7](https://github.com/sot1986/appsync-precognition/compare/v0.5.6...v0.5.7) (2026-01-09)


### Bug Fixes

* Merge branch 'main' of github.com:sot1986/appsync-precognition ([46a6e6e](https://github.com/sot1986/appsync-precognition/commit/46a6e6e9802739472bdc843ad14a291f4bc2db42))
* redefine types for localize function ([e99360c](https://github.com/sot1986/appsync-precognition/commit/e99360cbc070148ab56eb696fb34dc5ea3f7b69d))

## [0.5.6](https://github.com/sot1986/appsync-precognition/compare/v0.5.5...v0.5.6) (2026-01-09)


### Bug Fixes

* update generics ([525004e](https://github.com/sot1986/appsync-precognition/commit/525004e64cf9ba0acbbaf1c8a71d9217cdc86525))

## [0.5.5](https://github.com/sot1986/appsync-precognition/compare/v0.5.4...v0.5.5) (2026-01-08)


### Bug Fixes

* remove DefineRecord helper ([746d857](https://github.com/sot1986/appsync-precognition/commit/746d8577846549e4870bd74287f5dacd421bbaa4))

## [0.5.4](https://github.com/sot1986/appsync-precognition/compare/v0.5.3...v0.5.4) (2026-01-08)


### Bug Fixes

* update index.ts to update needed types ([20f2df0](https://github.com/sot1986/appsync-precognition/commit/20f2df0918a8d035979351bc505a7307727974d0))

## [0.5.3](https://github.com/sot1986/appsync-precognition/compare/v0.5.2...v0.5.3) (2026-01-07)


### Bug Fixes

* update Readme.md with minimal validation ([2e2a431](https://github.com/sot1986/appsync-precognition/commit/2e2a43115b7c1696222e15cf2b5c1de98bcf0f8f))

## [0.5.2](https://github.com/sot1986/appsync-precognition/compare/v0.5.1...v0.5.2) (2026-01-07)


### Bug Fixes

* remove dist files from git tree ([9996f9e](https://github.com/sot1986/appsync-precognition/commit/9996f9e1ae74c3316cf58148d75735bcc8eff709))

## [0.5.1](https://github.com/sot1986/appsync-precognition/compare/v0.5.0...v0.5.1) (2026-01-07)


### Bug Fixes

* add translation for array attributes ([5e4397e](https://github.com/sot1986/appsync-precognition/commit/5e4397e4f5bc7418a7c8f7d6161191e0b7080643))

# [0.5.0](https://github.com/sot1986/appsync-precognition/compare/v0.4.1...v0.5.0) (2026-01-07)


### Features

* add localization for errors and attributes ([35b15de](https://github.com/sot1986/appsync-precognition/commit/35b15dec64dab4dd90c1612546cee6d831e95ce4))
* Merge branch 'main' of github.com:sot1986/appsync-precognition ([4e143d0](https://github.com/sot1986/appsync-precognition/commit/4e143d02304ac9131e096244673d1b2f8d686231))

## [0.4.1](https://github.com/sot1986/appsync-precognition/compare/v0.4.0...v0.4.1) (2026-01-06)


### Bug Fixes

* update api to handle custom attribute names ([da56dcc](https://github.com/sot1986/appsync-precognition/commit/da56dccee7acdb098f305b13b7a7389754c74c6c))

# [0.4.0](https://github.com/sot1986/appsync-precognition/compare/v0.3.3...v0.4.0) (2026-01-06)


### Features

* handle custom baseError messages ([a7e0246](https://github.com/sot1986/appsync-precognition/commit/a7e02464b1d1607b67ea89b8352e72e8faeceaae))
* update api to handle custom baseErrors messages ([331f3db](https://github.com/sot1986/appsync-precognition/commit/331f3db9dabb5e179e0efe2f2a11f3f3b9319852))

## [0.3.3](https://github.com/sot1986/appsync-precognition/compare/v0.3.2...v0.3.3) (2026-01-05)


### Bug Fixes

* update api to allow custom message for FullRule ([6a4cc32](https://github.com/sot1986/appsync-precognition/commit/6a4cc32000c66d7674530bc8dd505feaed42e31b))

## [0.3.2](https://github.com/sot1986/appsync-precognition/compare/v0.3.1...v0.3.2) (2026-01-04)


### Bug Fixes

* remove types rules under a generic rule ([57a5729](https://github.com/sot1986/appsync-precognition/commit/57a5729c25c7a9bfde9644f210c58b462de7ef8a))

## [0.3.1](https://github.com/sot1986/appsync-precognition/compare/v0.3.0...v0.3.1) (2026-01-04)


### Bug Fixes

* update uuid pattern to accept any version ([4908469](https://github.com/sot1986/appsync-precognition/commit/490846984887509089272eeea74285f739908d2c))

# [0.3.0](https://github.com/sot1986/appsync-precognition/compare/v0.2.6...v0.3.0) (2026-01-04)


### Features

* update formatAttributeName ([0827bcf](https://github.com/sot1986/appsync-precognition/commit/0827bcf8d702c3471cf9cd4e9e352b1fee3cc658))

## [0.2.6](https://github.com/sot1986/appsync-precognition/compare/v0.2.5...v0.2.6) (2026-01-04)


### Bug Fixes

* update nullableRule to accept undefined ([95dd7cb](https://github.com/sot1986/appsync-precognition/commit/95dd7cbeb2deb2070ddcc5052e86ddda4a8e7aa5))

## [0.2.5](https://github.com/sot1986/appsync-precognition/compare/v0.2.4...v0.2.5) (2026-01-04)


### Bug Fixes

* add toNumber function for casting strings to numbers ([8502bd6](https://github.com/sot1986/appsync-precognition/commit/8502bd641ba90ac2d4d77bf8ac3bd67ce6e19355))

## [0.2.4](https://github.com/sot1986/appsync-precognition/compare/v0.2.3...v0.2.4) (2026-01-04)


### Bug Fixes

* remove compress from minification ([b0f19e0](https://github.com/sot1986/appsync-precognition/commit/b0f19e01e3905cc52806bfa909807736e0bbdc56))

## [0.2.3](https://github.com/sot1986/appsync-precognition/compare/v0.2.2...v0.2.3) (2026-01-04)


### Bug Fixes

* Merge branch 'main' of github.com:sot1986/appsync-precognition ([12a19df](https://github.com/sot1986/appsync-precognition/commit/12a19dfa513495c7d48d7f835537446dc88d658c))
* update implementation of getHeader ([bc56ceb](https://github.com/sot1986/appsync-precognition/commit/bc56ceb94d5228582fd3199535c36c1e187b8244))

## [0.2.2](https://github.com/sot1986/appsync-precognition/compare/v0.2.1...v0.2.2) (2026-01-04)


### Bug Fixes

* remove minification from deploy ([4636abb](https://github.com/sot1986/appsync-precognition/commit/4636abb7ed59f0bfc9253ee1bc5b83a65241dbd0))

## [0.2.1](https://github.com/sot1986/appsync-precognition/compare/v0.2.0...v0.2.1) (2026-01-04)


### Bug Fixes

* pull from github ([a5afeac](https://github.com/sot1986/appsync-precognition/commit/a5afeac89f1608a7513990cd34637747e864d321))
* update export to add utils. to the importable files ([d644879](https://github.com/sot1986/appsync-precognition/commit/d644879efd2a611cfe9f1738c63b7632a03654f4))

# [0.2.0](https://github.com/sot1986/appsync-precognition/compare/v0.1.2...v0.2.0) (2026-01-04)


### Features

* update api to reduce library size ([b279883](https://github.com/sot1986/appsync-precognition/commit/b279883e88e3ac0ad0242f68b08e12c60f3212d7))

## [0.1.2](https://github.com/sot1986/appsync-precognition/compare/v0.1.1...v0.1.2) (2026-01-03)


### Bug Fixes

* reduce dependecy from Context ([4f1915f](https://github.com/sot1986/appsync-precognition/commit/4f1915f903cc700a4bbca69e4efeefafc988a16b))

## [0.1.1](https://github.com/sot1986/appsync-precognition/compare/v0.1.0...v0.1.1) (2026-01-03)


### Bug Fixes

* minor Readme.md update ([1cca89b](https://github.com/sot1986/appsync-precognition/commit/1cca89b7fec596914d01ed01ff20bc3f2c8f55f0))

# [0.1.0](https://github.com/sot1986/appsync-precognition/compare/v0.0.4...v0.1.0) (2026-01-03)


### Features

* add sematic release node package ([d25a57d](https://github.com/sot1986/appsync-precognition/commit/d25a57dd69c2c6e0ccff010fd3ff46229602d0e1))
