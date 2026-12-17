# Changelog

## [1.3.0](https://github.com/governify-next/director/compare/v1.2.0...v1.3.0) (2026-12-17)


### Features

* new release ([1930e7b](https://github.com/governify-next/director/commit/1930e7b4fab4495141484db38491f7d4ef0a2014))


### Bug Fixes

* ensure fetchServiceToken is awaited before starting the server ([5ca7179](https://github.com/governify-next/director/commit/5ca71791c654ff5b5a5498af5e754957c3923e4c))
* unify authentication scheme to BearerAuth across API endpoints ([7a78339](https://github.com/governify-next/director/commit/7a78339caa2a2fd00197b6b46647a1c231ca8a8a))

## [1.2.0](https://github.com/governify-next/director/compare/v1.1.1...v1.2.0) (2026-09-29)


### Features

* add @oas-tools/oas-telemetry for enhanced telemetry support ([818c7a4](https://github.com/governify-next/director/commit/818c7a4d0a3e4ccfcf0473a31d2c2837b5064293))
* add generateEvolutiveStates script ([4004e97](https://github.com/governify-next/director/commit/4004e97d4e72e71c5033303483b366133461ac54))
* add service authentication validator ([00810ad](https://github.com/governify-next/director/commit/00810addf237e20396bfdbc321901fde4ddd2a65))
* enhance syncAgreementVersionStates with detailed logging and type safety ([935926c](https://github.com/governify-next/director/commit/935926cef82a4bf4e3dd30ff0c5c9298d99df991))
* implement syncAgreementVersionStates script ([60ae8da](https://github.com/governify-next/director/commit/60ae8da55a736386a3560d9e53948fcf0f44859c))
* new version ([03842b1](https://github.com/governify-next/director/commit/03842b12b25d39f1382a00d8493141b5a2354eef))
* protect all routes behind svc auth ([818207b](https://github.com/governify-next/director/commit/818207b6c26efdec753d769453767fb3b1ff7b80))
* refactor service authentication handling ([dc3e93c](https://github.com/governify-next/director/commit/dc3e93ce64c529f70d9fd32ec3ee3181b98cca15))
* update app.js mock to include 'use' method for improved testing ([313f840](https://github.com/governify-next/director/commit/313f840c9799a30e71df11ec29edb2e2e9f9f395))


### Bug Fixes

* refactor server initialization and enhance task loading with improved error handling ([c9b564e](https://github.com/governify-next/director/commit/c9b564ecee4b1e6a8347690736196204560d2fa8))

## [1.1.1](https://github.com/governify-next/director/compare/v1.1.0...v1.1.1) (2026-09-19)


### Bug Fixes

* new version ([4a9781e](https://github.com/governify-next/director/commit/4a9781e525e34ee2dc016e514088e377619fb319))

## [1.1.0](https://github.com/governify-next/director/compare/v1.0.1...v1.1.0) (2026-09-14)

### Features

- add anchorDate support for recurring tasks and implement scheduling logic ([91172a8](https://github.com/governify-next/director/commit/91172a8d785de3637647a511dead386d766cede1))
- add enable and disable tasks by filters endpoints with optional request body ([cbc77f3](https://github.com/governify-next/director/commit/cbc77f3300add82dbadb17b5cc66ad152e9a87a7))
- enhance asynchronous operations in fetcher and registry scripts ([ef95051](https://github.com/governify-next/director/commit/ef95051192b3521ae5971b202f8bd5bb9d6df1fd))
- enhance authentication and service integration ([daae33c](https://github.com/governify-next/director/commit/daae33cbf84e7a84acfbfd514d151a47dcbb10b8))
- enhance existing task creation to synchronize enabled state and scheduling ([4c31004](https://github.com/governify-next/director/commit/4c31004c533ed9513e1db68c83c31e0467fc6957))
- extend input schema to include optional fields ([a66fbd0](https://github.com/governify-next/director/commit/a66fbd0006ef831b74db4009eb1631fef5d676ce))
- fetch script ([b33180b](https://github.com/governify-next/director/commit/b33180bfa73939c8bb642e1d251dc9d69ad92e03))
- filter past run dates and ensure at least one future date for PROGRAMMED tasks ([2b796ad](https://github.com/governify-next/director/commit/2b796ad9086c6ef6570c291e4cc333487a26cd8d))
- implement idempotent task creation with deduplication ([25688f9](https://github.com/governify-next/director/commit/25688f98736dc6cbc433f93cf781e516af697eae))
- implement task creation controller and service deduplication tests ([12684e3](https://github.com/governify-next/director/commit/12684e3ac62bed1ca05f621a2965a39e9467590f))
- implement task search and delete by filters endpoints with validation ([271d543](https://github.com/governify-next/director/commit/271d543600651338a39011443cebf42c80d573f1))
- refactor fetcher and registry integrations, add consolidated states generation ([96cd2c4](https://github.com/governify-next/director/commit/96cd2c474d281846144419d9934b34e31cc48c7d))

### Bug Fixes

- optimize task removal by using Promise.all for concurrent execution ([b171995](https://github.com/governify-next/director/commit/b1719955a532b687223d1a5047ba077ff4462c10))
- update environment variables and configuration for director service ([530221e](https://github.com/governify-next/director/commit/530221ef992ae5f196f5881db44d03595b2d897e))

### Miscellaneous Chores

- prepare v1.1.0 release ([d21d72c](https://github.com/governify-next/director/commit/d21d72cdefb0a3abd76beb1567f330eca585d2c8))
- release 1.1.0 ([3d259c8](https://github.com/governify-next/director/commit/3d259c8ce3e189da55db0ab67bf51d7f69a6ca9c))

## [1.0.1](https://github.com/governify-next/director/compare/v1.0.0...v1.0.1) (2026-05-12)

### Bug Fixes

- release action target-branch ([b59088c](https://github.com/governify-next/director/commit/b59088cd9fb0a745829c052f7fff105611f9ff97))
- release action target-branch ([3af5901](https://github.com/governify-next/director/commit/3af5901240c9eb6a6156242700fa8a3e18e33698))

## 1.0.0 (2026-05-12)

### Features

- add authentication ([f1e5f83](https://github.com/governify-next/director/commit/f1e5f838feeff5a34f9ba8b43cf8b57c00a989bf))
- add delete all tasks functionality ([58c9afe](https://github.com/governify-next/director/commit/58c9afe0e73b2a42ce17b3f8686b4719a20483be))
- add disable for queue cleanup ([4835fa1](https://github.com/governify-next/director/commit/4835fa12ea3e8dea671496459e21143064480d42))
- add enable/disable routes ([74934b8](https://github.com/governify-next/director/commit/74934b8848b03e03f01f8aac13dcd267e2740f55))
- add env variables ([b57ed53](https://github.com/governify-next/director/commit/b57ed53d8bc0f528afd1542d6a0e90912a165967))
- add exec logs to model ([19c2344](https://github.com/governify-next/director/commit/19c2344650acdc0272a2c8bff39e41240b45728e))
- add jwt auth to swagger ([9f0a2fc](https://github.com/governify-next/director/commit/9f0a2fc828e486701aabdca168612c0afe5b6c2b))
- add jwt secret to dotenv ([e412598](https://github.com/governify-next/director/commit/e412598a1f6762f13499bd6a92b8e74cda5b1841))
- add queue cleanup daemon ([e9f9bc3](https://github.com/governify-next/director/commit/e9f9bc33913ffcdfc0409d11e6858df06ea1c9fb))
- add queue cleanup interval to dotenv ([9b83276](https://github.com/governify-next/director/commit/9b832767de68f9badbe2c76e469755c6e29e484f))
- add sum script ([59cf1e9](https://github.com/governify-next/director/commit/59cf1e978bd45a10d1be1df539a9bb48cf7e60e4))
- auth middleware ([9fa8abf](https://github.com/governify-next/director/commit/9fa8abf976d733d795645b2503550c8c0f292a97))
- base implementation ([7c7f9e7](https://github.com/governify-next/director/commit/7c7f9e72a8b8226dbb4ec9e35d4b2e46d786066c))
- basic script loader ([f24324c](https://github.com/governify-next/director/commit/f24324c1ca70487a280d3281d9baa4241790acb6))
- basic task CRUD (wip) ([19e0f2c](https://github.com/governify-next/director/commit/19e0f2c66b73d034bca72f624a1c41dc3f997eb9))
- call scripts in workers using their name ([2efcdb5](https://github.com/governify-next/director/commit/2efcdb5d1688c86447d8b17bb722dff59501b614))
- cascade delete TaskExecutions ([cc3560c](https://github.com/governify-next/director/commit/cc3560c460ca8ce4d6b6da65a837a8bcc438a164))
- change model for new task types ([996cd9c](https://github.com/governify-next/director/commit/996cd9c8269f67573dc2a00a6a26ea8f470e6aee))
- change script registry to map for faster lookups ([37f5542](https://github.com/governify-next/director/commit/37f55423ecb7e35151673ec38f8c71c9b5e8c699))
- change task scheduler for new types ([c7ab185](https://github.com/governify-next/director/commit/c7ab18503f2c4f5f58259b604fe37d5cdcd6c0b2))
- change task validator for new types ([5fcab57](https://github.com/governify-next/director/commit/5fcab57dd9634f20f002f365b7761201c219c279))
- check task enabled before execution ([1018e54](https://github.com/governify-next/director/commit/1018e54873207871ffce6be99f4f040630b8000d))
- check task enabled before loading ([aa00206](https://github.com/governify-next/director/commit/aa002062e863943b70969da408157b2a53b74086))
- comment on how to add new scripts ([a713ab0](https://github.com/governify-next/director/commit/a713ab07f52e7fd5d097f0d7a100ccbe5396f5f2))
- comment on script registry, for readability ([6f5706c](https://github.com/governify-next/director/commit/6f5706c8ce0b5956a8174ca1dda767afb94a1273))
- delete users ([9d1ee0e](https://github.com/governify-next/director/commit/9d1ee0ec7c695037451d85c1dbdde10f9f5a2038))
- demo script ([7cd3472](https://github.com/governify-next/director/commit/7cd34722ebb183d25c8367bf442d3c8099366437))
- enable/disable tasks in service ([5bc232b](https://github.com/governify-next/director/commit/5bc232bd7d50208c4b61ec1a8fc350b6be399619))
- enhance swagger documentation for API endpoints ([5a6fe22](https://github.com/governify-next/director/commit/5a6fe228d89e31433640221cefa9d8fb1ec48df6))
- generateStates script ([2829656](https://github.com/governify-next/director/commit/28296560332985a61c39e9c31080ce0798f41df0))
- great release ([a02787c](https://github.com/governify-next/director/commit/a02787c6b816e35a0eed951a0d46dc26fb33fa35))
- improve script for debugging ([8582156](https://github.com/governify-next/director/commit/8582156994f53a0a7d660bfbfe86d149f3f721cb))
- initial BullMQ job worker ([ef1028e](https://github.com/governify-next/director/commit/ef1028e87f9cd25ee64a5cd274ed0306d188dc19))
- initial script CRUD ([79da0c6](https://github.com/governify-next/director/commit/79da0c62b85e57d81d887613965e365b8c39d7ac))
- initialize Express API with TypeScript, MongoDB, and Swagger documentation ([98600f7](https://github.com/governify-next/director/commit/98600f73d5a36d85ef0407f7b0353495daa8ad8e))
- integrate script registry into repository ([878b568](https://github.com/governify-next/director/commit/878b568856d38cbfcf9cafeaffc70699ac9cce09))
- jwt generator ([b02879a](https://github.com/governify-next/director/commit/b02879a9154829b836210e60ae2cbe0501fab201))
- load many-times tasks on startup ([8866359](https://github.com/governify-next/director/commit/886635979d3ac4e0232cf2101c09ac86389e233c))
- load tasks on startup ([043bd4e](https://github.com/governify-next/director/commit/043bd4e30d97d405bc843df2776303a3e158b9d4))
- log inside tasks ([490cec2](https://github.com/governify-next/director/commit/490cec29034404964576d2efbbd7360325a1fd3a))
- make the sum script more verbose for demos ([9a2c58c](https://github.com/governify-next/director/commit/9a2c58c0c9215f40f2c97a406003b398e9525f89))
- many-times tasks ([61ca857](https://github.com/governify-next/director/commit/61ca857e3bc701e130180dd6f2acb79f1bf75009))
- model for many_times tasks ([3628039](https://github.com/governify-next/director/commit/3628039ab6d9ba61bb3877cd1c9229b4ac56a0de))
- model wip ([ea53961](https://github.com/governify-next/director/commit/ea53961eab8ba44385c9faed4728ffce0fb837e0))
- modify dotenv example ([1972764](https://github.com/governify-next/director/commit/197276487d812a30461912458f4af7052d635a60))
- modify taskExec model to better fit BullMQ flow ([345486a](https://github.com/governify-next/director/commit/345486a61f54e00be9666bf6de37ca1378687529))
- more explicit script definitions ([b371e79](https://github.com/governify-next/director/commit/b371e79ef4eaae357f8cb4a322b5614e16e9d426))
- move script loader to script service ([014146e](https://github.com/governify-next/director/commit/014146e5ec1fada1c8eb9bcf864055e82e32e73d))
- new script repo and service ([ce3ed09](https://github.com/governify-next/director/commit/ce3ed09456af5fb64b402facc42750d3d08139c1))
- recurring perpetual tasks ([92a367a](https://github.com/governify-next/director/commit/92a367ac7cc5f56d3dc9e797162a1876b8fd3648))
- refactor MongoDB connection and update Swagger documentation ([2d308cd](https://github.com/governify-next/director/commit/2d308cd1dc50dfc5bf856acbcb67d5bcf6ed3702))
- reference script by name in Tasks ([cfcff3d](https://github.com/governify-next/director/commit/cfcff3d87eb4adf501e2c6262de33b0ac6180f8d))
- remove Script from db (wip) ([6e2bbbd](https://github.com/governify-next/director/commit/6e2bbbdf77858f7f2c2b4e097ac2d5f8fb6020b7))
- remove task duration from model, redundant ([2b52c40](https://github.com/governify-next/director/commit/2b52c401832e873b6a47123f5fca35c012c06ad3))
- remove task exec mongoose timestamps (already added by service) ([4fb7cf7](https://github.com/governify-next/director/commit/4fb7cf7da226328579726278d425e8e22cb79f71))
- rename TaskType.SCHEDULED to PROGRAMMED ([4efbf23](https://github.com/governify-next/director/commit/4efbf23a147bacb44034523a9941b71f4303e882))
- reorganize environment variable sections ([d86ea5f](https://github.com/governify-next/director/commit/d86ea5f33e82a722960f2a00eb4f6e18c6273a03))
- return executions in inverse order ([ff79ab2](https://github.com/governify-next/director/commit/ff79ab2ee702805b7f05c2a09878c9f00f73b8e5))
- runDates validator ([a273f28](https://github.com/governify-next/director/commit/a273f28fa3a902fdb71d46b3c09707b5bca877da))
- script model ([220ef63](https://github.com/governify-next/director/commit/220ef63b146b9fca0a91cf7997b248a4746909c5))
- separate module for Queue ([51d3400](https://github.com/governify-next/director/commit/51d3400cbe7cc2dd67d9f344ab3252bb3783f56f))
- simplify script definitions ([95c3e94](https://github.com/governify-next/director/commit/95c3e94bd9fe031b8fa965f375bf5231b0c0d7ba))
- static script loader ([f8b6957](https://github.com/governify-next/director/commit/f8b695749ac5ce613c5cb6d60c592b74d31888a5))
- task enable/disable ([4260774](https://github.com/governify-next/director/commit/4260774beca7999fe6b96e87199a593aa92a53e9))
- task model ([2cf6e5d](https://github.com/governify-next/director/commit/2cf6e5d46a10dc432ce1c8c177b0ee98b3bcafd3))
- task scheduler ([1146529](https://github.com/governify-next/director/commit/1146529bc2952a5dc9cb469100c2ed66dff85b27))
- task service and scheduler integration ([a3a329f](https://github.com/governify-next/director/commit/a3a329f9ebe1fb591f6fa82953abee2c4c33b62c))
- taskExecution model (WIP) ([3794a2b](https://github.com/governify-next/director/commit/3794a2b608a7c1900fdf2d57ea6b599ef472245f))
- update env ([bfd61be](https://github.com/governify-next/director/commit/bfd61becf55f03761a5acf0f24c24f496f08fb3a))
- update model for easier one-time tasks handling ([1653522](https://github.com/governify-next/director/commit/1653522b29ed144dc73bf2785a88b507300c0453))
- update script interface ([4568724](https://github.com/governify-next/director/commit/4568724e7f5b5abc6e4b9bbfe257d7e981050871))
- update swagger documentation for Task Executions ([e13ab0b](https://github.com/governify-next/director/commit/e13ab0b5e0e6d3717506eaad719629882d71494d))
- update taskExec model ([c0b7d2a](https://github.com/governify-next/director/commit/c0b7d2ad0bf0d854c6d5d2ca2030aecbed3e1c7e))
- validate data type on task creation ([1913fc6](https://github.com/governify-next/director/commit/1913fc64ffa6700afcfb1a481cf86b8e9d8cfb5f))
- validate input args on task update ([04c29bc](https://github.com/governify-next/director/commit/04c29bc5d50f3d6c1ccfe195de4928099309a4e9))
- validate script existance before creating tasks ([f5f5ace](https://github.com/governify-next/director/commit/f5f5ace8859c1958e1d5cadd02480ca9e569fa0e))
- validate script name not id ([f48feff](https://github.com/governify-next/director/commit/f48feffa771c631a2cc7b8a150bcb412e1aec453))
- validate task dates ([07f0efb](https://github.com/governify-next/director/commit/07f0efb5f1a5a038dd2088297d9c419991de193f))
- worker concurrency in dotenv ([fba24ba](https://github.com/governify-next/director/commit/fba24ba9bb379f4dd41f69f856ec84b870b0ba98))

### Bug Fixes

- ai slop ([c2f584e](https://github.com/governify-next/director/commit/c2f584efae51f60162e71fb257c60c523d01cb2c))
- change import ([c134fe6](https://github.com/governify-next/director/commit/c134fe6b84f4755ee1624e87dda605ffb946ebe9))
- dont manually clean stale repeat jobs ([004e125](https://github.com/governify-next/director/commit/004e125af74655c53c95d682b07e935e60850d24))
- enable quiet mode for dotenv configuration ([8c022eb](https://github.com/governify-next/director/commit/8c022ebbb7fd80ae081809bbbf6aace7c065345c))
- isAfter does not work with other body attrs ([fafee29](https://github.com/governify-next/director/commit/fafee299730b72524895c13e69e259c9d8df3296))
- migrate scripts to the new standard ([d22a8d5](https://github.com/governify-next/director/commit/d22a8d5d71c0e3f5ab0182178e6660aa64b1bde1))
- move id type back to string, mongoose handles casting internally ([cfb6bde](https://github.com/governify-next/director/commit/cfb6bde6aff52334ae444e76c25cf2123de3df7f))
- prevent negative delays ([9252cc9](https://github.com/governify-next/director/commit/9252cc953726061b0fbdfb53216426c81b0f3684))
- reference job scheduler by key, not id ([06ca1d7](https://github.com/governify-next/director/commit/06ca1d72e67c218ef2d6662fbe7096dfa8101bfb))
- remove console log ([de88657](https://github.com/governify-next/director/commit/de886575b549b2a4784df2bf9302b722e3e84d2d))
- remove runDates from non-many-times tasks ([d6d922f](https://github.com/governify-next/director/commit/d6d922f539ddb7dcae021ca9d0e045a507a14382))
- script repo id type ([8b4d02f](https://github.com/governify-next/director/commit/8b4d02f572b04e873a1a789a41707a91355aa03a))
- script routes ([62da536](https://github.com/governify-next/director/commit/62da536f701d0666f679fb24b63635d3a284b6e8))
- script service id type ([27d3d18](https://github.com/governify-next/director/commit/27d3d188a4b192641ea313d37302b722c7a90421))
- skip past executions of many-dates ([4b82a64](https://github.com/governify-next/director/commit/4b82a64d038627673bf97533db7519d698c4694c))
- unnecesary await ([ee03596](https://github.com/governify-next/director/commit/ee0359642bee5496d79590465937e22185e5bfb1))
- update API routes for scripts and tasks ([4dfaeb0](https://github.com/governify-next/director/commit/4dfaeb09ea90e8d2b8704e95427135570045c5a6))
- validator text ([64aec08](https://github.com/governify-next/director/commit/64aec088d632acbe787c2c34c34d7e63c4ce25c3))
