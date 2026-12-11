# Changelog

## [9.3.0](https://github.com/snelling-a/nvim/compare/v9.2.0...v9.3.0) (2026-12-11)


### Features

* **bool:** add &lt;&gt; ([23565ac](https://github.com/snelling-a/nvim/commit/23565acd342948b29b638e0fccf737885d2e4510))
* codediff opts ([02c82d3](https://github.com/snelling-a/nvim/commit/02c82d33b9d3c48b55e5035948f28730ff8e447c))
* codediff opts ([1f28cf9](https://github.com/snelling-a/nvim/commit/1f28cf9393cd71004caa591eab270f30ef38c534))
* **ft:** add filetype overrides ([2c0943b](https://github.com/snelling-a/nvim/commit/2c0943b9ce0eacdc0077c10f048a8254d7db292e))
* **lsp:** notify on inlay hints toggle ([92d0572](https://github.com/snelling-a/nvim/commit/92d05729e1aff41b8d802e657982fba24ed21a93))
* **oil:** delete to trash ([e189140](https://github.com/snelling-a/nvim/commit/e189140767ad45c536de09203bce4748322dbc0a))
* **oil:** render images in oil preview via image.nvim ([0804ab7](https://github.com/snelling-a/nvim/commit/0804ab7af028e7446a425a1c160fdf2c383953b4))
* **treesitter:** enable comment highlights ([f629de5](https://github.com/snelling-a/nvim/commit/f629de5f0e9aed569d14d2eec825fac8bf04b3dc))


### Bug Fixes

* **bufdelete:** close other windows on Bw other and report confirm errors ([3d4cbdb](https://github.com/snelling-a/nvim/commit/3d4cbdb052f7537f21c72d53898b0d1894d2c20b))
* **lsp:** tailwind config discovery for shared css entries ([de47ddb](https://github.com/snelling-a/nvim/commit/de47ddb5fd23fee8c9bb8e1a3ffd3d22e2d2988c))


### Performance Improvements

* remove redundant user commands ([09cf05a](https://github.com/snelling-a/nvim/commit/09cf05a62b7a59dd79fb111c106ded7280a6ddf4))

## [9.2.0](https://github.com/snelling-a/nvim/compare/v9.1.0...v9.2.0) (2026-07-13)


### Features

* bicep ([2f27c49](https://github.com/snelling-a/nvim/commit/2f27c4974d8950d8076e48263acfed62af3caf98))
* fff ([fc88317](https://github.com/snelling-a/nvim/commit/fc88317398e827ab1c72ce56c690718a95f85920))
* **format:** sqlfluff ([13ad955](https://github.com/snelling-a/nvim/commit/13ad9559a148921f877075153fd987f487c7c6fa))
* **lsp:** tailwind ([296d60a](https://github.com/snelling-a/nvim/commit/296d60a248f4367d4623ff26bad1976e91062eeb))
* oil statusline ([e128475](https://github.com/snelling-a/nvim/commit/e1284755fa5667197fa4d72bee17bf7d8b1bd9f5))
* oxfmt ([1c53796](https://github.com/snelling-a/nvim/commit/1c53796c8fb938feadbed6898048de17c086dcf7))
* oxlint ([4fb4daf](https://github.com/snelling-a/nvim/commit/4fb4daf0d4d9d87d70cda23290362b278a1d86ac))
* postgres(ql) ([1c3f61f](https://github.com/snelling-a/nvim/commit/1c3f61f06fd1ab68d65259236a1413d29ecd6496))
* **qf:** setlocal nolist ([040e226](https://github.com/snelling-a/nvim/commit/040e226b9f0e25e0053e0b228da29914e38ae50b))
* taplo =&gt; tombi ([7b9a020](https://github.com/snelling-a/nvim/commit/7b9a020fade6d3038fc2fd364be54d737fb2a57e))


### Bug Fixes

* diagnostics ([04dcec7](https://github.com/snelling-a/nvim/commit/04dcec7a3c1145ab277bb1bce038ee559af88bad))
* **lsp:** bicep cmd ([77f6836](https://github.com/snelling-a/nvim/commit/77f6836319dcddeb8bcb4f048b8c978cf89b4c9b))
* **lsp:** root markers ([9aa735c](https://github.com/snelling-a/nvim/commit/9aa735ce630b66b57dbc39b8da676c211bbc1456))
* markdown diagnostics ([92afe29](https://github.com/snelling-a/nvim/commit/92afe291dcfdea9d9bf156784b91b0d35ce2076d))
* on_yank deprecation ([e8d209c](https://github.com/snelling-a/nvim/commit/e8d209c0420c532e09518329a5e5f60d7e6be625))
* oxlint ([6e63735](https://github.com/snelling-a/nvim/commit/6e637350c41e4d0f610fd6f64da415074419412c))
* **terminal:** wipe buffer when terminal process exits ([88b939f](https://github.com/snelling-a/nvim/commit/88b939fead2ef8ba8626a3e2933722e912f14c88))


### Performance Improvements

* disable diagnostics from eslint lsp ([68627de](https://github.com/snelling-a/nvim/commit/68627de95408a1689dbf1478968506e50a7d72b2))
* **lsp:** disable json-lsp format ([2f0bc92](https://github.com/snelling-a/nvim/commit/2f0bc92261eec9981f6ddc3edae6856e43fb2137))


### Reverts

* use mason for luacheck ([a310f2d](https://github.com/snelling-a/nvim/commit/a310f2dca2bd1b66deabdb7bb704db470763cbd2))

## [9.1.0](https://github.com/snelling-a/nvim/compare/v9.0.0...v9.1.0) (2026-04-14)


### Features

* add eslint to linters ([26146ac](https://github.com/snelling-a/nvim/commit/26146ac00a4e5b3943449271ddc6222feee32bfa))
* **autocmds:** add descriptions and quit nvim on man page close ([2ba0e32](https://github.com/snelling-a/nvim/commit/2ba0e32a734e0bc740d53a23f4fe2dbf8b339080))
* blink.pairs ([32b5be7](https://github.com/snelling-a/nvim/commit/32b5be7745a315d30dffbfcf45e2a892d5887d02))
* grug-far ([542d444](https://github.com/snelling-a/nvim/commit/542d44488f03c57194fe30600acca8190ee3595e))
* **md:** wrap/hide diagnostics ([3f28105](https://github.com/snelling-a/nvim/commit/3f2810537902538f3c6c2fb0dd3be2969515b9d1))
* reload externally changed files with undo history ([b88a7de](https://github.com/snelling-a/nvim/commit/b88a7dededbe19ba8748624ba2182509dad42711))


### Bug Fixes

* eslint_d ([d204471](https://github.com/snelling-a/nvim/commit/d2044713ee3d03d633910241559fd09a5155a033))
* **md:** add markdownlint-cli2 formatter and show diagnostics ([aa5de02](https://github.com/snelling-a/nvim/commit/aa5de02a49767dc2e6efc48d631c9f3ba94494b3))
* **md:** disable diagnostics ([5b4372f](https://github.com/snelling-a/nvim/commit/5b4372f4963af242084fa2e28d4f34df12a6396b))


### Performance Improvements

* **lsp:** don't load schemas twice ([28190eb](https://github.com/snelling-a/nvim/commit/28190eba6833e2e8ba56b0c2658a711a6a9a9061))
* **lsp:** don't print qf info if 1 reference ([55c3e2e](https://github.com/snelling-a/nvim/commit/55c3e2e3662e85105f9ae745ef861110f9cdea41))


### Reverts

* cmdheight ([b2b2dad](https://github.com/snelling-a/nvim/commit/b2b2dad997c64ac85fc4ea5d5642e84e3f2fd058))

## [9.0.0](https://github.com/snelling-a/nvim/compare/v8.14.0...v9.0.0) (2026-03-25)


### ⚠ BREAKING CHANGES

* force major release

### Features

* **ft:** obsidian base ([e7f11ef](https://github.com/snelling-a/nvim/commit/e7f11efee984b30dea94f618fc86c732d36019b2))
* **grug-far:** disable wrap ([721d82e](https://github.com/snelling-a/nvim/commit/721d82e5b9f1ed530ace87343b94db8a495fcd5a))
* **keymap:** yank current path ([666bb84](https://github.com/snelling-a/nvim/commit/666bb84933575694855de1e405c03cd5e2545079))


### Bug Fixes

* **icons:** harper / colors ([0109e21](https://github.com/snelling-a/nvim/commit/0109e21adc9cacbfc96296cfbb8eea0a24902194))


### Reverts

* enable render-markdown ([d3491f8](https://github.com/snelling-a/nvim/commit/d3491f8e8bf13519e4fb6b31eddee79ed3df67d7))


### Miscellaneous Chores

* force major release ([beac048](https://github.com/snelling-a/nvim/commit/beac048a7150417631518bc7d0d7eacaa4ec8659))

## [8.14.0](https://github.com/snelling-a/nvim/compare/v8.13.0...v8.14.0) (2025-11-23)


### Features

* **bool:** new pairs ([4d4a01e](https://github.com/snelling-a/nvim/commit/4d4a01e7ddecd6aa7c0522bb09e79030e49d5534))
* recover plugin ([fc0f522](https://github.com/snelling-a/nvim/commit/fc0f522d7fb8726f5ed4a88dd823e2c9b087cc81))
* sort web clipper json ([1c36ceb](https://github.com/snelling-a/nvim/commit/1c36cebedb5b94e772f5b1786b32ab7e0e15a892))
* **ui:** breadcrumbs ([f865b14](https://github.com/snelling-a/nvim/commit/f865b14c9dd5bf4abc35e23c9d352f947078298c))
* undodir tree ([99aceb7](https://github.com/snelling-a/nvim/commit/99aceb7a2b2ca6ad35b6ccc66aa9be698d00a242))


### Bug Fixes

* pcall diffupdate ([980da1f](https://github.com/snelling-a/nvim/commit/980da1f3dd41aff59d55d7896fb612fcb6c82991))
* treesitter text objects move ([005c894](https://github.com/snelling-a/nvim/commit/005c89434f7f17b7cd50ad8ea9340a61800c2f30))


### Performance Improvements

* consistent capitalize first letter ([c0cd0cd](https://github.com/snelling-a/nvim/commit/c0cd0cdc1acb61d535053ba28c238c8c24d8ac5f))

## [8.13.0](https://github.com/snelling-a/nvim/compare/v8.12.0...v8.13.0) (2025-10-29)


### Features

* **bool:** null/undefined ([0a92b7c](https://github.com/snelling-a/nvim/commit/0a92b7ce99b92a6e743ae23dae08c4d483c45461))
* difftool ([1d98fab](https://github.com/snelling-a/nvim/commit/1d98fabfc81c6ff90eff919080fefaf3346cee97))
* find ([b0caaf9](https://github.com/snelling-a/nvim/commit/b0caaf914f0257379439a4e4b08c046f45932f65))
* **git:** gitsigns gh ([3fed3b1](https://github.com/snelling-a/nvim/commit/3fed3b136d6081e11545b951f59d0daa04fc624f))
* pumborder ([51edce2](https://github.com/snelling-a/nvim/commit/51edce2a4fa607740883c086b9097ac271caffcf))
* **ui:** use mini.icons for lsp kind ([778056b](https://github.com/snelling-a/nvim/commit/778056b444349879ea358d0cb4f6f30fdb71cf6d))
* undotree ([eb362ba](https://github.com/snelling-a/nvim/commit/eb362bacc27b5c8445d15e976512d6e93714860a))
* undotree ([eb362ba](https://github.com/snelling-a/nvim/commit/eb362bacc27b5c8445d15e976512d6e93714860a))


### Performance Improvements

* disable statusline in vscode ([af497a9](https://github.com/snelling-a/nvim/commit/af497a9fff3deca7c2b08db6908e73e676b78b1e))
* **lsp:** schema store for json/yaml ([8e18092](https://github.com/snelling-a/nvim/commit/8e18092a65e309291a322fded2def0a67006340f))
* types oin keymap set ([1f21e60](https://github.com/snelling-a/nvim/commit/1f21e601789450bacc8960a404e8b1f5c59ca778))

## [8.12.0](https://github.com/snelling-a/nvim/compare/v8.11.0...v8.12.0) (2025-10-02)


### Features

* clean history ([e815f4a](https://github.com/snelling-a/nvim/commit/e815f4a1c43d599619d0789ffed7ce9fa349e8d4))
* csv view ([6503c60](https://github.com/snelling-a/nvim/commit/6503c60cbff46ed1ad0e27ce0e879af3d9845c43))
* gitgraph/diffview ([a77b3bd](https://github.com/snelling-a/nvim/commit/a77b3bd1b047473ced0bae2f92166abb2d8ab80b))
* go ([fed1419](https://github.com/snelling-a/nvim/commit/fed14192a8791009f0b49404e46108aee2ed13d7))
* **lsp:** taplo ([7893152](https://github.com/snelling-a/nvim/commit/789315280d62a6ec0682aadf0390792bc7a721d2))
* stringweaver ([8c697ba](https://github.com/snelling-a/nvim/commit/8c697baad6eee2d94f5a5bacbdee0c3c2f5c5cbe))
* videre ([2fbcf26](https://github.com/snelling-a/nvim/commit/2fbcf26c0042377c5c8385aa31337b1417cbb478))


### Bug Fixes

* **lsp:** markdown oxide ([aec67bc](https://github.com/snelling-a/nvim/commit/aec67bcc7acfb641e798d1f7efb6666e90d24970))
* **lsp:** moxide root_markers ([9375d50](https://github.com/snelling-a/nvim/commit/9375d50c96ee1bd7cfa191b2e6db97556838c5f6))


### Performance Improvements

* delete unnecessary var ([390f2e8](https://github.com/snelling-a/nvim/commit/390f2e8e8069d4568227b3232fe56be3343a6002))
* filetype ([e9de82d](https://github.com/snelling-a/nvim/commit/e9de82d1cf5d36e6cd7a561a0718df1bd22f4f58))

## [8.11.0](https://github.com/snelling-a/nvim/compare/v8.10.0...v8.11.0) (2025-08-27)


### Features

* **keys:** quickfix search ([7342067](https://github.com/snelling-a/nvim/commit/734206796d6c05b2521b7edc1cc81e6ed4a90c3f))
* **lsp:** jq ([53bc20f](https://github.com/snelling-a/nvim/commit/53bc20f854e3a21dbb1ff196e70add829c214aab))


### Bug Fixes

* **autocmd:** descriptions/var naming ([5d6e6d0](https://github.com/snelling-a/nvim/commit/5d6e6d0965e2f856a75852337296f1130fc8b529))
* **autocmd:** ui settings ([ba6d45f](https://github.com/snelling-a/nvim/commit/ba6d45f7bf57bcd794ebe94acd4207814623080b))
* blink problems ([fc91297](https://github.com/snelling-a/nvim/commit/fc912977561be692474cec58e340fd8e32a28ebc))
* **keymap:** types ([d8115a4](https://github.com/snelling-a/nvim/commit/d8115a438ebb4a215dd1321653eb08f0fcff095d))
* naming ([6b2176b](https://github.com/snelling-a/nvim/commit/6b2176b4f79aafb829da25cf49c578a0d1b817c7))
* spelling ([cd74299](https://github.com/snelling-a/nvim/commit/cd742998c42e5c78d0e7c0d036e4617ab4bcd946))


### Performance Improvements

* **lsp:** move command and diagnostics out of lsp dir ([87fcfb2](https://github.com/snelling-a/nvim/commit/87fcfb2ef16949a64252b2a9335582c376b9c563))
* **md:** remove markview ([7e2384a](https://github.com/snelling-a/nvim/commit/7e2384a3af8885744f7caa38008b1e8ae5f9475a))
* **obsidian:** don't open on all markdown files ([35ecdee](https://github.com/snelling-a/nvim/commit/35ecdeec36146bcebc61c491700e50a9278febbe))
* reusable clear search function ([ab827d9](https://github.com/snelling-a/nvim/commit/ab827d9f9443a45a757f973b2847cf706705bc19))
* statuscolumn ([0468e31](https://github.com/snelling-a/nvim/commit/0468e3182199dec9f70a1c0e0e54cae139a68837))
* **statuscolumn:** decrease timer ([58c3c57](https://github.com/snelling-a/nvim/commit/58c3c574cde562a2f5f4ebe5db113d4a1d3ee42f))
* **statusline:** caching ([2488037](https://github.com/snelling-a/nvim/commit/2488037a84554bba27da6b780e395e1557489a66))

## [8.10.0](https://github.com/snelling-a/nvim/compare/v8.9.0...v8.10.0) (2025-07-27)


### Features

* **copilot:** answer header icon ([de0f063](https://github.com/snelling-a/nvim/commit/de0f063416287ba71e6033c4ed90f40fb8e9e1bb))
* **help:** open help in vertical split ([8b46f94](https://github.com/snelling-a/nvim/commit/8b46f949953fedc13604e4ea0451632ca67fcc21))
* **keymap:** keep jumps when using {/} ([4acd545](https://github.com/snelling-a/nvim/commit/4acd54517e029a6bd59ccb9d90380d6c823b1b6d))
* mjml ([af57c82](https://github.com/snelling-a/nvim/commit/af57c82b62d04c0524cad676a544f3ead85ced50))
* **pick:** hidden files ([4039eee](https://github.com/snelling-a/nvim/commit/4039eee86f853de56cf2f6ae59f771b2ef9da032))
* **spell:** allow spell in all files ([948449f](https://github.com/snelling-a/nvim/commit/948449fe0a807550bc431e3b3825fccac85aebb4))


### Bug Fixes

* **autocmd:** wrap ([9f1dff3](https://github.com/snelling-a/nvim/commit/9f1dff33113763a4db21e6038eefefe94b5e22b8))
* **gitsigns:** diff keymap ([b3ce231](https://github.com/snelling-a/nvim/commit/b3ce231a301f1a5bed9656cc1bb4b9a54d83a46e))
* **qf:** cursorline ([1c3ae70](https://github.com/snelling-a/nvim/commit/1c3ae70c66ba68906106be3752c794e759decf90))
* **qf:** quit on q ([c355cdb](https://github.com/snelling-a/nvim/commit/c355cdb306b0c5512c2ff41253a1add4cd10888e))
* **spell:** spell cap check ([1675214](https://github.com/snelling-a/nvim/commit/16752149be3ed5e956d2ce7fbef9f7d085acaa95))
* v_Y not yanking full lines ([847a3a8](https://github.com/snelling-a/nvim/commit/847a3a80b7eca5c78a9a0105dd39c9b622ec842e))


### Miscellaneous

* make luacheck happy ([242f68d](https://github.com/snelling-a/nvim/commit/242f68d8b5a51d6c27722ffa5d1325e84a38cf20))
* **spell:** update spellfile ([77681ec](https://github.com/snelling-a/nvim/commit/77681ec894f288e80110eee987a67eb5a892892e))
* **spell:** update spellfile ([9699a2e](https://github.com/snelling-a/nvim/commit/9699a2ed6448855334e57005f55b9972f79ee5f4))
* **spell:** update spellfile ([663218b](https://github.com/snelling-a/nvim/commit/663218b882fdba7530803925fdfc90c995dee458))
* update plugins ([8f1c13d](https://github.com/snelling-a/nvim/commit/8f1c13dbe1f525c3e8c5fa8729a377070c2a2c2d))
* update plugins ([59c59d3](https://github.com/snelling-a/nvim/commit/59c59d3e184c5f312b9a9b849872e224be1d6fd6))
* update plugins ([8bc7780](https://github.com/snelling-a/nvim/commit/8bc778011ef789238a396c8affb50900447f030d))

## [8.9.0](https://github.com/snelling-a/nvim/compare/v8.8.0...v8.9.0) (2025-07-07)


### Features

* **cmd:** Bw closes all other tabs ([de139ce](https://github.com/snelling-a/nvim/commit/de139ceb6759959ca8bebe6fd63e422002ade36f))
* **ft:** brewfile is ruby ([3c82e25](https://github.com/snelling-a/nvim/commit/3c82e25e1693a944120a2abcb61f9f86f982770b))


### Bug Fixes

* **cmd:** bw ([c295017](https://github.com/snelling-a/nvim/commit/c295017f3cdce53bc36e83b102c495d07720b66a))
* **keymap:** window resizing ([6e1152c](https://github.com/snelling-a/nvim/commit/6e1152c061c1cad363c882c7038ac600ea6409ce))


### Miscellaneous

* **spell:** update spellfile ([f65ec3d](https://github.com/snelling-a/nvim/commit/f65ec3d25039adf4626f5a5df4b884fba4c5df18))
* **spell:** update spellfile ([3ac5d4e](https://github.com/snelling-a/nvim/commit/3ac5d4e8e349cfe16afc0c2f0d8f582c72f880ab))
* update plugins ([2c1aab6](https://github.com/snelling-a/nvim/commit/2c1aab64f6aa6144aef8a29132dceb5d25097fa5))
* update plugins ([4176c33](https://github.com/snelling-a/nvim/commit/4176c330f41cc558f43e47b6d6bc24af0d36ece7))
* update plugins ([cd0d5d5](https://github.com/snelling-a/nvim/commit/cd0d5d52da28df7176346700b3b7e0dfe9a47ca7))

## [8.8.0](https://github.com/snelling-a/nvim/compare/v8.7.0...v8.8.0) (2025-06-16)


### Features

* **bool:** javascript and/or ([2196ce5](https://github.com/snelling-a/nvim/commit/2196ce550bc2e2ca0d620993e5da715df450a992))


### Bug Fixes

* ui elements on disabled filetypes ([ee23712](https://github.com/snelling-a/nvim/commit/ee23712c181dfd20b7d4b0b6c138234df499ef3b))


### Miscellaneous

* **spell:** update spellfile ([aaab6db](https://github.com/snelling-a/nvim/commit/aaab6dbc8b2aa7677febdf648312e082d0eda65d))
* update plugins ([cde3b09](https://github.com/snelling-a/nvim/commit/cde3b09aaa5833e9cc1c75925c35713b0e9d0139))
* update plugins ([347e06a](https://github.com/snelling-a/nvim/commit/347e06ab03887eb6e87f83a04398a2ed668967bd))
* update plugins ([449fff8](https://github.com/snelling-a/nvim/commit/449fff85832f725b6c9f208aa584b72ca2c11f98))

## [8.7.0](https://github.com/snelling-a/nvim/compare/v8.6.0...v8.7.0) (2025-05-26)


### Features

* **bool:** add public/private ([30f1ae0](https://github.com/snelling-a/nvim/commit/30f1ae0a540b88d72c4d0d5b057bc4648016722d))
* **treesitter:** expand ensure enabled ([317c42a](https://github.com/snelling-a/nvim/commit/317c42a3c7a794a08d6cac6af0b1acb13c80452f))


### Bug Fixes

* **blink:** disable auto brackets ([943198c](https://github.com/snelling-a/nvim/commit/943198c7e2c701bf5f068a17e8bbd111dedaa1a7))
* **formatting:** prettier ([af176bd](https://github.com/snelling-a/nvim/commit/af176bd1b51ed059a5096474a704df1c76a7f86b))
* **lsp:** eslint ([f85cae3](https://github.com/snelling-a/nvim/commit/f85cae3d46c8f1cdd2bace831f3a590e9af81584))
* **maps:** copilot chat maps ([607898b](https://github.com/snelling-a/nvim/commit/607898bf9d25105642156213a53fdd4075c1194b))
* **toml:** formatting ([9771db6](https://github.com/snelling-a/nvim/commit/9771db65a095aacb5177f00552dc1c0be37b6710))


### Miscellaneous

* **spell:** update spellfile ([a63898d](https://github.com/snelling-a/nvim/commit/a63898db314a9f63500c809320b55cd99cc9e71d))
* update plugins ([900e7eb](https://github.com/snelling-a/nvim/commit/900e7ebb3496993635fbb1f0683e6f09592c5d0e))
* update plugins ([2f38ac2](https://github.com/snelling-a/nvim/commit/2f38ac229e32b929918c82113636d4b4c601cab5))

## [8.6.0](https://github.com/snelling-a/nvim/compare/v8.5.0...v8.6.0) (2025-05-10)


### Features

* **keys:** horizontal scroll ([f0627a9](https://github.com/snelling-a/nvim/commit/f0627a9711c5b70c5be8c9b3a257e4d948c1f7c6))
* **keys:** split line / comment&paste ([bb1d661](https://github.com/snelling-a/nvim/commit/bb1d6610f807dda19a94109e9d7b9e6b627c4c12))


### Bug Fixes

* **treesitter:** add luadoc to ensure_installed ([f2f1bcc](https://github.com/snelling-a/nvim/commit/f2f1bcc34550b5804073fb1fd0d01df0e2fc44b1))


### Miscellaneous

* delete unused method ([b574959](https://github.com/snelling-a/nvim/commit/b574959a7cb067de9b04354ef653b3513e44b7cc))
* **icons:** update icons ([a14c0e2](https://github.com/snelling-a/nvim/commit/a14c0e2515af1ad7a2a22d3d6d924245d09b07f4))
* **mason:** update for v2 ([82b495f](https://github.com/snelling-a/nvim/commit/82b495f6b9dd6312818e1d3d356e2a043bf96694))
* **spell:** update spellfile ([1e0fc7c](https://github.com/snelling-a/nvim/commit/1e0fc7c26bbe2c0671b62f602922ba8ab6d5a84f))
* **ui:** remove border = "rounded" ([096cc63](https://github.com/snelling-a/nvim/commit/096cc63702df7bca87d5f6e16dd5b7b093f48fe2))
* update plugins ([2f8d441](https://github.com/snelling-a/nvim/commit/2f8d441340a43d058bbc8fba541629cec8330ff2))

## [8.5.0](https://github.com/snelling-a/nvim/compare/v8.4.0...v8.5.0) (2025-05-05)


### Features

* **lsp:** terraform ([b3100a0](https://github.com/snelling-a/nvim/commit/b3100a0bdec0b8ddbb6988e708461be2179e6144))
* **lsp:** textDocument/documentColor ([2845c9a](https://github.com/snelling-a/nvim/commit/2845c9af6ca13091511420a525583b5f8deb7260))
* **typescript:** better type hover ([9b6b5a4](https://github.com/snelling-a/nvim/commit/9b6b5a443f870445700938dfd59bfcb72855bd21))


### Bug Fixes

* icons ([fd96020](https://github.com/snelling-a/nvim/commit/fd960204fe3c546b7bb19851f503ed3a5f6d0581))
* markdown ([45117ea](https://github.com/snelling-a/nvim/commit/45117ea2105658592f525e9b7e0d58173715d20c))


### Miscellaneous

* update plugins ([a8d5fe4](https://github.com/snelling-a/nvim/commit/a8d5fe43472a9424bfff3be7f319bd6adde82904))

## [8.4.0](https://github.com/snelling-a/nvim/compare/v8.3.0...v8.4.0) (2025-04-28)


### Features

* **git:** multispace/modifiable ([52066a7](https://github.com/snelling-a/nvim/commit/52066a705f8aa041cd846f7270ff3d893435f87a))
* **lsp:** folds ([032053e](https://github.com/snelling-a/nvim/commit/032053e5db5202c6fc35abb36de5f0671d2c5221))


### Miscellaneous

* **spell:** update spellfile ([506eedc](https://github.com/snelling-a/nvim/commit/506eedcc612dd65e31c0f8fb55948fa6dbad1e97))
* update plugins ([896467e](https://github.com/snelling-a/nvim/commit/896467e0956d0f0bf8a0c7717d06e371115bfe36))
* update plugins ([31261b5](https://github.com/snelling-a/nvim/commit/31261b5e509fa22f24108223d2cfe355e5482fe4))
* update plugins ([1b8ef8b](https://github.com/snelling-a/nvim/commit/1b8ef8b726af132a84dac013e7fddde77dd8172a))

## [8.3.0](https://github.com/snelling-a/nvim/compare/v8.2.0...v8.3.0) (2025-04-07)


### Features

* **words:** clear references on focus lost ([888646f](https://github.com/snelling-a/nvim/commit/888646fae3f1dc580961a35f3e2a8bea6b2dc94b))


### Bug Fixes

* **files:** git integration ([7ca4656](https://github.com/snelling-a/nvim/commit/7ca4656d73d74362e595941f1729597a430ee3a5))
* **lsp:** json schemas ([88ddd2f](https://github.com/snelling-a/nvim/commit/88ddd2ff418bb8106aad7d3d1edd13f21a2ecd70))
* **ui:** vim lsp icon ([0305fb9](https://github.com/snelling-a/nvim/commit/0305fb9a09d950d6d1750ddcd20ec7125cc124a1))
* vim.highlight is deprecated ([d4335cf](https://github.com/snelling-a/nvim/commit/d4335cfed75b93e8091a79c73c0332091fe5fcbe))


### Miscellaneous

* update plugins ([7bee1d1](https://github.com/snelling-a/nvim/commit/7bee1d1e57fb81fdd963f3e73172d221ef23b466))

## [8.2.0](https://github.com/snelling-a/nvim/compare/v8.1.0...v8.2.0) (2025-03-31)


### Features

* **copilot:** remove copilot from completion ([df10f59](https://github.com/snelling-a/nvim/commit/df10f59abc91dff7b3a1dcb62eb6e790b4e97224))
* titlestring ([f77eb06](https://github.com/snelling-a/nvim/commit/f77eb06b9c05e8a220696aceb67bf2c89b7b2cd1))
* treesitter repeat ([71d6637](https://github.com/snelling-a/nvim/commit/71d663790c710a512b32fff4a3a5711c292ea120))
* winborder = "rounded" ([391a22c](https://github.com/snelling-a/nvim/commit/391a22c75bf8ce56a7e7dadf610f13bae499e8fe))


### Bug Fixes

* disable line number in toggle term ([5204b8c](https://github.com/snelling-a/nvim/commit/5204b8c4ae3e4126043ad34f71f04695163885da))
* **lsp:** lua runtime/library ([64b2f75](https://github.com/snelling-a/nvim/commit/64b2f75e2ce43082510e470cf386ae6c46a93ff3))
* **types:** rename ([8341ee5](https://github.com/snelling-a/nvim/commit/8341ee57b69417d0898311cdeca6d9be250e27fb))
* use default `q` for man pages ([e315372](https://github.com/snelling-a/nvim/commit/e3153722acd2bf8a4ac626be864091cb5f3a5408))


### Miscellaneous

* **spell:** update spellfile ([eafc9e5](https://github.com/snelling-a/nvim/commit/eafc9e5f6ca3a9a5bd2788ceaba37de56a35ef0b))
* update plugins ([048051d](https://github.com/snelling-a/nvim/commit/048051daa5bde18fc97164849636727e556dbc55))

## [8.1.0](https://github.com/snelling-a/nvim/compare/v8.0.0...v8.1.0) (2025-03-25)


### Features

* **ftplugin:** qol ([fb7a25f](https://github.com/snelling-a/nvim/commit/fb7a25f8b441624aab845f21a8ea524f141e5983))
* **keymap:** resize window / spell picker ([f49930c](https://github.com/snelling-a/nvim/commit/f49930c1db5bef79a6553ab3f30622201f125a7d))
* **plugin:** bool ([0ecb5f7](https://github.com/snelling-a/nvim/commit/0ecb5f7851fcd5088f7d99e787b4373e5c3b98a6))


### Bug Fixes

* **types:** keymap mode ([53769dd](https://github.com/snelling-a/nvim/commit/53769ddadea18705beb8ce82e73caa4627b7bea4))


### Miscellaneous

* update plugins ([77747e4](https://github.com/snelling-a/nvim/commit/77747e47ebe3c16f5e5cb7d2f633b1e0927d38ac))

## [8.0.0](https://github.com/snelling-a/nvim/compare/v7.1.0...v8.0.0) (2025-03-21)


### ⚠ BREAKING CHANGES

* kickstart
* cleanup

### refactor

* cleanup ([5e5a97f](https://github.com/snelling-a/nvim/commit/5e5a97f83ea7a6c44e188c97babafd77c99eb85c))
* kickstart ([cb89492](https://github.com/snelling-a/nvim/commit/cb89492f9ac402e2f3c7ec7f6a79c7ca3e3284be))


### Features

* cool plugin ([430d604](https://github.com/snelling-a/nvim/commit/430d604e22bb3721f9b9dabc0ac2fe261c95b44a))
* filetype ([d0a2ee0](https://github.com/snelling-a/nvim/commit/d0a2ee023641979aa9eacf7a25c409066ae73b12))
* gx ([6a161c1](https://github.com/snelling-a/nvim/commit/6a161c1d6ffbf548318c31f0b75e4c605e53bcb6))
* **lsp:** notify words count ([e1b62db](https://github.com/snelling-a/nvim/commit/e1b62db85ec9c5f6318b4ddd11557490e996c3c5))
* **spell:** extract function to automate mkspell ([100b4e3](https://github.com/snelling-a/nvim/commit/100b4e3efa2e5a9d33d7967f0dbf0e36e751db45))
* statuscolumn ([73f1815](https://github.com/snelling-a/nvim/commit/73f181559102984d66fbc73c114a54fe95b1c413))
* statusline ([5cb9d21](https://github.com/snelling-a/nvim/commit/5cb9d211906e9f596ad808af07ccd932de2f1f7e))


### Bug Fixes

* **util:** use tbl_contains in is_filetype_disabled ([3e9b254](https://github.com/snelling-a/nvim/commit/3e9b254ec483bafe1a1ea814369eb3744cf5497f))


### Miscellaneous

* move vim runtime files ([0f3dc34](https://github.com/snelling-a/nvim/commit/0f3dc34a02c2962d9dc3bc37016a07dee2616221))
* **spell:** update spellfile ([f5917fd](https://github.com/snelling-a/nvim/commit/f5917fddf33a47645c5adf48b675912ad2b2c29a))
* update plugins ([8b916f4](https://github.com/snelling-a/nvim/commit/8b916f4a3304cbf117f90c48b9b9820f3d87af0c))
* update plugins ([b7449b5](https://github.com/snelling-a/nvim/commit/b7449b546ad3d7f3c02fe01eba71f7f34855e80d))
* update plugins ([4e4979b](https://github.com/snelling-a/nvim/commit/4e4979b53c5974f0867b30611952cc51d4d5dd10))
* update plugins ([3869e77](https://github.com/snelling-a/nvim/commit/3869e774e5aa0f3d7f42049dd74578ab6ac34af8))
* update plugins ([26b7fcf](https://github.com/snelling-a/nvim/commit/26b7fcf08003e3fc1b3e88d6f56972e890936371))
* update plugins ([a9e3f8d](https://github.com/snelling-a/nvim/commit/a9e3f8d72b70c26c71589296893343c0d2db3ac5))
* update plugins ([e0e01e6](https://github.com/snelling-a/nvim/commit/e0e01e64533268a97d29cce7dbb29a242f8579e4))
* update plugins ([196cea0](https://github.com/snelling-a/nvim/commit/196cea0ddd8e900be111c48eec35450696f22656))
* update plugins ([555dc33](https://github.com/snelling-a/nvim/commit/555dc33016b93786de878f97d094aa60b2364a24))
* update plugins ([878da10](https://github.com/snelling-a/nvim/commit/878da106f3ea3da9e3908876ffa1f3b62bb24dc7))

## [7.1.0](https://github.com/snelling-a/nvim/compare/v7.0.0...v7.1.0) (2025-01-07)


### Features

* toggle treesitter highlighting ([77d4b7c](https://github.com/snelling-a/nvim/commit/77d4b7c3efeedde07a2a0e07ca9a7de20ba6bb6d))


### Bug Fixes

* generate spell file on save ([ac299dd](https://github.com/snelling-a/nvim/commit/ac299dd618d13d953f5dd146bff480da7f7c187d))
* **grug-far:** set conceallevel=0 ([f00ac51](https://github.com/snelling-a/nvim/commit/f00ac51a9423d284b8a99f675c7aa9bab80be1f5))
* hipatterns in lua files ([0ba5524](https://github.com/snelling-a/nvim/commit/0ba552450743e3e516b53e2e69489f07fc5e6846))
* icons ([bd96920](https://github.com/snelling-a/nvim/commit/bd96920e6b25463a3ea9e3259ad0db2c216508ec))


### Miscellaneous

* **spell:** update dictionary ([12b81a9](https://github.com/snelling-a/nvim/commit/12b81a9d4e6ecd2b940db2bfc50cba7c9f2fc126))
* **spell:** update dictionary ([797e845](https://github.com/snelling-a/nvim/commit/797e84525f6a5b1595ac48db196cc3c0cc6f2ad1))
* update plugins ([78da953](https://github.com/snelling-a/nvim/commit/78da953ed40994294740bd73300e5ff463deadd6))
* update plugins ([9ca221c](https://github.com/snelling-a/nvim/commit/9ca221c50e1098ba4a32ad7ff5a404417c6df8a1))
* update plugins ([993845d](https://github.com/snelling-a/nvim/commit/993845db8e40e62bd3439be9c4eb8f57e9905a64))
* update plugins ([b5a8029](https://github.com/snelling-a/nvim/commit/b5a8029e494fea35b29b5dc62d55afc14dcd539c))

## [7.0.0](https://github.com/snelling-a/nvim/compare/v6.21.3...v7.0.0) (2024-12-27)


### ⚠ BREAKING CHANGES

* new config

### refactor

* new config ([599bb66](https://github.com/snelling-a/nvim/commit/599bb66dabe651f31fecdd11187f8275b83ac00b))


### Features

* global Config module ([fda9810](https://github.com/snelling-a/nvim/commit/fda981086e72e320c64771655415c1c6a91aafc0))
* override gx ([f33cf55](https://github.com/snelling-a/nvim/commit/f33cf55a55b6918129a41edb10e33d1187a9822f))
* override print / notify ([d790bbe](https://github.com/snelling-a/nvim/commit/d790bbe8fb649f4de8d4674a6b36133fa84a44e8))


### Bug Fixes

* github actions ([5404010](https://github.com/snelling-a/nvim/commit/540401046e4c55dc5a2a9bae8538399a7c09bfff))


### Miscellaneous

* delete abbrev ([5c585de](https://github.com/snelling-a/nvim/commit/5c585de7b7d0db53db5a81bfaea493937def021a))
* delete old ui ([a3b88f5](https://github.com/snelling-a/nvim/commit/a3b88f5328b47cbe1a23519140e199be33efde6d))
* delete old util ([c903d6c](https://github.com/snelling-a/nvim/commit/c903d6cdeb901c6417cacab26a0cac1a2e0f3d7e))

## [6.21.3](https://github.com/snelling-a/nvim/compare/v6.21.2...v6.21.3) (2024-04-16)


### Miscellaneous

* update plugins ([6f92edc](https://github.com/snelling-a/nvim/commit/6f92edcf960dd37df68a372077d4e411d6bcbafe))
* update plugins ([50e0ee6](https://github.com/snelling-a/nvim/commit/50e0ee697a782306de90a8b817015204d96266c3))
* update plugins ([692db78](https://github.com/snelling-a/nvim/commit/692db78f252eef1b95233782217de7206eef21d9))
* update plugins ([d5eee1a](https://github.com/snelling-a/nvim/commit/d5eee1ac48f9d7f30ab350a15b4ab03a569d283a))
* update plugins ([673d00d](https://github.com/snelling-a/nvim/commit/673d00dde84684abbacab9e0dbd041f810274f2d))
* update plugins ([24cfded](https://github.com/snelling-a/nvim/commit/24cfded3eed2d43eca9ff9e668adada26ad938ca))

## [6.21.2](https://github.com/snelling-a/nvim/compare/v6.21.1...v6.21.2) (2024-02-26)


### Bug Fixes

* types ([3cee6d9](https://github.com/snelling-a/nvim/commit/3cee6d901688d3514405b56dd27db818cd636458))

## [6.21.1](https://github.com/snelling-a/nvim/compare/v6.21.0...v6.21.1) (2024-02-19)


### Bug Fixes

* **statusline:** git component ([ff16e32](https://github.com/snelling-a/nvim/commit/ff16e32c7d2391e1d4cd482dda0f8e6d198c4a77))


### Miscellaneous

* reimpliment recording after api change ([45ad988](https://github.com/snelling-a/nvim/commit/45ad988100bf51228900c7e7b88e5bd085c25b28))
* update plugins ([9f745ac](https://github.com/snelling-a/nvim/commit/9f745acffa8d7b1afff2a410f763f7746a0aa75f))

## [6.21.0](https://github.com/snelling-a/nvim/compare/v6.20.0...v6.21.0) (2024-02-15)


### Features

* **comment:** add mapping for comment at eol ([c4d71f4](https://github.com/snelling-a/nvim/commit/c4d71f45cde51673e5bcf9962e59f3f0bf15ce69))


### Miscellaneous

* update plugins ([4723a49](https://github.com/snelling-a/nvim/commit/4723a493c7793b1f0e30ad2b7645f6b9ec8ad845))

## [6.20.0](https://github.com/snelling-a/nvim/compare/v6.19.0...v6.20.0) (2024-02-12)


### Features

* **indentscope:** remove try_as_border ([65b59d6](https://github.com/snelling-a/nvim/commit/65b59d6327e96af03986de5e4b1d59ccb064a84f))


### Bug Fixes

* **lsp:** server type in setup_language ([1c6270e](https://github.com/snelling-a/nvim/commit/1c6270e91935e977ef7d2844645dc8f76ddd1071))


### Miscellaneous

* update plugins ([0414ab4](https://github.com/snelling-a/nvim/commit/0414ab490e6b33f2e2e20175297cf09ba2fdcfb7))

## [6.19.0](https://github.com/snelling-a/nvim/compare/v6.18.0...v6.19.0) (2024-02-07)


### Features

* **lsp:** force floating window above cursor ([6960902](https://github.com/snelling-a/nvim/commit/6960902ee0f00c30a2d29630923c721e4d5e6898))


### Miscellaneous

* **gitsigns:** set attach_to_untracked = true ([dc993df](https://github.com/snelling-a/nvim/commit/dc993dfa662ad2f82c862cd7c384c452158cb71a))

## [6.18.0](https://github.com/snelling-a/nvim/compare/v6.17.0...v6.18.0) (2024-02-05)


### Features

* **lazy:** startup time ([b354529](https://github.com/snelling-a/nvim/commit/b354529a422953058b22a35d4518908629f04d89))


### Miscellaneous

* update plugins ([3e8b01a](https://github.com/snelling-a/nvim/commit/3e8b01a70c77f3cd24f889dc11633a14e4ef37e2))

## [6.17.0](https://github.com/snelling-a/nvim/compare/v6.16.3...v6.17.0) (2024-02-03)


### Features

* **treesitter:** don't highlight numbers in context ([1b9e124](https://github.com/snelling-a/nvim/commit/1b9e124b22e35b28d53b6cf7731565be18dafbe1))
* **treesitter:** use v for incremental selection ([63cbfdf](https://github.com/snelling-a/nvim/commit/63cbfdfacf26d7347d1e8a5874353b50d14a83c4))


### Miscellaneous

* update plugins ([238527e](https://github.com/snelling-a/nvim/commit/238527e10174afdc179dbdc352c7e9e24362ee41))
* update plugins ([06870bc](https://github.com/snelling-a/nvim/commit/06870bc0deed7fa402e83ea50b94eae9e2d38d07))

## [6.16.3](https://github.com/snelling-a/nvim/compare/v6.16.2...v6.16.3) (2024-01-24)


### Bug Fixes

* **keys:** add smap to keymap class ([fd7751d](https://github.com/snelling-a/nvim/commit/fd7751d5e4b1b31433b245efff2f29592c9e0f64))


### Miscellaneous

* update plugins ([354f9b2](https://github.com/snelling-a/nvim/commit/354f9b2ff59f5e3b2a98892094a72ea80f180232))

## [6.16.2](https://github.com/snelling-a/nvim/compare/v6.16.1...v6.16.2) (2024-01-20)


### Bug Fixes

* **mason:** lazy event/types ([1b13e7b](https://github.com/snelling-a/nvim/commit/1b13e7b3833a73c88891efbe1fb427d777e5d9ec))

## [6.16.1](https://github.com/snelling-a/nvim/compare/v6.16.0...v6.16.1) (2024-01-20)


### Bug Fixes

* **gx:** set keymap ([7033ab5](https://github.com/snelling-a/nvim/commit/7033ab58825ab8ae17b51e4e9a3b4c818371295e))


### Miscellaneous

* update filetype constants ([2dd8ff4](https://github.com/snelling-a/nvim/commit/2dd8ff47efd3795d0369beb386810820b0b24a63))
* update README ([4e1c6e9](https://github.com/snelling-a/nvim/commit/4e1c6e92c2a783f1d0b611ebf73c865fa294629a))

## [6.16.0](https://github.com/snelling-a/nvim/compare/v6.15.1...v6.16.0) (2024-01-20)


### Features

* **fzf:** add fzf as dependency for bfq ([2d1731f](https://github.com/snelling-a/nvim/commit/2d1731f9c1d65384fed60d43965420d42ff09b48))

## [6.15.1](https://github.com/snelling-a/nvim/compare/v6.15.0...v6.15.1) (2024-01-20)


### Bug Fixes

* **keys:** LazyKeys should be a table of tables ([53f2c63](https://github.com/snelling-a/nvim/commit/53f2c63ef0c2582fd1730b6489432c66717bf10b))


### Miscellaneous

* update plugins ([e725d67](https://github.com/snelling-a/nvim/commit/e725d67345f30a5731e63a62a4079fd57342dfd6))

## [6.15.0](https://github.com/snelling-a/nvim/compare/v6.14.0...v6.15.0) (2024-01-16)


### Features

* **checkhealth:** disable spelling ([1bb345d](https://github.com/snelling-a/nvim/commit/1bb345d8180ad040b123514c3a1a40e88c41ae81))

## [6.14.0](https://github.com/snelling-a/nvim/compare/v6.13.0...v6.14.0) (2024-01-16)


### Features

* mini.files ([55d498e](https://github.com/snelling-a/nvim/commit/55d498efc723ae22ffa13a441368358ddef0e1cc))

## [6.13.0](https://github.com/snelling-a/nvim/compare/v6.12.0...v6.13.0) (2024-01-16)


### Features

* **qf:** disable spelling ([b2b7bb3](https://github.com/snelling-a/nvim/commit/b2b7bb302c3e0d28e9107b7edcfe20abdf55dc3e))

## [6.12.0](https://github.com/snelling-a/nvim/compare/v6.11.2...v6.12.0) (2024-01-15)


### Features

* **qf:** cursorline ([7f136c8](https://github.com/snelling-a/nvim/commit/7f136c858e86567d72ec1814f0432c246900c43d))


### Miscellaneous

* update plugins ([68847b0](https://github.com/snelling-a/nvim/commit/68847b06742a75558138d7d774b35ae80784ce39))

## [6.11.2](https://github.com/snelling-a/nvim/compare/v6.11.1...v6.11.2) (2024-01-12)


### Bug Fixes

* general housekeeping ([c5c2ef3](https://github.com/snelling-a/nvim/commit/c5c2ef3c9d53e8c7334ad72e55c44d0b79d6ea76))


### Miscellaneous

* update plugins ([64d1cec](https://github.com/snelling-a/nvim/commit/64d1cec38a8962fc0ba44bc9e3ba74339df1ee72))

## [6.11.1](https://github.com/snelling-a/nvim/compare/v6.11.0...v6.11.1) (2024-01-07)


### Bug Fixes

* firenvim ([50e481d](https://github.com/snelling-a/nvim/commit/50e481d3142d763152e18ea6daa836e9c3ef57fc))


### Miscellaneous

* update plugins ([35a38c5](https://github.com/snelling-a/nvim/commit/35a38c56d08a8d29b1b56a5f27e8d382bc783647))
* update plugins ([8f69e72](https://github.com/snelling-a/nvim/commit/8f69e720927b5312d55d4de73f1f27bdeb3f6f96))

## [6.11.0](https://github.com/snelling-a/nvim/compare/v6.10.6...v6.11.0) (2023-12-19)


### Features

* Bw command ([f7a7a7b](https://github.com/snelling-a/nvim/commit/f7a7a7b4311fe1a872de075bb109bf634f3fb407))


### Bug Fixes

* require autocommand ([7e8b23a](https://github.com/snelling-a/nvim/commit/7e8b23ad436344fb049e66c473d288e45abf13a4))


### Miscellaneous

* update plugins ([4fcd965](https://github.com/snelling-a/nvim/commit/4fcd965d432425592825a7bdf1a7222aeae48248))

## [6.10.6](https://github.com/snelling-a/nvim/compare/v6.10.5...v6.10.6) (2023-12-18)


### Bug Fixes

* **logger:** convert error code to string ([d553e72](https://github.com/snelling-a/nvim/commit/d553e72aa2a6fb7751c299500a7017e2d3c3767d))

## [6.10.5](https://github.com/snelling-a/nvim/compare/v6.10.4...v6.10.5) (2023-12-18)


### Bug Fixes

* help keymaps ([6003a1d](https://github.com/snelling-a/nvim/commit/6003a1da27de86ab8f544bb48221c919605558cc))

## [6.10.4](https://github.com/snelling-a/nvim/compare/v6.10.3...v6.10.4) (2023-12-17)


### Bug Fixes

* **lsp:** capabilities ([ce50ddd](https://github.com/snelling-a/nvim/commit/ce50dddb210999734e119aab3eb10e702ca01dc8))

## [6.10.3](https://github.com/snelling-a/nvim/compare/v6.10.2...v6.10.3) (2023-12-16)


### Bug Fixes

* diagnostic signs ([ccdb3be](https://github.com/snelling-a/nvim/commit/ccdb3bed3c3f7e0a5dadbeceb489e1b76f63e34f))


### Miscellaneous

* update plugins ([35601d7](https://github.com/snelling-a/nvim/commit/35601d74576e0fa411fd62cc80062c6e5a94edc6))
* update plugins ([c63d68d](https://github.com/snelling-a/nvim/commit/c63d68d14ad6ee0ce53096be37a96ee31b7fcad1))

## [6.10.2](https://github.com/snelling-a/nvim/compare/v6.10.1...v6.10.2) (2023-12-15)


### Bug Fixes

* **mason:** ensure_installed loop ([08c331f](https://github.com/snelling-a/nvim/commit/08c331fb10d898c9e1f4b0b20ea053ed6c96aac9))

## [6.10.1](https://github.com/snelling-a/nvim/compare/v6.10.0...v6.10.1) (2023-12-15)


### Bug Fixes

* types ([a7831dd](https://github.com/snelling-a/nvim/commit/a7831dd4b8330d803b1b59be067577d4bf6990a2))

## [6.10.0](https://github.com/snelling-a/nvim/compare/v6.9.1...v6.10.0) (2023-12-15)


### Features

* unimapired features ([8b6927d](https://github.com/snelling-a/nvim/commit/8b6927d242e7844cfbe6e961ba9126e1d8793a3b))

## [6.9.1](https://github.com/snelling-a/nvim/compare/v6.9.0...v6.9.1) (2023-12-12)


### Bug Fixes

* **colorscheme:** don't load colorscheme in vscode ([542d317](https://github.com/snelling-a/nvim/commit/542d3173dfcab6df8c8c27cb0255d964bc143d7d))


### Miscellaneous

* update plugins ([96f100a](https://github.com/snelling-a/nvim/commit/96f100afd04b9b775b37beebc462a1138cb527c4))
* update plugins ([041926d](https://github.com/snelling-a/nvim/commit/041926d5be1c9b1ca89b8095909f1cd7c0e059f1))

## [6.9.0](https://github.com/snelling-a/nvim/compare/v6.8.0...v6.9.0) (2023-12-10)


### Features

* **logger:** error codes ([cb483fe](https://github.com/snelling-a/nvim/commit/cb483fe281621997aa6365d8223c50ea26bb60ea))


### Bug Fixes

* **logger:** types ([22f2a9e](https://github.com/snelling-a/nvim/commit/22f2a9ed14f8a44eb2eb86c9884033e6624529a1))

## [6.8.0](https://github.com/snelling-a/nvim/compare/v6.7.0...v6.8.0) (2023-12-08)


### Features

* **compiler:** javascript/jsx compiler ([fa962aa](https://github.com/snelling-a/nvim/commit/fa962aa942c900548d0f9bff98db80eca2d74352))


### Miscellaneous

* update plugins ([72303d1](https://github.com/snelling-a/nvim/commit/72303d17a5ba5c0737ce5d558ad42abc3f2cb82c))

## [6.7.0](https://github.com/snelling-a/nvim/compare/v6.6.1...v6.7.0) (2023-12-07)


### Features

* cmap make make! ([667991a](https://github.com/snelling-a/nvim/commit/667991aebdb061f519cd55492ebed88db998a3d9))

## [6.6.1](https://github.com/snelling-a/nvim/compare/v6.6.0...v6.6.1) (2023-12-06)


### Bug Fixes

* types in keymap ([eea4ab2](https://github.com/snelling-a/nvim/commit/eea4ab273f78ca55eca64e72314dbd96d587bbc7))

## [6.6.0](https://github.com/snelling-a/nvim/compare/v6.5.0...v6.6.0) (2023-12-06)


### Features

* use toggleterm ([e4fb291](https://github.com/snelling-a/nvim/commit/e4fb2918307cf2c8009ddee3495632b2d4f6da3f))


### Bug Fixes

* use logger ([9f72f77](https://github.com/snelling-a/nvim/commit/9f72f77755f781ed0d1eb6adf3b0dcfc5814d3e3))

## [6.5.0](https://github.com/snelling-a/nvim/compare/v6.4.0...v6.5.0) (2023-12-06)


### Features

* mini.pairs ([4b10d3e](https://github.com/snelling-a/nvim/commit/4b10d3e651677f85267b6e593a0b9cd7e580cc04))

## [6.4.0](https://github.com/snelling-a/nvim/compare/v6.3.0...v6.4.0) (2023-12-06)


### Features

* illuminate ([34f9758](https://github.com/snelling-a/nvim/commit/34f97585c2777d95743a3c9c77b3a424bf79067b))

## [6.3.0](https://github.com/snelling-a/nvim/compare/v6.2.0...v6.3.0) (2023-12-06)


### Features

* hardtime ([37a7b51](https://github.com/snelling-a/nvim/commit/37a7b516ebd19d1cd572672e41fedd0d323fb00a))

## [6.2.0](https://github.com/snelling-a/nvim/compare/v6.1.0...v6.2.0) (2023-12-06)


### Features

* enhanced_float_handler/stylize_markdown ([f6f358f](https://github.com/snelling-a/nvim/commit/f6f358fa82754d6d7477edf7e6532d5532aa9631))

## [6.1.0](https://github.com/snelling-a/nvim/compare/v6.0.0...v6.1.0) (2023-12-06)


### Features

* fidget ([c9b3082](https://github.com/snelling-a/nvim/commit/c9b308272270f770f79e48fb70b03f48e4c0389b))


### Bug Fixes

* call plugin init function ([a3a3bf6](https://github.com/snelling-a/nvim/commit/a3a3bf67832a0a4e7b5ec4d7a73d74b6f4f3db5c))


### Miscellaneous

* update plugins ([23ab776](https://github.com/snelling-a/nvim/commit/23ab7763014bad3294b72a6b09161738fddef2c8))

## [6.0.0](https://github.com/snelling-a/nvim/compare/v5.44.0...v6.0.0) (2023-12-05)


### ⚠ BREAKING CHANGES

* move statusline/column to lua/ui
* git
* completion
* lsp
* treesitter
* move core modules to lua directory

### refactor

* completion ([c15efa1](https://github.com/snelling-a/nvim/commit/c15efa1061c521da48458f1f9fb1dd81edebddaf))
* git ([c648c55](https://github.com/snelling-a/nvim/commit/c648c55f569dd4dcf7feddcc23916b770f1cab97))
* lsp ([070b25e](https://github.com/snelling-a/nvim/commit/070b25e5d668a4586650a99c3f7920e9700cc3b4))
* move core modules to lua directory ([f2028f0](https://github.com/snelling-a/nvim/commit/f2028f0b421ffd17f2ed803185c500ba8e2744a3))
* move statusline/column to lua/ui ([5431fdd](https://github.com/snelling-a/nvim/commit/5431fdd6047fa0a75c6d922aba3762ef9e720b7d))
* treesitter ([f71e2a6](https://github.com/snelling-a/nvim/commit/f71e2a696dc323983c7ecc51bf255315cca00ccc))


### Features

* FileLoaded lazy event ([842fc34](https://github.com/snelling-a/nvim/commit/842fc34142f5b44d2258b0f3868992f78833cb36))
* startup warnings ([b9dfb4f](https://github.com/snelling-a/nvim/commit/b9dfb4f395f3bba67139620c5424caf1ee3123f0))


### Miscellaneous

* update plugins ([4eedd8a](https://github.com/snelling-a/nvim/commit/4eedd8a56d6cf86834879f0c36298cef15a57ced))

## [5.44.0](https://github.com/snelling-a/nvim/compare/v5.43.0...v5.44.0) (2023-10-24)


### Features

* **cmdline:** popup/highlighting ([8928492](https://github.com/snelling-a/nvim/commit/89284925a006ed7748d082899a08e58f26057626))

## [5.43.0](https://github.com/snelling-a/nvim/compare/v5.42.3...v5.43.0) (2023-10-24)


### Features

* **cmdline:** wilder branches ([e7dec0b](https://github.com/snelling-a/nvim/commit/e7dec0bdffc30797e8195897c2caee8a64cc4249))

## [5.42.3](https://github.com/snelling-a/nvim/compare/v5.42.2...v5.42.3) (2023-10-24)


### Bug Fixes

* **ui:** package icon ([b2e9913](https://github.com/snelling-a/nvim/commit/b2e99134a2bc1295ec85abf978685992215a7015))

## [5.42.2](https://github.com/snelling-a/nvim/compare/v5.42.1...v5.42.2) (2023-10-20)


### Bug Fixes

* ui.select for lua_ls renam ([a4a53cf](https://github.com/snelling-a/nvim/commit/a4a53cf9c8cacb331a924d0d6b2f59067b95b33f))


### Miscellaneous

* update AverageDark colorscheme ([03b04f3](https://github.com/snelling-a/nvim/commit/03b04f30a1490681d0f5470aa9e82a1fa6fad23a))
* update AverageDark colorscheme ([75e4441](https://github.com/snelling-a/nvim/commit/75e4441106f19b3cd5d5ba8991d8ef595aac83b4))
* update AverageDark colorscheme ([e54f3ea](https://github.com/snelling-a/nvim/commit/e54f3ea38c236892e813c46f2b7dfa600f1e2b91))
* update plugins ([2662c5f](https://github.com/snelling-a/nvim/commit/2662c5fdeda9c0185d0cbbf8afe7f327b7c8596a))
* update plugins ([97bf8ee](https://github.com/snelling-a/nvim/commit/97bf8ee016991a5734acc301aba6080ee6a236b5))
* update plugins ([24756ee](https://github.com/snelling-a/nvim/commit/24756eed256bb64242152ad834e8c69bf5464f34))

## [5.42.1](https://github.com/snelling-a/nvim/compare/v5.42.0...v5.42.1) (2023-10-14)


### Bug Fixes

* **dap:** unknown opt for lazy spec ([b56ee60](https://github.com/snelling-a/nvim/commit/b56ee602ac4079ef3445ab41c5308792aa056edb))

## [5.42.0](https://github.com/snelling-a/nvim/compare/v5.41.3...v5.42.0) (2023-10-14)


### Features

* **lsp:** file renaming ([f856af1](https://github.com/snelling-a/nvim/commit/f856af1f771c7ef3ccde69da8eee7de3b13973b4))

## [5.41.3](https://github.com/snelling-a/nvim/compare/v5.41.2...v5.41.3) (2023-10-14)


### Bug Fixes

* Loop can be executed at most once. ([d2b6c67](https://github.com/snelling-a/nvim/commit/d2b6c67833dfd73127465c7f3a136d3473320d07))
* luacheck as linter ([4312d00](https://github.com/snelling-a/nvim/commit/4312d001e67b34823430e3ba060e58c5af760596))

## [5.41.2](https://github.com/snelling-a/nvim/compare/v5.41.1...v5.41.2) (2023-10-14)


### Bug Fixes

* **lua_ls:** move unusedLocalExclude to diagnostics ([3b84dd6](https://github.com/snelling-a/nvim/commit/3b84dd6179ee9a86f602687d0721fff9ce0600fe))

## [5.41.1](https://github.com/snelling-a/nvim/compare/v5.41.0...v5.41.1) (2023-10-14)


### Bug Fixes

* **help:** use bfq.hideWindow ([57c8f0c](https://github.com/snelling-a/nvim/commit/57c8f0c31bfa77073818ff2430a094c2669a9e15))


### Miscellaneous

* update AverageDark colorscheme ([7d9412b](https://github.com/snelling-a/nvim/commit/7d9412b56e88a13c949e02a9b955c566f4bcf319))
* update plugins ([b2494a8](https://github.com/snelling-a/nvim/commit/b2494a803b3f59b8dba21b664c9392d12488456f))

## [5.41.0](https://github.com/snelling-a/nvim/compare/v5.40.0...v5.41.0) (2023-10-13)


### Features

* keywordprg ([1531619](https://github.com/snelling-a/nvim/commit/15316194a6f9072df5ee895a0b00b30b45a47697))

## [5.40.0](https://github.com/snelling-a/nvim/compare/v5.39.0...v5.40.0) (2023-10-10)


### Features

* **coq:** coq completion ([e034c75](https://github.com/snelling-a/nvim/commit/e034c75ca45ea95923a93990bdc358b48e6409a5))


### Miscellaneous

* update plugins ([64e1069](https://github.com/snelling-a/nvim/commit/64e1069ce7070267fee4c1d0025110304f35860b))

## [5.39.0](https://github.com/snelling-a/nvim/compare/v5.38.0...v5.39.0) (2023-10-08)


### Features

* tabline ([7d8876d](https://github.com/snelling-a/nvim/commit/7d8876dfb60d6e1f74aa7fbfa56feed18cb2adb5))

## [5.38.0](https://github.com/snelling-a/nvim/compare/v5.37.1...v5.38.0) (2023-10-08)


### Features

* treesitter foldtext ([7014baa](https://github.com/snelling-a/nvim/commit/7014baaa8e8d798af6ef94313b79e30af2e61417))

## [5.37.1](https://github.com/snelling-a/nvim/compare/v5.37.0...v5.37.1) (2023-10-06)


### Bug Fixes

* **gitsigns:** don't use extmarks ([007db3d](https://github.com/snelling-a/nvim/commit/007db3d46c17b583b565918b00b2e0a478fde8b9))

## [5.37.0](https://github.com/snelling-a/nvim/compare/v5.36.0...v5.37.0) (2023-10-06)


### Features

* help keymaps ([7d85b11](https://github.com/snelling-a/nvim/commit/7d85b11405f9e1b985b1d80c84c0c11821969773))

## [5.36.0](https://github.com/snelling-a/nvim/compare/v5.35.3...v5.36.0) (2023-10-06)


### Features

* EditMacro user command ([391c99d](https://github.com/snelling-a/nvim/commit/391c99db5ee66cd28c24dc8382e47bd41a0b76f0))


### Miscellaneous

* update AverageDark colorscheme ([840b01e](https://github.com/snelling-a/nvim/commit/840b01ea10c12433ab7b4c5a8b35d2be8e6fe381))
* update plugins ([2c3310f](https://github.com/snelling-a/nvim/commit/2c3310fa9a21aaa61fa519d5494518f9a12356cd))

## [5.35.3](https://github.com/snelling-a/nvim/compare/v5.35.2...v5.35.3) (2023-10-05)


### Bug Fixes

* **dap:** sign definitions ([8e3526c](https://github.com/snelling-a/nvim/commit/8e3526ca6e5a73e3123bc9161da1c9eaa0ea039d))

## [5.35.2](https://github.com/snelling-a/nvim/compare/v5.35.1...v5.35.2) (2023-10-03)


### Bug Fixes

* vscode ([87ead26](https://github.com/snelling-a/nvim/commit/87ead260c61b45132368853d3c157bbf54aaedd4))

## [5.35.1](https://github.com/snelling-a/nvim/compare/v5.35.0...v5.35.1) (2023-10-03)


### Bug Fixes

* **cmp:** var assignments ([a6dbd06](https://github.com/snelling-a/nvim/commit/a6dbd068f38ff6d97b61ad0e35b292376faa9344))

## [5.35.0](https://github.com/snelling-a/nvim/compare/v5.34.4...v5.35.0) (2023-10-02)


### Features

* wilder ([03db7df](https://github.com/snelling-a/nvim/commit/03db7df2c70042f67304efcce9357b46080efd36))

## [5.34.4](https://github.com/snelling-a/nvim/compare/v5.34.3...v5.34.4) (2023-10-02)


### Bug Fixes

* **lsp:** typo ([7eb9201](https://github.com/snelling-a/nvim/commit/7eb920158a80913f4a61c36262eb32914a4076a0))


### Miscellaneous

* update AverageDark colorscheme ([08d63aa](https://github.com/snelling-a/nvim/commit/08d63aab28977e125a0eae1a65cc04965f845c1d))
* update plugins ([c09dec5](https://github.com/snelling-a/nvim/commit/c09dec5bc5fb7966f0d00c908effdaf05a3cbf89))

## [5.34.3](https://github.com/snelling-a/nvim/compare/v5.34.2...v5.34.3) (2023-10-02)


### Bug Fixes

* dressing code actions ([67863fe](https://github.com/snelling-a/nvim/commit/67863feb38672d4906919b9f049b5f2e63f7bd8c))

## [5.34.2](https://github.com/snelling-a/nvim/compare/v5.34.1...v5.34.2) (2023-10-01)


### Bug Fixes

* **fzf:** icons ([72d7f40](https://github.com/snelling-a/nvim/commit/72d7f40429c10c09e9df932f452fea9ed651b2df))

## [5.34.1](https://github.com/snelling-a/nvim/compare/v5.34.0...v5.34.1) (2023-10-01)


### Bug Fixes

* **keys:** trying to change buffer if none listed ([95b14f7](https://github.com/snelling-a/nvim/commit/95b14f74a7cd0c4c1c9b1b63146f20f058f717ec))


### Miscellaneous

* use vim.lsp.protocol.Methods ([7d07739](https://github.com/snelling-a/nvim/commit/7d077394126829cccdea1d38ac39e6cd5c64bbbb))

## [5.34.0](https://github.com/snelling-a/nvim/compare/v5.33.3...v5.34.0) (2023-10-01)


### Features

* **colorscheme:** palette ([949743a](https://github.com/snelling-a/nvim/commit/949743a8939746fb4588cbe641a20cacaab677a0))

## [5.33.3](https://github.com/snelling-a/nvim/compare/v5.33.2...v5.33.3) (2023-09-27)


### Bug Fixes

* **lsp:** add lsp to lua library ([4c053d7](https://github.com/snelling-a/nvim/commit/4c053d7ae3644a24d03913bf99c289b284ca621a))

## [5.33.2](https://github.com/snelling-a/nvim/compare/v5.33.1...v5.33.2) (2023-09-26)


### Bug Fixes

* statuscolumn border on special buffers ([e320b03](https://github.com/snelling-a/nvim/commit/e320b03b4697c6bc6ebe0a0e6a26e455b6ede657))


### Miscellaneous

* remove deprecated shortmess flags ([4993246](https://github.com/snelling-a/nvim/commit/499324674b3c1e7685e993c8a313773abe91da64))

## [5.33.1](https://github.com/snelling-a/nvim/compare/v5.33.0...v5.33.1) (2023-09-26)


### Bug Fixes

* SessionLoad command in starter ([75304ca](https://github.com/snelling-a/nvim/commit/75304ca9f40cadb0d62904ac46c5227ae3df24a6))

## [5.33.0](https://github.com/snelling-a/nvim/compare/v5.32.1...v5.33.0) (2023-09-26)


### Features

* scroll ([83d5f86](https://github.com/snelling-a/nvim/commit/83d5f86caf8fdf95af8a101992b01b686a03f599))

## [5.32.1](https://github.com/snelling-a/nvim/compare/v5.32.0...v5.32.1) (2023-09-26)


### Bug Fixes

* **lsp:** definition preview ([1766f6d](https://github.com/snelling-a/nvim/commit/1766f6d7dbbff3d226652be283a16e900d983df3))
* **lsp:** json formatting ([31e7f94](https://github.com/snelling-a/nvim/commit/31e7f94789443ebdf30c37a4531f1eb8d30d6b5c))


### Miscellaneous

* update cspell.json ([a19035f](https://github.com/snelling-a/nvim/commit/a19035f2edafa5e8b100176ccac598066a5a8144))
* update plugins ([d73f003](https://github.com/snelling-a/nvim/commit/d73f00374e4994a66cf5dd777b6701e86d8bfbde))

## [5.32.0](https://github.com/snelling-a/nvim/compare/v5.31.0...v5.32.0) (2023-09-25)


### Features

* MasonUpdateAll ([d78e387](https://github.com/snelling-a/nvim/commit/d78e3874d0a3324f3e35d4f6a9608b731b7172b7))

## [5.31.0](https://github.com/snelling-a/nvim/compare/v5.30.4...v5.31.0) (2023-09-25)


### Features

* indentscope -&gt; hlchunk ([7e7246d](https://github.com/snelling-a/nvim/commit/7e7246d8345225d164e08ee85039e8f0b5cdee42))

## [5.30.4](https://github.com/snelling-a/nvim/compare/v5.30.3...v5.30.4) (2023-09-25)


### Bug Fixes

* flit modes ([76f3cb6](https://github.com/snelling-a/nvim/commit/76f3cb6a73a7d02725260c9513f55f241daa8ecd))

## [5.30.3](https://github.com/snelling-a/nvim/compare/v5.30.2...v5.30.3) (2023-09-25)


### Bug Fixes

* **types:** extract util types ([ac7ee32](https://github.com/snelling-a/nvim/commit/ac7ee326795235966a961fa07c4df8f8e6f4faa1))

## [5.30.2](https://github.com/snelling-a/nvim/compare/v5.30.1...v5.30.2) (2023-09-25)


### Bug Fixes

* **lsp:** formatting ([9579389](https://github.com/snelling-a/nvim/commit/957938988a3922b87663e1748d2ea39b547c450d))

## [5.30.1](https://github.com/snelling-a/nvim/compare/v5.30.0...v5.30.1) (2023-09-25)


### Bug Fixes

* **keys:** jump to start of line ([d5676b3](https://github.com/snelling-a/nvim/commit/d5676b3eac09e2489e708bc379150b15c5529fa5))

## [5.30.0](https://github.com/snelling-a/nvim/compare/v5.29.1...v5.30.0) (2023-09-25)


### Features

* toggle autosave ([e7071ab](https://github.com/snelling-a/nvim/commit/e7071ab70f962fbe1250a6b4821f6f0ae6c854ef))

## [5.29.1](https://github.com/snelling-a/nvim/compare/v5.29.0...v5.29.1) (2023-09-25)


### Bug Fixes

* abbrev ([8d6da33](https://github.com/snelling-a/nvim/commit/8d6da33f6833282bd6f5882d2373bab57b304b62))

## [5.29.0](https://github.com/snelling-a/nvim/compare/v5.28.1...v5.29.0) (2023-09-25)


### Features

* statusline improvements ([a671b48](https://github.com/snelling-a/nvim/commit/a671b48752629b1a9e83ff0a2d651299007a7d78))

## [5.28.1](https://github.com/snelling-a/nvim/compare/v5.28.0...v5.28.1) (2023-09-25)


### Bug Fixes

* lazy types/ui ([7eaa26a](https://github.com/snelling-a/nvim/commit/7eaa26a5b2efb13d0859a67734b92bddbef73ec7))


### Miscellaneous

* update AverageDark colorscheme ([e006a29](https://github.com/snelling-a/nvim/commit/e006a298c2487511669373b5461a33c249dc6480))
* update plugins ([776facf](https://github.com/snelling-a/nvim/commit/776facf264035942c4b65422825e2d328c116044))

## [5.28.0](https://github.com/snelling-a/nvim/compare/v5.27.0...v5.28.0) (2023-09-21)


### Features

* keymap for neodev.sh ([a8b85d7](https://github.com/snelling-a/nvim/commit/a8b85d76c020effd0bcada7be1f5ec3298ee6077))


### Miscellaneous

* update AverageDark colorscheme ([bf10aa5](https://github.com/snelling-a/nvim/commit/bf10aa58dbb5647633fe3e19f1face1e10903506))
* update plugins ([185123c](https://github.com/snelling-a/nvim/commit/185123cddfc144767fab8df5b748a7a6718b3a9c))

## [5.27.0](https://github.com/snelling-a/nvim/compare/v5.26.0...v5.27.0) (2023-09-19)


### Features

* statusline improvements ([5c911c0](https://github.com/snelling-a/nvim/commit/5c911c0db2cdf9c9e2d0cb8c893dfdd548e7e9ff))

## [5.26.0](https://github.com/snelling-a/nvim/compare/v5.25.3...v5.26.0) (2023-09-19)


### Features

* use luacheck as compiler ([4ce465a](https://github.com/snelling-a/nvim/commit/4ce465a06597a49f5073a76377f8d4827c7c69ba))

## [5.25.3](https://github.com/snelling-a/nvim/compare/v5.25.2...v5.25.3) (2023-09-19)


### Bug Fixes

* center action keymaps ([eace026](https://github.com/snelling-a/nvim/commit/eace026d6118da30f4fc2b79c35bcd31d2dad1ff))

## [5.25.2](https://github.com/snelling-a/nvim/compare/v5.25.1...v5.25.2) (2023-09-19)


### Bug Fixes

* remove 'g' from leap lables ([c4d9b37](https://github.com/snelling-a/nvim/commit/c4d9b373c77340a0d7b54c10e3a868bbd01c53df))

## [5.25.1](https://github.com/snelling-a/nvim/compare/v5.25.0...v5.25.1) (2023-09-19)


### Bug Fixes

* shortmess/showmode ([5cf6957](https://github.com/snelling-a/nvim/commit/5cf69577554140cb724ec36d783d566e5ab19bf4))

## [5.25.0](https://github.com/snelling-a/nvim/compare/v5.24.0...v5.25.0) (2023-09-19)


### Features

* matchpairs ([8e6ec86](https://github.com/snelling-a/nvim/commit/8e6ec866950e817b9491c36e6cab7966c07f59bb))

## [5.24.0](https://github.com/snelling-a/nvim/compare/v5.23.5...v5.24.0) (2023-09-19)


### Features

* improve keymaps ([11f3102](https://github.com/snelling-a/nvim/commit/11f3102d2947c75b5a507f42dd7d9575645842d6))

## [5.23.5](https://github.com/snelling-a/nvim/compare/v5.23.4...v5.23.5) (2023-09-19)


### Bug Fixes

* shellcheck external-sources ([f781610](https://github.com/snelling-a/nvim/commit/f781610ddbc9c9b41cd8280e500dfa547c0794b9))

## [5.23.4](https://github.com/snelling-a/nvim/compare/v5.23.3...v5.23.4) (2023-09-19)


### Bug Fixes

* **cmp:** trigger load on CmdlineEnter ([e92d1d4](https://github.com/snelling-a/nvim/commit/e92d1d4412ee98e6907df64bab0e867f4eec2d65))


### Miscellaneous

* update AverageDark colorscheme ([a1b55c6](https://github.com/snelling-a/nvim/commit/a1b55c6f35bebd5bab266cefafa0e1af0131a382))
* update plugins ([61506f5](https://github.com/snelling-a/nvim/commit/61506f55d12f3cae934b58569289acee29918acb))

## [5.23.3](https://github.com/snelling-a/nvim/compare/v5.23.2...v5.23.3) (2023-09-18)


### Miscellaneous

* update AverageDark colorscheme ([7e76e9b](https://github.com/snelling-a/nvim/commit/7e76e9b4466fc95afbc51cc32a088793fc23dbcb))
* update plugins ([68936da](https://github.com/snelling-a/nvim/commit/68936da1a656129f263908c595d8f93be83822fd))

## [5.23.2](https://github.com/snelling-a/nvim/compare/v5.23.1...v5.23.2) (2023-09-15)


### Bug Fixes

* leap lables ([46fc969](https://github.com/snelling-a/nvim/commit/46fc9699c6eaa9ea0e521c370338056a8eb6aafe))

## [5.23.1](https://github.com/snelling-a/nvim/compare/v5.23.0...v5.23.1) (2023-09-15)


### Bug Fixes

* add colorschemes to list ([ece23fc](https://github.com/snelling-a/nvim/commit/ece23fcaba3ca3c41a2f78cc6febdcf156d21806))


### Miscellaneous

* vim.loop -&gt; vim.uv ([c6bf51c](https://github.com/snelling-a/nvim/commit/c6bf51c43489ae37ce0172ad1d27203665e75b51))

## [5.23.0](https://github.com/snelling-a/nvim/compare/v5.22.4...v5.23.0) (2023-09-15)


### Features

* colors ([760d63e](https://github.com/snelling-a/nvim/commit/760d63ef59bb0bd71bb532e45e888fffd2a53396))


### Miscellaneous

* update AverageDark colorscheme ([609e727](https://github.com/snelling-a/nvim/commit/609e72703f875ca93ad3c4db442508b2603c1451))
* update plugins ([327128e](https://github.com/snelling-a/nvim/commit/327128ea0beaf6f8ab8e2c13cc03f37f4aaa42da))

## [5.22.4](https://github.com/snelling-a/nvim/compare/v5.22.3...v5.22.4) (2023-09-14)


### Bug Fixes

* prevent creating session when no files open ([2e5f548](https://github.com/snelling-a/nvim/commit/2e5f548fda2a40bde1b74185bff47f8194a65da4))


### Miscellaneous

* update AverageDark colorscheme ([43d4ec0](https://github.com/snelling-a/nvim/commit/43d4ec0b17a643e6297497fb3c2fb62a4ab9802f))
* update plugins ([0ad6480](https://github.com/snelling-a/nvim/commit/0ad648066622e85a5d34273e5b46c87dc1d36873))

## [5.22.3](https://github.com/snelling-a/nvim/compare/v5.22.2...v5.22.3) (2023-09-13)


### Bug Fixes

* typo ([4833183](https://github.com/snelling-a/nvim/commit/4833183360409be3c06b29287b438830b3ae8222))

## [5.22.2](https://github.com/snelling-a/nvim/compare/v5.22.1...v5.22.2) (2023-09-13)


### Bug Fixes

* calling session ([04decc7](https://github.com/snelling-a/nvim/commit/04decc77b5b9bba991031b2a3185b8eac7f19ce5))


### Miscellaneous

* update AverageDark colorscheme ([63c117f](https://github.com/snelling-a/nvim/commit/63c117ffc98c37dae09d8d4332b48b5b91372b95))
* update plugins ([d923275](https://github.com/snelling-a/nvim/commit/d9232753d2c2951c48c8bd2fe9fa2074880942a0))

## [5.22.1](https://github.com/snelling-a/nvim/compare/v5.22.0...v5.22.1) (2023-09-12)


### Bug Fixes

* **session:** export get_separator method ([629204b](https://github.com/snelling-a/nvim/commit/629204bdf0d2e1def092a3fc37df6f5c52803344))


### Miscellaneous

* update AverageDark colorscheme ([96f8b5e](https://github.com/snelling-a/nvim/commit/96f8b5e2f9aa5d7bf66a5c9c4ca875a6a5986ee6))
* update plugins ([e9f880f](https://github.com/snelling-a/nvim/commit/e9f880fe5ebdb2fa9e0bb45c5ac5ca4635ef61ce))
* update plugins ([e9f880f](https://github.com/snelling-a/nvim/commit/e9f880fe5ebdb2fa9e0bb45c5ac5ca4635ef61ce))

## [5.22.0](https://github.com/snelling-a/nvim/compare/v5.21.1...v5.22.0) (2023-09-12)


### Features

* use unimpaired in gitsigns keymaps ([85cebca](https://github.com/snelling-a/nvim/commit/85cebcac1f2ce812809a59a5d49d205dd6d8ea9a))

## [5.21.1](https://github.com/snelling-a/nvim/compare/v5.21.0...v5.21.1) (2023-09-11)


### Bug Fixes

* add starter to no_format constants ([2cb2544](https://github.com/snelling-a/nvim/commit/2cb2544e183deb59bddd5b98cf37d582bf716781))

## [5.21.0](https://github.com/snelling-a/nvim/compare/v5.20.0...v5.21.0) (2023-09-11)


### Features

* boole ([b8f52da](https://github.com/snelling-a/nvim/commit/b8f52da417d305e22f57e93c0df138da381f0eb9))

## [5.20.0](https://github.com/snelling-a/nvim/compare/v5.19.1...v5.20.0) (2023-09-11)


### Features

* **start:** alpha -&gt; mini.starter ([30f501a](https://github.com/snelling-a/nvim/commit/30f501ad0c22127b415f8428f64f2ed8da690c8c))

## [5.19.1](https://github.com/snelling-a/nvim/compare/v5.19.0...v5.19.1) (2023-09-10)


### Bug Fixes

* **lsp:** config_files ([9bfccf8](https://github.com/snelling-a/nvim/commit/9bfccf811bef60212900dbca0a2e4e65cbc2f3f5))


### Miscellaneous

* move snytax out of after folder ([5c4c273](https://github.com/snelling-a/nvim/commit/5c4c273051c4e6a51a4380ae0ea66c856984cf23))

## [5.19.0](https://github.com/snelling-a/nvim/compare/v5.18.0...v5.19.0) (2023-09-08)


### Features

* jsx/tsx highlighting in markdown code blocks ([b464957](https://github.com/snelling-a/nvim/commit/b464957c6016ab1947016950dcf5c117d40b2d69))


### Miscellaneous

* update plugins ([f45dfe6](https://github.com/snelling-a/nvim/commit/f45dfe647037bd1f5e11148cd57d76af5b1eff93))

## [5.18.0](https://github.com/snelling-a/nvim/compare/v5.17.0...v5.18.0) (2023-09-07)


### Features

* use unimpaired for keymaps ([61eea3b](https://github.com/snelling-a/nvim/commit/61eea3b6bd7e2ab9d8d32d4015eb8bc4fd3d6926))

## [5.17.0](https://github.com/snelling-a/nvim/compare/v5.16.3...v5.17.0) (2023-09-07)


### Features

* **lsp:** don't show definition in references ([624e63b](https://github.com/snelling-a/nvim/commit/624e63b78e098b298f70c33195f7f1a8cfcac16b))

## [5.16.3](https://github.com/snelling-a/nvim/compare/v5.16.2...v5.16.3) (2023-09-07)


### Bug Fixes

* **lsp:** jump_to_location args ([f0c222f](https://github.com/snelling-a/nvim/commit/f0c222f965303e46f91c3a37c997b54010654876))

## [5.16.2](https://github.com/snelling-a/nvim/compare/v5.16.1...v5.16.2) (2023-09-06)


### Bug Fixes

* **ui:** statusine treesitter highlght ([c9a95db](https://github.com/snelling-a/nvim/commit/c9a95db46616085102c662cd5a23ec7cea096927))


### Miscellaneous

* update plugins ([449436c](https://github.com/snelling-a/nvim/commit/449436c8f5f356770d4576aec7b5612e888fabe0))

## [5.16.1](https://github.com/snelling-a/nvim/compare/v5.16.0...v5.16.1) (2023-09-04)


### Miscellaneous

* update plugins ([1186bfd](https://github.com/snelling-a/nvim/commit/1186bfd78c3f1b9825ce90ee6659e0673410add6))

## [5.16.0](https://github.com/snelling-a/nvim/compare/v5.15.4...v5.16.0) (2023-09-01)


### Features

* **qf:** easy close/cfilter ([af1b209](https://github.com/snelling-a/nvim/commit/af1b2090d62148ddc0a2b8046ea8007d3c210c27))

## [5.15.4](https://github.com/snelling-a/nvim/compare/v5.15.3...v5.15.4) (2023-09-01)


### Bug Fixes

* **qf:** syntax highlighting ([3ef5ff4](https://github.com/snelling-a/nvim/commit/3ef5ff4966fa242c2a82649b42bbc750a9f6d4e2))

## [5.15.3](https://github.com/snelling-a/nvim/compare/v5.15.2...v5.15.3) (2023-09-01)


### Bug Fixes

* dev dir fallback ([abcc43b](https://github.com/snelling-a/nvim/commit/abcc43b61f725714fd4a818d223c12a3e59086a9))


### Miscellaneous

* update plugins ([e1f08e2](https://github.com/snelling-a/nvim/commit/e1f08e261706fe46801e0a18f3efcd282a783741))
* update plugins ([6439d9c](https://github.com/snelling-a/nvim/commit/6439d9c20245f9d4dc38efc9642d9ddc22097d40))

## [5.15.2](https://github.com/snelling-a/nvim/compare/v5.15.1...v5.15.2) (2023-08-31)


### Miscellaneous

* **spell:** update cspell.json/fix typos ([38f00b7](https://github.com/snelling-a/nvim/commit/38f00b7e9e71a8fedc9db4f296b011916376ab63))

## [5.15.1](https://github.com/snelling-a/nvim/compare/v5.15.0...v5.15.1) (2023-08-31)


### Miscellaneous

* update plugins ([0b27c70](https://github.com/snelling-a/nvim/commit/0b27c701ce9d8871e32fead5d1966fe88bdc9e1b))

## [5.15.0](https://github.com/snelling-a/nvim/compare/v5.14.2...v5.15.0) (2023-08-31)


### Features

* qf improvements ([8bf1b6d](https://github.com/snelling-a/nvim/commit/8bf1b6d68d40814349baa9a0f2573b9230b17464))

## [5.14.2](https://github.com/snelling-a/nvim/compare/v5.14.1...v5.14.2) (2023-08-31)


### Bug Fixes

* **ui:** use text for signs instead of icon ([80be195](https://github.com/snelling-a/nvim/commit/80be195582bde08010f1215ed115ae8d81fcdd7d))

## [5.14.1](https://github.com/snelling-a/nvim/compare/v5.14.0...v5.14.1) (2023-08-31)


### Bug Fixes

* **obsidian:** typo ([3f80777](https://github.com/snelling-a/nvim/commit/3f807776a7869f1d08382bf78490029230f9612b))
* parenthasis ([f9aa42a](https://github.com/snelling-a/nvim/commit/f9aa42ae698c63fa0b1d29f9c26025f74983c5a0))
* path typo ([7112390](https://github.com/snelling-a/nvim/commit/711239070ad94403ddb1c0a31284e0c2105512aa))

## [5.14.0](https://github.com/snelling-a/nvim/compare/v5.13.3...v5.14.0) (2023-08-31)


### Features

* **lsp:** peek/jump to definition ([ceba0a2](https://github.com/snelling-a/nvim/commit/ceba0a247f7ffdc729c9b58d73350239f053e5de))

## [5.13.3](https://github.com/snelling-a/nvim/compare/v5.13.2...v5.13.3) (2023-08-31)


### Bug Fixes

* **keys:** jump to end of line ([d1b3afc](https://github.com/snelling-a/nvim/commit/d1b3afca7853477e3c0d605d3dfdd6fa023e5ca5))

## [5.13.2](https://github.com/snelling-a/nvim/compare/v5.13.1...v5.13.2) (2023-08-29)


### Bug Fixes

* **lsp:** diagnostic icons ([f7951c0](https://github.com/snelling-a/nvim/commit/f7951c00a54c331ea765d0fb7439e6472516ede3))

## [5.13.1](https://github.com/snelling-a/nvim/compare/v5.13.0...v5.13.1) (2023-08-29)


### Bug Fixes

* toml formatting ([b758013](https://github.com/snelling-a/nvim/commit/b7580131c5837efe0db80478768dff123673534a))


### Miscellaneous

* update plugins ([b289aad](https://github.com/snelling-a/nvim/commit/b289aadd0cc5dea52207efc317bf5f9e58aa39c9))

## [5.13.0](https://github.com/snelling-a/nvim/compare/v5.12.1...v5.13.0) (2023-08-28)


### Features

* **treesitter:** map jump to context ([5042416](https://github.com/snelling-a/nvim/commit/504241691f0759fb0cb64f5b0dcdd5f168e98ef2))

## [5.12.1](https://github.com/snelling-a/nvim/compare/v5.12.0...v5.12.1) (2023-08-28)


### Bug Fixes

* **treesitter:** function goto_previous kemaps ([373f3ae](https://github.com/snelling-a/nvim/commit/373f3aed6e19f6db5b871b4b2753c9a8011a0b4d))

## [5.12.0](https://github.com/snelling-a/nvim/compare/v5.11.0...v5.12.0) (2023-08-28)


### Features

* **vscode:** improve opts and keymaps ([3945d0b](https://github.com/snelling-a/nvim/commit/3945d0b3420db9d547be02a0acf6eb11b251737b))

## [5.11.0](https://github.com/snelling-a/nvim/compare/v5.10.2...v5.11.0) (2023-08-28)


### Features

* nvim-spider ([1a2c23c](https://github.com/snelling-a/nvim/commit/1a2c23ce397b45faf8a831cd7fbf8de10a561493))

## [5.10.2](https://github.com/snelling-a/nvim/compare/v5.10.1...v5.10.2) (2023-08-28)


### Bug Fixes

* **obsidian:** note_id_function ([5a356a1](https://github.com/snelling-a/nvim/commit/5a356a12a6a8c4a2ee7a359ef0887b26b1cd6266))

## [5.10.1](https://github.com/snelling-a/nvim/compare/v5.10.0...v5.10.1) (2023-08-28)


### Bug Fixes

* flit usage ([a0bb94c](https://github.com/snelling-a/nvim/commit/a0bb94c1c4a9cb02aa7d8defbc44389e4e65afec))

## [5.10.0](https://github.com/snelling-a/nvim/compare/v5.9.0...v5.10.0) (2023-08-28)


### Features

* abbreviations ([c7b328d](https://github.com/snelling-a/nvim/commit/c7b328d6a80dfbde1a7a05cecf2250391b14c6c8))

## [5.9.0](https://github.com/snelling-a/nvim/compare/v5.8.2...v5.9.0) (2023-08-28)


### Features

* statusline ([66eea7d](https://github.com/snelling-a/nvim/commit/66eea7d1ef2084e9529199035e4842236ee98664))

## [5.8.2](https://github.com/snelling-a/nvim/compare/v5.8.1...v5.8.2) (2023-08-28)


### Bug Fixes

* **keys:** global search and replace spacing ([4f3162a](https://github.com/snelling-a/nvim/commit/4f3162aae9a650561d19f0e907c61df3610d127f))


### Miscellaneous

* update plugins ([b6a8514](https://github.com/snelling-a/nvim/commit/b6a8514fb731f6c998e8f34ca1db74e67f029098))

## [5.8.1](https://github.com/snelling-a/nvim/compare/v5.8.0...v5.8.1) (2023-08-27)


### Bug Fixes

* **keymap:** remap : to ; ([8de7125](https://github.com/snelling-a/nvim/commit/8de7125d41d1bb77a1f739097e4e9de79f77dc06))

## [5.8.0](https://github.com/snelling-a/nvim/compare/v5.7.1...v5.8.0) (2023-08-27)


### Features

* fugitive blame cursor line ([f82df33](https://github.com/snelling-a/nvim/commit/f82df3352d803277ee6701b8b0be6c8cd0ff2608))

## [5.7.1](https://github.com/snelling-a/nvim/compare/v5.7.0...v5.7.1) (2023-08-23)


### Bug Fixes

* icons ([82bcf7c](https://github.com/snelling-a/nvim/commit/82bcf7c0b47ca1195b9dafaef8436c4d9adfdb8e))

## [5.7.0](https://github.com/snelling-a/nvim/compare/v5.6.3...v5.7.0) (2023-08-23)


### Features

* **keys:** unimpaired ([a38fffb](https://github.com/snelling-a/nvim/commit/a38fffb095960d0a36a7742b3b4271d65a5ac439))
* opts ([ea91ab7](https://github.com/snelling-a/nvim/commit/ea91ab7ee0ecc05f51764aad46e166c5311afe55))


### Miscellaneous

* update plugins ([4ab4e97](https://github.com/snelling-a/nvim/commit/4ab4e97cca81bd301022c43a411308e5f2720aa1))

## [5.6.3](https://github.com/snelling-a/nvim/compare/v5.6.2...v5.6.3) (2023-08-21)


### Miscellaneous

* **spell:** update cspell.json ([f298836](https://github.com/snelling-a/nvim/commit/f298836dc0c490d070e1cef577d8f1c02765a256))
* update average_dark ([f785bcf](https://github.com/snelling-a/nvim/commit/f785bcfe746f6c1a3ab2b59ac4a7423c6f075a30))
* update plugins ([2603a50](https://github.com/snelling-a/nvim/commit/2603a5058669ceb8b00b137716f327422865c3d9))

## [5.6.2](https://github.com/snelling-a/nvim/compare/v5.6.1...v5.6.2) (2023-08-18)


### Bug Fixes

* **lsp:** typescript-tools ([61ac6bd](https://github.com/snelling-a/nvim/commit/61ac6bd3195b6e4c0b5c5f65cfb596019f2f9bdf))


### Miscellaneous

* update plugins ([98fd07e](https://github.com/snelling-a/nvim/commit/98fd07e5da40407d729c221bbd37e72a6cb3f931))

## [5.6.1](https://github.com/snelling-a/nvim/compare/v5.6.0...v5.6.1) (2023-08-17)


### Bug Fixes

* **lsp:** disable jsonlsp formatting ([be4ece5](https://github.com/snelling-a/nvim/commit/be4ece5c71955df581a53aa752910f8623f73938))
* **treesitter:** remove exclude children directive ([8741121](https://github.com/snelling-a/nvim/commit/87411216d353edd442a86389efdcadf7da9df144))


### Miscellaneous

* **spell:** update cspell.json ([d9f394a](https://github.com/snelling-a/nvim/commit/d9f394a3468d01a9e70cebf96043186c8ef595dd))

## [5.6.0](https://github.com/snelling-a/nvim/compare/v5.5.1...v5.6.0) (2023-08-17)


### Features

* icon-picker ([984bde4](https://github.com/snelling-a/nvim/commit/984bde4410e5198eea758ea5c585f32d08080251))

## [5.5.1](https://github.com/snelling-a/nvim/compare/v5.5.0...v5.5.1) (2023-08-17)


### Bug Fixes

* lf ([9cdbe7c](https://github.com/snelling-a/nvim/commit/9cdbe7c72893e52e9087d61b5a50c449e1a1d25b))


### Miscellaneous

* update plugins ([de0d876](https://github.com/snelling-a/nvim/commit/de0d876aafc474561b0a72fc6a942b9a5b7dd955))

## [5.5.0](https://github.com/snelling-a/nvim/compare/v5.4.1...v5.5.0) (2023-08-16)


### Features

* Gvdiffsplit as fugitive.cmd ([afc83e3](https://github.com/snelling-a/nvim/commit/afc83e39c89a6c84e80998bc887ddf492e24186b))
* toggle wrap ([c1ad2f6](https://github.com/snelling-a/nvim/commit/c1ad2f66993c05bfc775af870c628f0aed9f1612))

## [5.4.1](https://github.com/snelling-a/nvim/compare/v5.4.0...v5.4.1) (2023-08-16)


### Bug Fixes

* import cost ([4c9f5ce](https://github.com/snelling-a/nvim/commit/4c9f5ce66dac01a6c9b42aea21fb86277ab41ff7))

## [5.4.0](https://github.com/snelling-a/nvim/compare/v5.3.1...v5.4.0) (2023-08-16)


### Features

* notifier ([54f2559](https://github.com/snelling-a/nvim/commit/54f255935de8aa54038dc1a22238a6c31e1fd77a))


### Miscellaneous

* **spell:** update cspell.json ([ff2b811](https://github.com/snelling-a/nvim/commit/ff2b8118e94f502d3db4ee5ef6689aacfffd43a8))
* update plugins ([70cead0](https://github.com/snelling-a/nvim/commit/70cead01b81c16010b61e3d3b3af0c77c313803c))

## [5.3.1](https://github.com/snelling-a/nvim/compare/v5.3.0...v5.3.1) (2023-08-15)


### Bug Fixes

* remove query from no format list ([743ebf1](https://github.com/snelling-a/nvim/commit/743ebf1f72434cd78e9d7cf5f01aca3ec2740c3b))

## [5.3.0](https://github.com/snelling-a/nvim/compare/v5.2.0...v5.3.0) (2023-08-15)


### Features

* lua format user command ([01c7c77](https://github.com/snelling-a/nvim/commit/01c7c7783abd21a80dc70b8fee81356126fa4578))

## [5.2.0](https://github.com/snelling-a/nvim/compare/v5.1.1...v5.2.0) (2023-08-15)


### Features

* typescript ([4839904](https://github.com/snelling-a/nvim/commit/48399044be992836a7f8571fdd8032b270767f2d))


### Miscellaneous

* **spell:** update cspell.json ([896dc9c](https://github.com/snelling-a/nvim/commit/896dc9cfd68ea50d2f1be32ac3db6a42c38ae97d))
* update plugins ([4e20576](https://github.com/snelling-a/nvim/commit/4e20576e5446ddafab03db91baa62556ccfed6ec))

## [5.1.1](https://github.com/snelling-a/nvim/compare/v5.1.0...v5.1.1) (2023-08-14)


### Miscellaneous

* update plugins ([f80fb0c](https://github.com/snelling-a/nvim/commit/f80fb0caab62f628efbf78e229b63392b9467194))

## [5.1.0](https://github.com/snelling-a/nvim/compare/v5.0.1...v5.1.0) (2023-08-13)


### Features

* **git:** gitcommit ftplugin ([4c9728b](https://github.com/snelling-a/nvim/commit/4c9728bb1ad82df6943156199881fe73eef80677))


### Miscellaneous

* **colors:** update average-dark ([05dc48f](https://github.com/snelling-a/nvim/commit/05dc48f3d365281ca71448d302364471fb6c62e4))

## [5.0.1](https://github.com/snelling-a/nvim/compare/v5.0.0...v5.0.1) (2023-08-10)


### Miscellaneous

* update plugins ([f4bf09d](https://github.com/snelling-a/nvim/commit/f4bf09de7c99f565565600af489a1bd620486f78))

## [5.0.0](https://github.com/snelling-a/nvim/compare/v4.26.1...v5.0.0) (2023-08-09)


### ⚠ BREAKING CHANGES

* **lsp:** deprecate null-ls

### Features

* **lsp:** migrate lint/format to efm ([2531232](https://github.com/snelling-a/nvim/commit/2531232f6cee391eb276d90307db3bb38806a2ae))


### Miscellaneous

* **spell:** update cspell.json ([e35af80](https://github.com/snelling-a/nvim/commit/e35af80585a8bae7f6abf40c280a01a41e2f5bcd))

## [4.26.1](https://github.com/snelling-a/nvim/compare/v4.26.0...v4.26.1) (2023-08-09)


### Bug Fixes

* **treesitter:** comment highlights ([3184508](https://github.com/snelling-a/nvim/commit/3184508f01758d3d4eacc57ed7a1bc98e4621f79))


### Miscellaneous

* update plugins ([584a6ee](https://github.com/snelling-a/nvim/commit/584a6eeaf5ffffbb95ba5c0247dbceb811484174))

## [4.26.0](https://github.com/snelling-a/nvim/compare/v4.25.0...v4.26.0) (2023-08-07)


### Features

* **treesitter:** queries ([34eef81](https://github.com/snelling-a/nvim/commit/34eef81d56c8e4365662ab7c411635f975ac0434))


### Bug Fixes

* **treesitter:** textobjects ([5671df6](https://github.com/snelling-a/nvim/commit/5671df6f6d55e9a5ba1a49a6e25517047094f352))


### Miscellaneous

* update plugins ([b274103](https://github.com/snelling-a/nvim/commit/b2741037cf1d158be9142d3f8ff40e0b9b438f1b))
* update plugins ([8dd86ba](https://github.com/snelling-a/nvim/commit/8dd86bafd49e977f80ba60b30b1c3e43a8db68d2))

## [4.25.0](https://github.com/snelling-a/nvim/compare/v4.24.3...v4.25.0) (2023-08-01)


### Features

* path logic ([b9000ee](https://github.com/snelling-a/nvim/commit/b9000eeab731ce903b3b56056ea8708fe4ab3339))

## [4.24.3](https://github.com/snelling-a/nvim/compare/v4.24.2...v4.24.3) (2023-08-01)


### Miscellaneous

* **spell:** update cspell.json ([b5a3c4f](https://github.com/snelling-a/nvim/commit/b5a3c4f44fb48576b6887245047e88406c752bea))
* update plugins ([240b671](https://github.com/snelling-a/nvim/commit/240b671908a4c62c5c87371b1ed94ca6c930b086))

## [4.24.2](https://github.com/snelling-a/nvim/compare/v4.24.1...v4.24.2) (2023-07-31)


### Bug Fixes

* autocmd to trim trailing whitespace ([db242cd](https://github.com/snelling-a/nvim/commit/db242cd4ba0f31ff64b98210728d6c184b358c98))
* trim trailing whitespace ([d5e6ea4](https://github.com/snelling-a/nvim/commit/d5e6ea42ab61c34aae083706f9cd9e9fc17d83da))

## [4.24.1](https://github.com/snelling-a/nvim/compare/v4.24.0...v4.24.1) (2023-07-31)


### Bug Fixes

* typo ([2a0d7c7](https://github.com/snelling-a/nvim/commit/2a0d7c710ce0a7f4ac1dafb0b88bc958914f6720))

## [4.24.0](https://github.com/snelling-a/nvim/compare/v4.23.2...v4.24.0) (2023-07-31)


### Features

* change gx search engine ([5f6f07b](https://github.com/snelling-a/nvim/commit/5f6f07bf3617a3dcf918db1d3c6c04eaa98d6c9f))


### Miscellaneous

* update plugins ([ee96124](https://github.com/snelling-a/nvim/commit/ee9612428578e24dddfa55a96d013845ce42562c))

## [4.23.2](https://github.com/snelling-a/nvim/compare/v4.23.1...v4.23.2) (2023-07-29)


### Miscellaneous

* **spell:** update cspell.json ([9424ed0](https://github.com/snelling-a/nvim/commit/9424ed00b0792306545a79b6f5641c60e1c06ebb))
* update plugins ([e7466cb](https://github.com/snelling-a/nvim/commit/e7466cbfb7e997b85892582115ca10ca992263c8))

## [4.23.1](https://github.com/snelling-a/nvim/compare/v4.23.0...v4.23.1) (2023-07-26)


### Bug Fixes

* window picker options ([10a66dd](https://github.com/snelling-a/nvim/commit/10a66dd4dba5f9ea894fe59ba540a5ad333f0895))


### Miscellaneous

* update plugins ([897a0b4](https://github.com/snelling-a/nvim/commit/897a0b42121274f0e7cbb9d45bf3fc24f65dc1c0))

## [4.23.0](https://github.com/snelling-a/nvim/compare/v4.22.1...v4.23.0) (2023-07-26)


### Features

* known_hosts highlighting ([255dfce](https://github.com/snelling-a/nvim/commit/255dfce08476715aae59b02d6ffccc30bd4125c0))

## [4.22.1](https://github.com/snelling-a/nvim/compare/v4.22.0...v4.22.1) (2023-07-25)


### Bug Fixes

* ripgrep args ([6492bbe](https://github.com/snelling-a/nvim/commit/6492bbe3f490f5fee0c38ac79e68923c42f42fd4))


### Miscellaneous

* update README ([fb1b1be](https://github.com/snelling-a/nvim/commit/fb1b1bef0f698a0e2323e1f1547bd024527c46fa))

## [4.22.0](https://github.com/snelling-a/nvim/compare/v4.21.0...v4.22.0) (2023-07-25)


### Features

* QOL keymaps ([5f0e23e](https://github.com/snelling-a/nvim/commit/5f0e23e2ef8cedf08ea3b27b00629877bbad2182))

## [4.21.0](https://github.com/snelling-a/nvim/compare/v4.20.0...v4.21.0) (2023-07-25)


### Features

* carbon-now ([a5224fe](https://github.com/snelling-a/nvim/commit/a5224fea7071e137fae7851a578b5990004644d4))
* gx ([b6016d2](https://github.com/snelling-a/nvim/commit/b6016d2792c8e4a74a7d842246fce4c4de0ebd15))

## [4.20.0](https://github.com/snelling-a/nvim/compare/v4.19.1...v4.20.0) (2023-07-25)


### Features

* ftdetect helper function ([83be9d6](https://github.com/snelling-a/nvim/commit/83be9d6488d640d338d76e4b82d5952d86df8d48))


### Bug Fixes

* move jsx ftdetect -&gt; ftplugin ([24c330c](https://github.com/snelling-a/nvim/commit/24c330c55b199026459fb6174e7b6781ebf3508a))


### Miscellaneous

* update plugins ([695acdb](https://github.com/snelling-a/nvim/commit/695acdb79cfdf8ca86b46434c43682db87f80ccc))

## [4.19.1](https://github.com/snelling-a/nvim/compare/v4.19.0...v4.19.1) (2023-07-24)


### Bug Fixes

* generate_readme script ([707a6e5](https://github.com/snelling-a/nvim/commit/707a6e553a76126557207bf2870063bf9dc98659))

## [4.19.0](https://github.com/snelling-a/nvim/compare/v4.18.5...v4.19.0) (2023-07-21)


### Features

* wild opts ([e9aff41](https://github.com/snelling-a/nvim/commit/e9aff414e38fa62e81ae8d40c7a57488a9059b11))


### Miscellaneous

* **spell:** update cspell.json ([6d69436](https://github.com/snelling-a/nvim/commit/6d6943665dcf4193db750217ae886b677978f99e))
* update plugins ([54e2050](https://github.com/snelling-a/nvim/commit/54e2050f0f8d25843d667add584f7d455fc829e3))

## [4.18.5](https://github.com/snelling-a/nvim/compare/v4.18.4...v4.18.5) (2023-07-20)


### Bug Fixes

* **treesitter:** use default compiler ([afacac6](https://github.com/snelling-a/nvim/commit/afacac6a854637c11949196a3821b71a9b9db7d3))


### Miscellaneous

* update plugins ([06b19b6](https://github.com/snelling-a/nvim/commit/06b19b688b60cec3ea5dbc16d2662e5283cdeb92))

## [4.18.4](https://github.com/snelling-a/nvim/compare/v4.18.3...v4.18.4) (2023-07-19)


### Miscellaneous

* update plugins ([acee68f](https://github.com/snelling-a/nvim/commit/acee68fdfeb2a59549be12ee4c291920cceb2c5f))

## [4.18.3](https://github.com/snelling-a/nvim/compare/v4.18.2...v4.18.3) (2023-07-18)


### Miscellaneous

* **docs:** update readme ([097204c](https://github.com/snelling-a/nvim/commit/097204c36adc920b6660bbc9d2227ad6469648e4))
* **plugins:** update lazy-lock.json ([9f359d5](https://github.com/snelling-a/nvim/commit/9f359d525dfdc1bb9ce56e468d16b852fb36cdc0))

## [4.18.2](https://github.com/snelling-a/nvim/compare/v4.18.1...v4.18.2) (2023-07-17)


### Bug Fixes

* **keys:** scroll_center ([cc5639b](https://github.com/snelling-a/nvim/commit/cc5639b32d79a95c045f63172e6d84630de7a031))

## [4.18.1](https://github.com/snelling-a/nvim/compare/v4.18.0...v4.18.1) (2023-07-17)


### Bug Fixes

* ts-rainbow2 -&gt; rainbow-delimeters ([d45e391](https://github.com/snelling-a/nvim/commit/d45e391ff0fe52ebc441a97f755015f91b22979e))

## [4.18.0](https://github.com/snelling-a/nvim/compare/v4.17.2...v4.18.0) (2023-07-17)


### Features

* **lsp:** efm server ([a61d8a8](https://github.com/snelling-a/nvim/commit/a61d8a888fcb65164cf687ffd572017355b50354))

## [4.17.2](https://github.com/snelling-a/nvim/compare/v4.17.1...v4.17.2) (2023-07-17)


### Miscellaneous

* **plugins:** update lazy-lock.json ([d7263e6](https://github.com/snelling-a/nvim/commit/d7263e67f62883151aaf8012e4022c944e8492c2))

## [4.17.1](https://github.com/snelling-a/nvim/compare/v4.17.0...v4.17.1) (2023-07-16)


### Miscellaneous

* **plugins:** update lazy-lock.json ([ed0f8fa](https://github.com/snelling-a/nvim/commit/ed0f8fae0a44be97e3d65f8b940c212d5104d085))

## [4.17.0](https://github.com/snelling-a/nvim/compare/v4.16.2...v4.17.0) (2023-07-15)


### Features

* typescript-tools ([14eda27](https://github.com/snelling-a/nvim/commit/14eda276edc2c39da225c2bba70e564fa6caf4a3))


### Miscellaneous

* **plugins:** update lazy-lock.json ([5fbdcd0](https://github.com/snelling-a/nvim/commit/5fbdcd06b2a5e9e51d1f70f294e2a388de7832c7))
* **spell:** update cspell.json ([16311c8](https://github.com/snelling-a/nvim/commit/16311c8028309d7d89a58e6550a947a5745f0f8c))

## [4.16.2](https://github.com/snelling-a/nvim/compare/v4.16.1...v4.16.2) (2023-07-13)


### Miscellaneous

* **plugins:** update lazy-lock.json ([d25702d](https://github.com/snelling-a/nvim/commit/d25702d6234a3d972c7deb89e03b6be669e0fa3c))

## [4.16.1](https://github.com/snelling-a/nvim/compare/v4.16.0...v4.16.1) (2023-07-12)


### Bug Fixes

* **keys:** fix center_scroll actions ([68e6997](https://github.com/snelling-a/nvim/commit/68e699722cb69874966d3cb2709ec68c35675643))


### Miscellaneous

* **lazy:** update plugins ([1b1fc86](https://github.com/snelling-a/nvim/commit/1b1fc860f8be2ce0b4eed70bd3d31aa92752c521))
* **plugins:** update lazy-lock.json ([bccdff2](https://github.com/snelling-a/nvim/commit/bccdff2f134756af53b9a28723acd081b0470bb0))
* **spell:** update cspell.json ([61e1ad6](https://github.com/snelling-a/nvim/commit/61e1ad6dd4b3e73e447b20ad5bfad86119358c8b))

## [4.16.0](https://github.com/snelling-a/nvim/compare/v4.15.1...v4.16.0) (2023-07-08)


### Features

* **keys:** center page on certain actions ([042087e](https://github.com/snelling-a/nvim/commit/042087e9db83d161408799cce7625b5debff5d7d))


### Bug Fixes

* **lsp:** inlay hint ([babc5d1](https://github.com/snelling-a/nvim/commit/babc5d126164d82696b1f6593568a0bdf5aafcf3))


### Miscellaneous

* update plugins ([5f76c92](https://github.com/snelling-a/nvim/commit/5f76c925c02a13b3ba404e78f82e4628d7ca3b9e))

## [4.15.1](https://github.com/snelling-a/nvim/compare/v4.15.0...v4.15.1) (2023-07-03)


### Bug Fixes

* **lsp:** reference highlighting ([4ef972b](https://github.com/snelling-a/nvim/commit/4ef972b6372ce73c993c68dab9b640b3a1f34dd9))

## [4.15.0](https://github.com/snelling-a/nvim/compare/v4.14.0...v4.15.0) (2023-07-03)


### Features

* **lsp:** inlay hints ([f45a3b4](https://github.com/snelling-a/nvim/commit/f45a3b489234770f352e282673c7c5e0d735192b))


### Bug Fixes

* update no_format list ([89d726c](https://github.com/snelling-a/nvim/commit/89d726c7515b9f721dd61168787dcc131720d343))

## [4.14.0](https://github.com/snelling-a/nvim/compare/v4.13.0...v4.14.0) (2023-06-14)


### Features

* update .gitignore ([10196c3](https://github.com/snelling-a/nvim/commit/10196c3821a8e6dcf6948718447055fb246c2091))
* window picker api 2.0 ([f70d362](https://github.com/snelling-a/nvim/commit/f70d3621e1e05593bf2aec441f0da4fc5508a91a))


### Miscellaneous

* **spell:** update cspell.json ([eb47234](https://github.com/snelling-a/nvim/commit/eb4723498eab260a1e1ab03fb0047334c9ad5f4e))

## [4.13.0](https://github.com/snelling-a/nvim/compare/v4.12.0...v4.13.0) (2023-06-14)


### Features

* **treesitter:** improve text objects ([81ffb5d](https://github.com/snelling-a/nvim/commit/81ffb5d02bdf725ea5cdc1faea8d3bc4b4cd9716))


### Bug Fixes

* **inlayhints:** filetypes ([6141f60](https://github.com/snelling-a/nvim/commit/6141f60eb083523f9cdaba800182392381eb3334))


### Miscellaneous

* update plugins ([c45e82c](https://github.com/snelling-a/nvim/commit/c45e82c4858b7a68b27a7f8fb5d9d22cd489278b))

## [4.12.0](https://github.com/snelling-a/nvim/compare/v4.11.0...v4.12.0) (2023-06-13)


### Features

* **lsp:** glance ([3ac0d16](https://github.com/snelling-a/nvim/commit/3ac0d160ef341f6db42ee070a5fd64ae792cc684))


### Bug Fixes

* add description to dropbar keymap ([3eb6fa5](https://github.com/snelling-a/nvim/commit/3eb6fa5b76133a4c8212368ceaabf5f6ff81a450))
* **cmp:** fix event ([8d23aea](https://github.com/snelling-a/nvim/commit/8d23aea66a7c8b192a106613d40e482d679fb9d6))


### Miscellaneous

* update plugins ([6bfefc0](https://github.com/snelling-a/nvim/commit/6bfefc0a551305c9d2becd35079c678f7d53565e))

## [4.11.0](https://github.com/snelling-a/nvim/compare/v4.10.0...v4.11.0) (2023-06-13)


### Features

* deadcolumn ([b42de65](https://github.com/snelling-a/nvim/commit/b42de65adda3d737b24390649b0b8525b67e936b))

## [4.10.0](https://github.com/snelling-a/nvim/compare/v4.9.0...v4.10.0) (2023-06-13)


### Features

* neogen ([6011aa9](https://github.com/snelling-a/nvim/commit/6011aa9b26e88e0068e1d809a4b4023ca092b18e))
* **opt:** set options ([426cfb7](https://github.com/snelling-a/nvim/commit/426cfb74ffadae40daaca9eee73dee208b035852))


### Bug Fixes

* **dropbar:** don't lazy load ([c9ef64e](https://github.com/snelling-a/nvim/commit/c9ef64e4b98b1d9f95eb720cad26ded913dfe4b9))
* firenvim ([d1bbc30](https://github.com/snelling-a/nvim/commit/d1bbc303f1f9152de85b4a151d5755e2fa33e39a))
* **lsp:** delete emmet ([28134ce](https://github.com/snelling-a/nvim/commit/28134ceed2fe30fae52b5f0aa20578f329efdb0d))
* **statusline:** update deprecated method ([330436e](https://github.com/snelling-a/nvim/commit/330436e275dfcb053450c29ec1de503bd68da110))


### Miscellaneous

* **spell:** update cspell.json ([28d5482](https://github.com/snelling-a/nvim/commit/28d5482868dd7332bfca087f3cc8b0ea868fc7a5))
* **spell:** update cspell.json ([cce5011](https://github.com/snelling-a/nvim/commit/cce5011bf64a8c802bc649ac6c3e9dffe93d8496))
* upadate plugins ([0e5fe12](https://github.com/snelling-a/nvim/commit/0e5fe1207a772fc0dfc9fda05be848c71e9680d7))
* update plugins ([af77077](https://github.com/snelling-a/nvim/commit/af7707736d35d1755c472827cad38a912895f72e))
* update plugins ([1c1d385](https://github.com/snelling-a/nvim/commit/1c1d3850d1c87fe298909d7321defd38b1007c3b))
* update plugins ([ea58839](https://github.com/snelling-a/nvim/commit/ea58839fb44612dcb6fe1edf11232dc4142962ed))

## [4.9.0](https://github.com/snelling-a/nvim/compare/v4.8.0...v4.9.0) (2023-06-06)


### Features

* add netrw to list of no_format ([2f27322](https://github.com/snelling-a/nvim/commit/2f273227b99df8d62724e7d14fabe2616ed5136f))
* add scroll_center to down movement ([5517d61](https://github.com/snelling-a/nvim/commit/5517d61228f5adb628b1394715ea2ed591fd67ef))
* **ui:** average dark color theme ([d740039](https://github.com/snelling-a/nvim/commit/d740039a7952e5160313f5ea6d87a3deb09fcfdf))


### Bug Fixes

* remove redunant comment ([4f96e90](https://github.com/snelling-a/nvim/commit/4f96e90828c622598521e08e3d1ff23513dabee8))


### Miscellaneous

* **spell:** update cspell.json ([ebcd0cd](https://github.com/snelling-a/nvim/commit/ebcd0cd60cffea9a9ff38afe5d9d886f3adfdd43))
* update plugins ([8b27a3d](https://github.com/snelling-a/nvim/commit/8b27a3ddcd8b2a9c83598252430d6ca745b1c511))

## [4.8.0](https://github.com/snelling-a/nvim/compare/v4.7.0...v4.8.0) (2023-06-02)


### Features

* **keys:** Q ([adac7f3](https://github.com/snelling-a/nvim/commit/adac7f375e4e89c4ce0d2d74bb7dbb76e38ad37b))
* **qf:** better quickfix ([e433d37](https://github.com/snelling-a/nvim/commit/e433d3770d1f94b76bacdda7d4c0effdf67539dc))


### Bug Fixes

* changelog ([e3c9ff8](https://github.com/snelling-a/nvim/commit/e3c9ff8fb0036786acd512aaf43b4c7684febb8c))


### Miscellaneous

* **spell:** update cspell.json ([e1f8a80](https://github.com/snelling-a/nvim/commit/e1f8a809c817f9f8da886d2483e7c33a27e08322))
* update plugins ([113c3b1](https://github.com/snelling-a/nvim/commit/113c3b156e0a5c99afa77fcb92b8853263bf25f2))

## [4.7.0](https://github.com/snelling-a/nvim/compare/v4.6.0...v4.7.0) (2023-06-02)


### Features

* make StripWhitespace a user command ([9facb16](https://github.com/snelling-a/nvim/commit/9facb16421cff1b7d3d1b74011e3af868ffbdcf8))
* **ui:** dropbar ([eaceb8f](https://github.com/snelling-a/nvim/commit/eaceb8fff0a90295e85498528f8db34e073c8510))


### Bug Fixes

* don't lazy load firenvim ([c9894fe](https://github.com/snelling-a/nvim/commit/c9894fe9d146ae7d9913fc9fa179ebbfa62a2844))
* **lsp:** use eslint to format ([b886b61](https://github.com/snelling-a/nvim/commit/b886b611554bb39a71d638b5afa50a64b13c44c9))
* pin window-picker to v1.5 ([2981e41](https://github.com/snelling-a/nvim/commit/2981e4192535aececa4977f56dc0d7032aba22b5))
* **ui:** don't show winsep on non-files ([78dc54e](https://github.com/snelling-a/nvim/commit/78dc54eba22976474c91f8fb1e5fe8d345ba0469))
* **ui:** DRY icons ([0908ec4](https://github.com/snelling-a/nvim/commit/0908ec4338276030b268f04bbff3a0d3d4248e77))
* **ui:** increase size of left pannel in gh ui ([94cf25c](https://github.com/snelling-a/nvim/commit/94cf25ccfca8ea13a8c92185805b82ab731a86e4))


### Miscellaneous

* **plugin:** update ([e8f7e33](https://github.com/snelling-a/nvim/commit/e8f7e33fb2a4e318ecb79bd97adab8ec907ee35b))

## [4.6.0](https://github.com/snelling-a/nvim/compare/v4.5.0...v4.6.0) (2023-05-30)


### Features

* expand neo-tree nesting_rules ([a987623](https://github.com/snelling-a/nvim/commit/a98762308910a85269c446a621865c6565f3d0ef))
* lf ([d5c5fbb](https://github.com/snelling-a/nvim/commit/d5c5fbbfeb62b1c93428839dafbbac91fd8dd9a9))
* **lsp:** marksman ([3b105ad](https://github.com/snelling-a/nvim/commit/3b105ad70aab6cdf298a765007340e96ef30abbf))
* **ui:** github theme ([9423ad4](https://github.com/snelling-a/nvim/commit/9423ad4436eb2c2e2e917ca47917c5f47299516f))


### Bug Fixes

* **fzf:** mapping for lsp_finder ([8ef53a5](https://github.com/snelling-a/nvim/commit/8ef53a524e0b73c18a608e53dd1f1bbaf6a00272))


### Miscellaneous

* update plugins ([82de79d](https://github.com/snelling-a/nvim/commit/82de79d3261b736ee4fcbfb85e039ebf00459384))

## [4.5.0](https://github.com/snelling-a/nvim/compare/v4.4.0...v4.5.0) (2023-05-30)



### Features

## [4.4.0](https://github.com/snelling-a/nvim/compare/v4.3.0...v4.4.0) (2023-05-29)


### Features

* image_previewer ([beb97fc](https://github.com/snelling-a/nvim/commit/beb97fcf2b31bdeb4e424171aa49b0d702ffaec4))
* **ui:** colorschemes/transparency ([21d5046](https://github.com/snelling-a/nvim/commit/21d504603a8b69f7e7480eb6a44dd75d41e0cfc1))
* **ui:** use devicons source ([e0a8c1e](https://github.com/snelling-a/nvim/commit/e0a8c1e2cbb933e870f31eee69b69a6459f29628))


### Bug Fixes

* typo in filename ([53fdea3](https://github.com/snelling-a/nvim/commit/53fdea3636e40e41ca4c1d12710de69f3e6b3d48))
* **ui:** breaking change in gitsigns internal api ([250c25b](https://github.com/snelling-a/nvim/commit/250c25b26fe0869b65714f1a8787f737a8c861f8))


### Miscellaneous

* update colorscheme repo name ([3f29f87](https://github.com/snelling-a/nvim/commit/3f29f87631fa3263354663e63ce5a57107df538f))
* update packages ([33de445](https://github.com/snelling-a/nvim/commit/33de44532499a3025d0aad27fdef6210d465d08c))
* update packages ([45abdbb](https://github.com/snelling-a/nvim/commit/45abdbb335d85650a4a64dc5c9f2f13d8f07099e))

## [4.3.0](https://github.com/snelling-a/nvim/compare/v4.2.0...v4.3.0) (2023-05-25)


### Features

* **spell:** SpellCheck command ([68adb03](https://github.com/snelling-a/nvim/commit/68adb03abe7ce701c3dc220dbd6585851c9fcc12))

## [4.2.0](https://github.com/snelling-a/nvim/compare/v4.1.0...v4.2.0) (2023-05-24)


### Features

* **keys:** make hard mode conditional ([e73f6fb](https://github.com/snelling-a/nvim/commit/e73f6fbe193b6b3bd66d8760ebfa226f799c36d2))
* **ui:** guicursor ([a9fb4c8](https://github.com/snelling-a/nvim/commit/a9fb4c83b9c6a60306b401aa491525609b321770))


### Miscellaneous

* update plugins ([ba7486a](https://github.com/snelling-a/nvim/commit/ba7486a2b1e8aa3c021fcbd77ed7cf9a525bdbcc))

## [4.1.0](https://github.com/snelling-a/nvim/compare/v4.0.0...v4.1.0) (2023-05-24)


### Features

* **lsp:** use TSComment highlight for signature hint ([d82fb0b](https://github.com/snelling-a/nvim/commit/d82fb0be1e2b226c05370ca784cab7cf110f4590))
* **session:** add user command to load session ([45a1855](https://github.com/snelling-a/nvim/commit/45a1855f4f11cf5481c8f5945003d71b329bb654))
* **ui:** override nvim-web-devicons for UNLICENSE ([5e52f92](https://github.com/snelling-a/nvim/commit/5e52f921a0214eca57eeed9102ec0e23e7108e86))


### Bug Fixes

* filetype property should be ft ([89b4247](https://github.com/snelling-a/nvim/commit/89b42473554a12c466c24a44c592bf589a18e5b4))
* **ui:** adjust dressing/nui settings ([b88460f](https://github.com/snelling-a/nvim/commit/b88460fdb5996d044a094e5d285ce1addca6ac3b))
* **ui:** fix toggle ui opts ([39ff537](https://github.com/snelling-a/nvim/commit/39ff537d62f52efc1069d07299da53d8018e38a5))


### Miscellaneous

* license ([0cd6312](https://github.com/snelling-a/nvim/commit/0cd6312a2aaeae9493124e953b9bd4b35ea20872))
* **spell:** update cspell.json ([2044aeb](https://github.com/snelling-a/nvim/commit/2044aeb61dc34cca23bef9083cff200bf73b14b5))

## [4.0.0](https://github.com/snelling-a/nvim/compare/v3.11.0...v4.0.0) (2023-05-24)


### ⚠ BREAKING CHANGES

* **ui:** ui options are off by default

### Features

* **ui:** statusbar ([d60e321](https://github.com/snelling-a/nvim/commit/d60e321eae3ed5dbe6c72c95a084dbeb4fa8990f))


### Bug Fixes

* **fzf:** fix typo ([9b97b95](https://github.com/snelling-a/nvim/commit/9b97b950b0cdcf6a4a1995a74e915b1545dfbd96))

## [3.11.0](https://github.com/snelling-a/nvim/compare/v3.10.0...v3.11.0) (2023-05-23)


### Features

* import cost ([0fa7ce9](https://github.com/snelling-a/nvim/commit/0fa7ce9b75334ca334c5b1e7ba5e1950d6a77846))


### Miscellaneous

* **spell:** update cspell.json ([dc2bb3d](https://github.com/snelling-a/nvim/commit/dc2bb3d777fcb7a6fd911ca9581ab8d5bc5d375b))

## [3.10.0](https://github.com/snelling-a/nvim/compare/v3.9.0...v3.10.0) (2023-05-22)


### Features

* **keys:** add missing descriptions ([580bfb7](https://github.com/snelling-a/nvim/commit/580bfb78586668592a625cae81731f7e7c156c83))
* **ui:** inline inlay hints ([76bec3b](https://github.com/snelling-a/nvim/commit/76bec3bb9159ef79ea733bec0a472bc3e162c864))


### Bug Fixes

* **flit:** unmap commonly used keymaps ([08390c9](https://github.com/snelling-a/nvim/commit/08390c94a4ca39d325b98a02007af67209b8eaf8))
* **indentscope:** consistency ([3b3bda7](https://github.com/snelling-a/nvim/commit/3b3bda7e7e6e0388ef4fddc599d0b4c5eee554fd))
* **ui:** indent blankline ([215e842](https://github.com/snelling-a/nvim/commit/215e8426e5851f712eb8db8a45f76cc2006520d9))


### Miscellaneous

* **plugin:** update plugins ([d8e57b6](https://github.com/snelling-a/nvim/commit/d8e57b6ec4610dbd2bb9053814366b0f518f0ca3))

## [3.9.0](https://github.com/snelling-a/nvim/compare/v3.8.0...v3.9.0) (2023-05-21)


### Features

* copy path options from neo-tree ([d6147dc](https://github.com/snelling-a/nvim/commit/d6147dc2a207e6fca817bee9b7ab0f043740df44))
* has ([49eb628](https://github.com/snelling-a/nvim/commit/49eb6283a07091a396801cfee9feef722db4f3ac))
* **keys:** easy indent ([6b077a2](https://github.com/snelling-a/nvim/commit/6b077a27e8bdf388cc368973be296ec9a9ac5b0f))
* **lsp:** codeLens ([690652c](https://github.com/snelling-a/nvim/commit/690652c917d53f642f50ed5379989c4bdabe9ab9))
* **lsp:** inlay hints ([8025026](https://github.com/snelling-a/nvim/commit/8025026fbb8d806102d2dca5d0178fadb47042a6))
* neo-tree nesting rules ([a4cd2c9](https://github.com/snelling-a/nvim/commit/a4cd2c99111b2affbebd2d58ff461a708a173ba6))
* **ui:** icons ([7c37f3a](https://github.com/snelling-a/nvim/commit/7c37f3acd0447c1f68c569139064dbafbd01abbd))


### Bug Fixes

* add pr to list of no_format filetypes ([7a012cc](https://github.com/snelling-a/nvim/commit/7a012cc9095832b6657869fdcddf2ae403b8f3ec))
* delete repeated keybinding ([c26aca5](https://github.com/snelling-a/nvim/commit/c26aca597adefbc96abea802187636ca2f592aae))
* don't use treesitter for indent-blankline ([2881f5d](https://github.com/snelling-a/nvim/commit/2881f5d447a0da2ba769621a298f6044e7c8c6e6))
* **fzf:** delete use of custom git log ([d7a09c9](https://github.com/snelling-a/nvim/commit/d7a09c94c927babc04e94013a90baf1d40b17673))
* **lsp:** remove runtime from lua_ls ([43be29c](https://github.com/snelling-a/nvim/commit/43be29c8daad33059a41ceffdfd06da790857d37))
* remove executable mode ([fb55d5f](https://github.com/snelling-a/nvim/commit/fb55d5f0ac58a611f9527ebebf11ead6b54f35bc))
* remove no filetype from no_format ([47a61c1](https://github.com/snelling-a/nvim/commit/47a61c1a4d7ff33b16dc906f614c47e84795373e))


### Miscellaneous

* **plugin:** update packages ([e72225a](https://github.com/snelling-a/nvim/commit/e72225ab01de1f2ecb9f3cf56c6e98befdb901a2))
* **spell:** update cspell.json ([840b46f](https://github.com/snelling-a/nvim/commit/840b46f1f01421e6acafc6fb4f15a5d44a8742bc))

## [3.8.0](https://github.com/snelling-a/nvim/compare/v3.7.0...v3.8.0) (2023-05-18)


### Features

* **alpha:** add help option ([75c52fc](https://github.com/snelling-a/nvim/commit/75c52fca3767f497d78538787bd6d2085c917bdf))
* **fzf:** use last used commands ([4ec709a](https://github.com/snelling-a/nvim/commit/4ec709a305b9b9c5f9bcc13cc43d6d09da4745f0))
* **git:** gh.nvim ([029b15e](https://github.com/snelling-a/nvim/commit/029b15e7533a166c28120ce4d5265df80b288bea))
* **git:** gh.nvim ([2839640](https://github.com/snelling-a/nvim/commit/283964029196ec4caaa5127e06dbf5d962ce31f8))
* **plugin:** vim-unimpaired ([a4d13ae](https://github.com/snelling-a/nvim/commit/a4d13aee6e7d7558662d76b305f940645ae51ea6))
* **plugin:** vim-unimpaired ([2f118aa](https://github.com/snelling-a/nvim/commit/2f118aac00b6c7854fccabae7f508ec92d62c8c5))
* **ui:** indentscope ([b52c868](https://github.com/snelling-a/nvim/commit/b52c86841a44e4164432462e07ce5d2eea6427b7))
* use notify as backup if noice doesn't load ([5fdb5cd](https://github.com/snelling-a/nvim/commit/5fdb5cde91432caeb8f2aa60891c1246ee22312a))
* vale diagnostics ([bc3cde3](https://github.com/snelling-a/nvim/commit/bc3cde38bac6ed3b9b5510b3d1ec6c087d247675))


### Bug Fixes

* **alpha:** don't show dashboard in browser ([d9c96d7](https://github.com/snelling-a/nvim/commit/d9c96d76e053a6a8f2477304a0963bb1484a4476))
* **fzf:** move diagnostics to root of opts ([757a456](https://github.com/snelling-a/nvim/commit/757a456ff13645176b1dcd38f558c4ae9073ccf8))
* **keymap:** delete unnecessary keymaps ([42de4b8](https://github.com/snelling-a/nvim/commit/42de4b816245960776852c33ffb08d80a3748ac2))
* **lsp:** disable noice hadling lsp signature ([9f4cf5b](https://github.com/snelling-a/nvim/commit/9f4cf5b02bf00139f7ad2db251f7af68723f8a53))
* **lsp:** use fzf-lua code_action ([1bab365](https://github.com/snelling-a/nvim/commit/1bab3655ca32538662d2154c0157e7a64cc5ef04))


### Miscellaneous

* **docs:** update README.md ([e52bcdf](https://github.com/snelling-a/nvim/commit/e52bcdf51243238de5f084f9c79b57550cb5aef2))
* **plugins:** update packages ([815df14](https://github.com/snelling-a/nvim/commit/815df145c1e6e8f53bf46fb37a6a57b5cd2ccd20))
* **spell:** update cspell.json ([116a7b8](https://github.com/snelling-a/nvim/commit/116a7b88c2f4d32ee60f4a985d0f3d1dc34bdfa4))

## [3.7.0](https://github.com/snelling-a/nvim/compare/v3.6.0...v3.7.0) (2023-05-17)


### Features

* improve autocmds ([3413151](https://github.com/snelling-a/nvim/commit/34131519d1f8644c0e9fc5f911bdab4fe3001452))
* **lsp:** improved capabilities ([de86b41](https://github.com/snelling-a/nvim/commit/de86b41f418970d0ed909346aae921666ccc7d08))
* **plugin:** spectre ([3ba3ee9](https://github.com/snelling-a/nvim/commit/3ba3ee930c3a9b818be57a2aae68025cdc7d97a2))
* use dressing for imput/ui select ([3adbd43](https://github.com/snelling-a/nvim/commit/3adbd4302d8f20fcf54771dac65e3ff4f5397268))


### Bug Fixes

* **cmp:** git completions ([8238fb9](https://github.com/snelling-a/nvim/commit/8238fb9f48251b1e47e65d3f5f7e6cc895e6a65c))
* turn off indent-blankline in browser ([3416b0b](https://github.com/snelling-a/nvim/commit/3416b0bf4419f65445d4a6a296babcf164c5bfa3))


### Miscellaneous

* **plugins:** update plugins ([79309a1](https://github.com/snelling-a/nvim/commit/79309a1f26e9876d384c06e76e16f77847222170))
* **spell:** update cspell.json ([afa5a2e](https://github.com/snelling-a/nvim/commit/afa5a2e9d88c612691ca7a78d1ff288a6ffe170a))

## [3.6.0](https://github.com/snelling-a/nvim/compare/v3.5.2...v3.6.0) (2023-05-17)


### Features

* **lsp:** add yaml features ([02487ad](https://github.com/snelling-a/nvim/commit/02487ada9e41c849bbc05d459a4c84f9c2b0631c))
* **lsp:** improve handlers ([eea1d3e](https://github.com/snelling-a/nvim/commit/eea1d3ee16c9d41d4febc9ffa2756630d7b2de9b))
* **lsp:** improve server capabilities ([fb86306](https://github.com/snelling-a/nvim/commit/fb86306f1ae79929105f8d39ac78712ddb5a1d4b))
* **ui:** fix copilot icon on stausline ([cbce1b2](https://github.com/snelling-a/nvim/commit/cbce1b285f6ad76a9af45f9ab08c9e9c1b57f2e8))


### Bug Fixes

* remove commented code ([f4184ef](https://github.com/snelling-a/nvim/commit/f4184ef889f1ce08fded5ce6ace22be593e297b4))


### Miscellaneous

* **spell:** update cspell.json ([8d48863](https://github.com/snelling-a/nvim/commit/8d48863ba4b10cf6abe219a350a21380051535e1))

## [3.5.2](https://github.com/snelling-a/nvim/compare/v3.5.1...v3.5.2) (2023-05-15)


### Bug Fixes

* **ci:** bot user email ([5527365](https://github.com/snelling-a/nvim/commit/5527365d8f256c7a5567a5a98619e456ec3dca28))

## [3.5.1](https://github.com/snelling-a/nvim/compare/v3.5.0...v3.5.1) (2023-05-15)


### Miscellaneous

* **spell:** update cspell.json ([518e28a](https://github.com/snelling-a/nvim/commit/518e28ad05fc3a7df18d1bde4e2fe2b7aeffc321))

## [3.5.0](https://github.com/snelling-a/nvim/compare/v3.4.0...v3.5.0) (2023-05-15)


### Features

* **plugin:** lightbulb ([5e610bd](https://github.com/snelling-a/nvim/commit/5e610bd09e081a692e5538c54b9402bf3f92428f))

## [3.4.0](https://github.com/snelling-a/nvim/compare/v3.3.0...v3.4.0) (2023-05-15)


### Features

* **docs:** star plugins used when updating readme ([a6702e9](https://github.com/snelling-a/nvim/commit/a6702e98c7010d34eafc6f0c32b70404c6aabfff))
* **plugin:** smart-splits ([915ea27](https://github.com/snelling-a/nvim/commit/915ea27fef5890c127e53903d1d1489daf1c4685))


### Miscellaneous

* **spell:** update cspell.json ([1aaa3da](https://github.com/snelling-a/nvim/commit/1aaa3da07270a7d2e1630d801a6b929baf89b7e1))

## [3.3.0](https://github.com/snelling-a/nvim/compare/v3.2.0...v3.3.0) (2023-05-15)


### Features

* **ci:** tag major/minor releases ([3b3164c](https://github.com/snelling-a/nvim/commit/3b3164cfcb3fde3a38f9bd787f8d1b6ab4bb7ba9))


### Bug Fixes

* **ci:** token ([7e797ea](https://github.com/snelling-a/nvim/commit/7e797ea786351770cfcf71cb3e9dd192960d898c))

## [3.2.0](https://github.com/snelling-a/nvim/compare/v3.1.2...v3.2.0) (2023-05-15)


### Features

* **plugin:** lsp_signature ([ca11c59](https://github.com/snelling-a/nvim/commit/ca11c59bdbc3a24260d1ecd45485f9af0fae3941))

## [3.1.2](https://github.com/snelling-a/nvim/compare/v3.1.1...v3.1.2) (2023-05-15)


### Bug Fixes

* **ci:** secrets ([3f87a59](https://github.com/snelling-a/nvim/commit/3f87a594b0b2c521dbc433cc48e29b0584c9f6fe))

## [3.1.1](https://github.com/snelling-a/nvim/compare/v3.1.0...v3.1.1) (2023-05-15)


### Bug Fixes

* **ci:** project name ([0678974](https://github.com/snelling-a/nvim/commit/0678974f41d05dde342292fe258bbf139c0c0b78))

## [3.1.0](https://github.com/snelling-a/nvim/compare/v3.0.0...v3.1.0) (2023-05-14)


### Features

* cellular-automation ([#51](https://github.com/snelling-a/nvim/issues/51)) ([d1e6b3b](https://github.com/snelling-a/nvim/commit/d1e6b3bb3fb97ce0cf367abec306975bb263b093))


### Bug Fixes

* **ci:** add permissions to workflow ([51016fe](https://github.com/snelling-a/nvim/commit/51016fe626c862140b2d52e911f7555be44715ea))

## [3.0.0](https://github.com/snelling-a/nvim/compare/v2.13.0...v3.0.0) (2023-05-14)


### ⚠ BREAKING CHANGES

* use release-please-action workflow ([#53](https://github.com/snelling-a/nvim/issues/53))
* use release-please-action workflow

### ci

* use release-please-action workflow ([b69d78a](https://github.com/snelling-a/nvim/commit/b69d78a043fcaa5d9a0af967844a298d144a3b5b))
* use release-please-action workflow ([#53](https://github.com/snelling-a/nvim/issues/53)) ([399dbf3](https://github.com/snelling-a/nvim/commit/399dbf3069a775cd21673a076d992521336ee92e))
