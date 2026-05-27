# Changelog

All notable changes to this project will be documented in this file.

## [unreleased]

### Bug Fixes

- Return 429 Too Many Requests for rate limits (#348) ([84b2e7b](84b2e7b654808426eae37d893d98c121361de0a7))
- Add mobile responsiveness for all pages #61 (#69) ([c03500d](c03500d7b57fbf7193abcda552b26e30e751fff0))
- Resolve ruff linting errors (F841 unused variables) ([33ccd58](33ccd58928e1c45c6ed873610675a169d62e1954))

### Documentation

- Document Celery worker concurrency and queue configuration (#409) (#458) ([69176dd](69176dd757ddfa94d347d4879d1a3953d986f993))
- Implement developer documentation portal with terminal aesthetic (#164) ([a29d577](a29d57745b5a3fbda32af0504f6d60987d9a8a44))

### Feat

- Changes (#438) ([0774a7e](0774a7e6be5cbc17fba97ab96b6406bba777071a))
- Add request ID tracking to all HTTP logs (#349) ([dd0b725](dd0b725a909f2776af9e65cfb7c5e46911349d45))
- Log all GraphQL resolver calls with query name and duration (#346) ([39842b9](39842b9722cad3ed3f0a096f6de7ddcd02f795c9))
- Track and expose last updated time stamp (#201) ([e466d14](e466d14924f9b306e955c30f02f7bcb1b80e2708))
- Templates and terminal style ui (#50) ([61f7b60](61f7b6038d96b4247c5714aa455d114a71fb996f))
- Scaffold client, add tests and docker file (#49) ([d453076](d45307667bc1e2ccba84c46e84a7d5e2af1f206f))

### Features

- Create 'reset_admin' script (#461) ([b153813](b15381382763452e732da7c269f924e71952816f))
- Add MaintenanceModeMiddleware with 503 response and --admin bypass (#437) ([b9d185d](b9d185d20101bd9da5d20d164741956be5663244))
- Add list_webhooks management command with --active-only flag (#436) ([2b91386](2b9138629edabce5bcbb4f6ab5a6a12f4f28b477))
- Add Send Test Ping button to WebhookSubscription admin (#435) ([a42580f](a42580f9756f761a770fa58c5ff54e3c7099472d))
- Log migration start/end with timestamps (#433) ([e47d548](e47d548fd3bab182e29955708881b298946e908f))
- Log warning on startup if SECRET_KEY is weak or default (#423) (#457) ([489b836](489b83602f52958547a9d9f6a5e353dd32285f4a))
- Add ping endpoint to verify webhook listener health (#403) (#454) ([4cc8906](4cc8906c6e34e2e8481c45f8c88beefa76140d5c))
- Add Card component (#305) (#395) ([866e500](866e500ec5dea3479e66824c0e2d59b22573554b))
- Add GET /api/ingest/networks/ endpoint (#404) (#453) ([33f807d](33f807d8f05bd22e08efe74980bd4179ba1dd1fd))
- Enforce 1MB webhook limit & resolve ops issues (#452) ([bec03ce](bec03ceca82feeccb0600cae47c24777cc14f5ab))
- Implement API key authentication (#377) (#445) ([710ef72](710ef7239c5500ee9bebea0916c97896371d76ea))
- Add export_contracts command and Clear Cache admin action (#421, #422) (#440) ([f78cba3](f78cba3e3d8e70bc057bb86d08f21376e728aafc))
- Add migration validation command and corresponding tests (#434) ([72fadfb](72fadfbf6206423456cc1398ca340832cad7a682))
- Build developer portal with API explorer, SDK docs, cookbook, changelog, and rate limit observability (#396) ([bd156a6](bd156a68bbea18f0235f774145fa7fb6fe600869))
- Add Badge component (#306) (#393) ([4836f7f](4836f7ff774db9c17730666c547d52f9a4477fb5))
- API security and deprecation infrastructure #336 #338 (#390) ([dfd2a94](dfd2a94e3e523c766fc711a6592b1953a0640da7))
- Add monitoring improvements for issues #318, #319, #321, #332 (#391) ([262381a](262381a93d39ed1c22f95616bedf1b3031436316))
- Add migrations for DependencyImpactAssessment (#385) ([303838d](303838dc7ef751c55b716564fcb809dd79b10965))
- Configure exponential backoff for Celery webhook retries (#384) ([d49df2d](d49df2d111486abe6f981bc4316588e09bc68486))
- Add admin action to manually retry failed webhook messages (#383) ([de05208](de05208db9abb4f13dd866fd84c4b440990b768d))
- Add rate limiting to GraphQL endpoint based on client IP (#382) ([bbf3741](bbf37417bd7cba81c463126293d24e3762066c63))
- Add ProgressBar component with full feature set (#354) ([93ac802](93ac8025b92b0f8e5a948ec279d1dc784afed333))
- Add Skeleton loader component with shimmer animation (#352) ([5c7d85b](5c7d85b6dac51f217bc8dee3fcaf70f182fa77c5))
- Add Divider component with text and variant support (#350) ([047d003](047d003e8a4eeba86ed09abd8ab338b4699141aa))
- Log warning when celery task approaches timeout (#351) ([02042ea](02042ea7fde0db7a536932cfb48b64b0121ca62b))
- Add tab navigation component with keyboard support (#345) ([53e6744](53e67448e5a8ad696ccf3ff76fa12943a67f764c))
- Add Dropdown component with keyboard navigation and accessibility features (#344) ([c27aced](c27acedd89a5aea4292ec80d2a9249e3ca3bb3ff))
- Build accessible alert component with variants and dismiss toggle (#347) ([e7aa5c0](e7aa5c04a4e1a73065899956f0d28d64d9349e5a))
- Implement data governance framework and contract deployment tra… (#328) ([e8c837b](e8c837bf088dc1b08e0fbd1e35da62d663486935))
- Add metadata field and source code verification syst… (#327) ([57ea548](57ea5484d76fd1060bf10a246ec3bc58e7748219))
- Add validation states and required indicator to input/label (#267) (#297) ([c0bd113](c0bd1133a222ea8b4bc52adc98a61d02cebccef2))
- Add accessible modal component with focus management #265 (#296) ([ee82744](ee82744a66598ca75b9211a8d9477b56a01f8675))
- Add reusable Alert component with 4 variants and tests (#288) ([8a25fee](8a25feef38126387c9dc0ce5b8d199b83a648b46))
- Ledger range querying and configurable webhook backoff strategy (#254) ([e45fc06](e45fc06793eb5584a25fd8499bd54e19450b4856))
- Add Tooltip with positioning and keyboard accessibility (#247) ([23cb527](23cb527eaefc35d7e4e41c41e9dd8b5f1c0f34af))
- Add InputField with validation feedback and error messages (#246) ([2831060](2831060c715622026eacf498361c3eda64ea2ed6))
- Query builder reports (CSV/JSON), codegen and SSR fixes (#244) ([bd2ce61](bd2ce6166275094939f30f64d16071f24ba414ac))
- Contract dependency graph, codegen and SSR fixes (#243) ([05cbf12](05cbf12810e4500b0337f0a5dde71e7ab5bcee72))
- Cost analysis dashboard, codegen and SSR fixes (#241) ([7c6b256](7c6b256f4619b0d4d4e0b83df3928d20b6be65e2))
- Performance dashboard, codegen and SSR fixes (#242) ([d615b31](d615b314bc21bada393ba010a7fa616742946f92))
- Add alias field to TrackedContract for friendly contract names (#207) ([13dc43a](13dc43abe2ab9111930a531f8287cfadc9c67555))
- Build webhook testing UI to create, send, and verify test payloads (#186) ([3713e59](3713e597758270beb450b6f4e118d53e8dcf3450))
- Add contract deprecation warnings across REST and GraphQL (#195) ([4ee9d80](4ee9d80d32f59958ff8e3918b0a899183de14130))
- Make webhook dispatch timeout configurable per subscription (#194) ([8ed0074](8ed0074b6c1807df2852a654abb9e4da38700c15))
- Add periodic task to clean up old deduplication logs (#193) ([5df1cc6](5df1cc6321ad48b66724ad7bc25f58ef5430fbd6))
- Add contracts status aggregate endpoint (#192) ([0c67901](0c679013990d531b68aa28b482c5e79602145f94))
- Build interactive API explorer for testing endpoints in browser (#163) ([8a20f67](8a20f6730c8d520a693a52771904dda44a8c5fe8))
- Automated PostgreSQL backups and PITR recovery (#109) (#113) ([2cc1bbf](2cc1bbfbc4fabecd0d854a51324341b432694779))
- Add data retention policies and automated S3 archival (#112) ([3e496dc](3e496dc2034b0c3031ee6fa3ca1efb10871b882c))
- Build user settings page for theme, notifications, and API keys… (#67) ([aea64ef](aea64ef35dfaab3204f08abc0014fc3aa3e8326a))
- Implement a contract ABI registry (#92) ([01d434c](01d434c4251ce657b2bc9a94b41440f8caa2b035))
- TypeScript client SDK for the SoroScan API (#76) ([bca3c7f](bca3c7f95983fd53a451eff2aa6eb635b4326c2e))
- Add GraphQL subscription support for real-time events (#74) ([c1a73a2](c1a73a238aaa19050eb7dae73e01433708891b1a))
- Add landing site with docs and webhook subscription manager UI (#70) ([e3d26a9](e3d26a9f84ce0bd784f710b87841afe5ffe7ad30))
- Build Event Explorer with filtering, pagination, and export support (#64) ([3b2563a](3b2563ad7c42948b5159599b12bfbaf62addfe96))
- Build contract management interface for registering and tracking contracts (#65) ([474aa53](474aa5395c2332def273f5cd20c510dc79aef439))
- Set up GraphQL Code Generator for end-to-end type safety (#63) ([cd9bf0e](cd9bf0e356715adb4c5d994a0317c1bfcc379d9a))
- Add WebhookDeliveryLog model and suspended status to Webhook (#53) ([e62287c](e62287c2053853f84a5601eafd87fa8ac50af5bb))
- Add drf-spectacular dependency and Django settings (#42) ([08a0145](08a01459062fa7879c84f52068e2ae465a8abe0e))
- WebSocket Support for Real-Time Event Streaming (#41) ([a96cc5a](a96cc5ac1e8802da52dfd9146732fd2087e3e46a))

### Implement

- WCAG 2.1 AA Accessibility Audit and Real-Time Event Feed (GraphQL WebSocket) (#98) ([14843af](14843af982b322b8e75b8e9b3b19001d940b391f))

### Miscellaneous Tasks

- Clean tracked environment artifacts ([63e7b58](63e7b58b8648e937cfaa0a1e9509f7f5098a290a))
- Configure pre-commit hooks for black, flake8, and isort (Closes #374) (#442) ([a4722da](a4722da830252ce28e8d081330aba3e5e2abd1a6))
- Remove venv from tracking and add to .gitignore ([f9cfe5f](f9cfe5f16ebc8986cec7fe4c7e3b218a80f544fe))
- Admin (#96) ([23bc8f2](23bc8f2fcfed472345ea990946c29830217a6df2))
- Auth (#95) ([0e1dd95](0e1dd95a95a3ca0770ec8add3b0dd2440dde2014))
- Advanced search (#94) ([3a9d979](3a9d979bd3f7b115eea23124d086dc63c5a1d7c6))
- Web sockets (#93) ([976da0a](976da0a51643b49dc2094e87ea219d34b0753563))
- Add .gitignore for Rust build artifacts and test snapshots ([def4859](def4859460ca941f8684de4701253d91244c6636))

### Testing

- Add unit test for daily platform stats window logic (#432) ([9861b45](9861b45e5deef2025af5ff8d981e03ba95ba25f4))

### Ci

- Require pat for changelog pr ([5c17ff7](5c17ff7d9705545a374e32103eb2dd2e74af4c2d))
- Fix ([ecfa2da](ecfa2dada41b0b39a58ac50c045d6449804b23d5))
- Use pat for changelog pull request ([83ab8b2](83ab8b2c3df73f6262f50e28ee26d6556ef4be56))
- Allow changelog workflow to open prs ([de776f9](de776f91f8027c5928238f6a724b8546ea59a669))
- Update git-cliff action ([4bab0c8](4bab0c8493f4a8cfcbef999934acd751d9a30dfc))

<!-- generated by git-cliff -->
