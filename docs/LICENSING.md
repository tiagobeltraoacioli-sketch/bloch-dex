# Licensing of this repository

Status: established on 2026-11-17 from the source headers, the repository's history and the publishers' own
files, fetched read-only that day; revised on 2026-12-11 for the owner's decision of that day (section 7): what
was written for this project is under **AGPL-3.0-or-later**, and the copyright holder is Bloch Inc. This is an
engineering record, not legal advice; section 6 says what a lawyer should still confirm.

## 1. What was found (2026-11-17)

- The top-level `LICENSE` was an MIT template that had never been filled: `Copyright (c) <year> <copyright holders>`.
- Every Solidity file (18 under `contracts/`, 38 under `script/` and `test/`) begins with
  `SPDX-License-Identifier: MIT`.
- `frontend/package.json` had no `license` field. There was no `NOTICE` and no list of third-party licences.
- History: 399 commits since 2026-09-08 by three author names of the same owner; no commit imports a third
  party's files as such. The origin of the contracts is stated in the files themselves and in
  `docs/AUDIT-SCOPE-DEX.md` section 3: "Upstream reference: Uniswap `v2-core` (0.5.16) and `v2-periphery`
  Router02"; `Math.sol` and `UQ112x112.sol` say "ported verbatim from the canonical Uniswap V2 core".

## 2. What the contracts derive from, and under which licence

| Upstream | Its licence, from the publisher | Fetched 2026-11-17 |
|---|---|---|
| Uniswap V2 Core, package `@uniswap/v2-core` 1.0.1 | `"license": "GPL-3.0-or-later"` in its `package.json`; its `LICENSE` file is the GNU General Public License, version 3, word for word (compared with `https://www.gnu.org/licenses/gpl-3.0.txt`: no difference) | `https://raw.githubusercontent.com/Uniswap/v2-core/master/package.json`, `…/LICENSE` |
| Uniswap V2 Periphery, package `@uniswap/v2-periphery` 1.1.0-beta.0 | the same two facts | `https://raw.githubusercontent.com/Uniswap/v2-periphery/master/package.json`, `…/LICENSE` |

The upstream Solidity files of 2020 carry no licence line of their own (`pragma solidity =0.5.16;` is their first
line); the package declaration and the `LICENSE` file are what license them.

| Files here | Derived from |
|---|---|
| `contracts/UniswapV2Pair.sol`, `UniswapV2ERC20.sol`, `UniswapV2Factory.sol`, `libraries/Math.sol`, `libraries/UQ112x112.sol`, `interfaces/IUniswapV2*.sol`, `interfaces/IERC20.sol` | v2-core (ports to Solidity 0.8.24 with the changes of `docs/AUDIT-SCOPE-DEX.md` 3.1 to 3.3; the two libraries verbatim) |
| `contracts/periphery/BDexRouter.sol`, `BDexLibrary.sol`, `periphery/interfaces/IBDexRouter.sol`, `IWBLCH.sol` | v2-periphery (`UniswapV2Router02`, `UniswapV2Library`, `IUniswapV2Router02`, `IWETH`) |
| `contracts/periphery/BDexLens.sol`, `TreasuryFeeCollector.sol`, `assets/BlochAsset.sol`, `assets/WBLCH.sol` | written for this project; no upstream is named in the files or the history. (`WBLCH` is a wrapped-native token of the usual shape; whether it was written with WETH9 open, itself GPL-3.0-or-later, could not be established from the repository. Under the conclusion below it makes no difference.) |

**Conclusion.** A work derived from GPL code may be distributed only under the GPL. The derived files are
therefore under **GPL-3.0-or-later**, whatever their header says. Another licence is not available for these
files: not MIT, and not the AGPL either; nobody but Uniswap's copyright holders can grant that. On 2026-11-17 the
same licence was stated for everything distributed as one work with them: the other contracts, which are compiled
and deployed together with them, and the forge scripts and tests, which import them.

Since 2026-12-11 (section 7) that last part is narrower. What is not derived from Uniswap's code does not have to
be under the GPL to be combined with it: section 13 of the GPL, version 3, and section 13 of the AGPL, version 3,
each permit combining a work under the one with a work under the other, every part remaining under its own
licence. The forge scripts and the tests are therefore under AGPL-3.0-or-later now. The four contracts written for
this project stay under GPL-3.0-or-later for the time being, for another reason: their sources are frozen (the
header lines, below, and section 7).

On the six public chains (and on the Bloch L2) the conclusion has two practical consequences:

1. The source of the deployed contracts must be offered under the GPL to whoever receives the work. Publishing
   this repository, and verifying the contracts on each chain's explorer with licence "GNU GPLv3", does that.
2. The notices must be kept: `LICENSE`, `NOTICE`, `LICENSES/GPL-3.0-or-later.txt`, and since 2026-12-11
   `LICENSES/AGPL-3.0-or-later.txt`.

**The header lines.** `SPDX-License-Identifier: MIT` in the files under `contracts/` is wrong for the derived
files. It was not corrected on 2026-11-17, and it is not corrected by the change of 2026-12-11: the contract
sources are frozen byte for byte (pair init code hash `0x16bd5cad…6683`), and neither change touches a byte of
them. `LICENSE` states that it governs where a header differs. The headers are corrected at the next revision of
the contracts: to `GPL-3.0-or-later` on the derived files, to `AGPL-3.0-or-later` on the four files written for
this project. (With `bytecode_hash = "none"` the compiler appends no metadata hash to the code, so that
correction is expected to leave every code hash unchanged; this was not compiled and compared here. The
compiler's metadata still records a hash of every source file, comments included, and the text given to an
explorer for verification is this text: a file with an edited header is no longer the source that was compiled.
Hence the rule of 2026-12-11 for a deployed contract: not one byte.)

## 3. What the rest is under

| Path | Licence since 2026-12-11 | Before | Why |
|---|---|---|---|
| `frontend/` | AGPL-3.0-or-later | MIT | The owner's own code; nothing in its files or history names an upstream it was copied from (it shares no file with Uniswap's interface, which is GPL). It uses contract ABIs, which are interfaces, not the contracts' code |
| `scripts/` | AGPL-3.0-or-later | MIT | The owner's own tools. They read compiled artifacts (bytecode produced by the build) and embed no contract source |
| `deployments/`, `docs/`, top-level files | AGPL-3.0-or-later | MIT | Configuration and documents of the owner |
| `script/`, `test/` (except the two rows below) | AGPL-3.0-or-later | GPL-3.0-or-later | The owner's own code: no upstream is named in the files or the history, and no library is vendored into them. They import the contracts and are compiled with them, which section 13 of both licences allows (section 2). Their identifier lines say so |
| `contracts/periphery/BDexLens.sol`, `contracts/TreasuryFeeCollector.sol`, `contracts/assets/BlochAsset.sol`, `contracts/assets/WBLCH.sol` | GPL-3.0-or-later, as deployed; the next version of each: AGPL-3.0-or-later | GPL-3.0-or-later | Written for this project, but frozen byte for byte (section 7). For `WBLCH.sol` see section 6 |
| `test/mocks/RehearsalMultisig.sol` | GPL-3.0-or-later, as deployed; its next version: AGPL-3.0-or-later | GPL-3.0-or-later | A test-only stand-in of the owner's, deployed in the devnet4 rehearsals of 2026-10-16 (`docs/DEVNET4-MAINNET-PROCEDURE.md` records its addresses and runtime code hash), so frozen like a contract |
| `test/vendor/bridge-v3/` | GPL-3.0-or-later here, unchanged | GPL-3.0-or-later here, as part of `test/` | Verbatim copies from the project's own bridge repository, for tests only, pinned by commit and SHA-256 (`SOURCE.txt`) and not edited here; the owner holds the copyright and may license them elsewhere as the owner wishes. A later copy follows the bridge repository's licence at the commit it is taken from |

Until 2026-12-11 everything the owner was free to license was under MIT, the owner's evident first choice (the
template). The owner's decision of that day replaces it with AGPL-3.0-or-later for this version and later ones.
`LICENSES/MIT.txt` stays in the repository: it is the text under which the earlier versions were published, and
they remain available under it.

## 4. Third-party software in the page's bundle

`frontend/public/THIRD-PARTY-NOTICES.txt` lists every non-development package of `frontend/package-lock.json`
(254 packages: a superset of what a build contains) with its version and declared licence, and reproduces each
distinct licence text once (130 texts). It is written by `node frontend/scripts/third-party-notices.mjs`
(`--check` fails when it is out of date) and lies in `public/`, so both builds copy it into their output, where
it is served as `/THIRD-PARTY-NOTICES.txt`.

| Declared licence | Packages | Note |
|---|---|---|
| MIT, ISC, BSD-2-Clause, BSD-3-Clause, 0BSD, BlueOak-1.0.0, Apache-2.0, "(Apache-2.0 AND MIT)", "(MIT OR Apache-2.0)" | 235 | permissive: keep the notices, which the file does |
| OFL-1.1 | 1 | the **Inter** typeface (`@fontsource-variable/inter` 5.3.0, Copyright (c) The Inter Project Authors). Bundling and serving the font files is allowed; the licence text must travel with them, which the file does; the font may not be sold by itself |
| "SEE LICENSE IN LICENSE.md" | 18 | **Reown AppKit** (9 packages, 1.8.23) and **WalletConnect** (5 packages, 4 of them in two versions: 9 entries): see below |

**Reown AppKit and WalletConnect are not open-source software.** Their licence files are the "Reown Community
License Agreement" (release date 25 August 2025) and the "WalletConnect Community License Agreement" (20 August
2025). The page uses them for the QR wallet connection (`frontend/src/qr-wallet.ts`). Read from the licence
text shipped in the packages:

- Distribution (section 2a): a product that uses them must show the notice "Portions © 2025 Reown, Inc. All
  Rights Reserved" in its notices or readme or the about section of the website, and provide a copy of the
  agreement. `THIRD-PARTY-NOTICES.txt` and `NOTICE` carry both. A visible mention on the page itself ("about")
  is the frontend line's to add.
- Network (section 2b): use must connect to Reown's own gateway unless Reown approves otherwise.
- **Limited commercial use (section 3): above 500 monthly active users or 2,500,000 RPC calls a month, "You must
  enter into and pay applicable fees and charges for a commercial license"; Reown may change the thresholds.**
- The grant is non-transferable and non-sublicensable: the repository's own licence (MIT then,
  AGPL-3.0-or-later since 2026-12-11) does not, and cannot, extend to these packages. They are not copied into
  the repository; a build downloads them from npm.

Which build contains them, measured on this line's builds of 2026-11-17: the Bloch L2 site does (8 files of
`dist/assets` name Reown, 14 WalletConnect); **the multichain site does not** (no file of `dist-multichain/assets`
names Reown; it has no QR wallet connection). The redesigned frontend line must be measured again when it is
integrated.

Measured again on 2026-11-18 (agent 410, branch `codex/dex-reown-wallet-r20-20261118`): **the multichain site now
contains WalletConnect code.** Its mobile-wallet connection (`frontend/src/multichain/walletconnect.ts`) loads
`@walletconnect/sign-client` 2.25.0 and what that package depends on, in one lazily loaded file of
`dist-multichain/assets` (about 409 kB, 122 kB compressed; fetched only when a user presses "Connect a mobile
wallet"). It contains no Reown AppKit: no file of the multichain build names Reown or AppKit, and the site draws
its own QR code. So the WalletConnect Community License Agreement applies to the multichain site as well (the
notice, the gateway condition and the commercial threshold above); the Reown AppKit agreement still applies to the
Bloch L2 site only. The notice travels as before (`THIRD-PARTY-NOTICES.txt`, linked from the footer as
"Licences", and `NOTICE`). No dependency was added or upgraded: both packages were already in
`frontend/package.json` and `package-lock.json` is unchanged.

This is an owner matter (cost and terms), listed in the round's report.

**With the AGPL (2026-12-11).** The page's own code is now under AGPL-3.0-or-later, and a build still contains
these two packages. For Bloch Inc. nothing changes: the holder of the copyright in the page's own code is not
bound by the conditions it sets for others, and its own use of the packages is governed by the two agreements
above. For anyone else it does: the AGPL lets a recipient use, change and convey the page's code, but a build may
be conveyed only if the whole of it can be passed on under the AGPL's terms, and these two agreements do not allow
that (no sublicensing, the gateway condition, the commercial threshold). The usual remedy is an additional
permission under section 7 of the AGPL, given by the copyright holder, that allows combining the page with the
named packages. None is given here: it would be a grant, and it is the owner's to make (section 6).

## 5. The copyright holder (filled)

Owner decision of 2026-11-17, repeated in the decision of 2026-12-11: the copyright holder is **Bloch Inc.** Every
file that names the holder carries the exact line `Copyright (c) 2026 Bloch Inc.`: `LICENSE` (the GPL notice of the
changes and, since 2026-12-11, the AGPL notice), `NOTICE`, `LICENSES/MIT.txt`, `frontend/LICENSE`, `scripts/LICENSE`,
`script/LICENSE`, `test/LICENSE` (the placeholder `TBD-owner` is gone from all seven; the kit test "licensing: ..." in
`scripts/multichain/multichain.test.mjs` checks both). The decision of 2026-11-17 filled the name and changed no
licence; the licences changed on 2026-12-11 (section 7). The year 2026 is the year of the first commit (2026-09-08)
and of every later one.

## 6. For a lawyer to confirm

- That GPL-3.0-or-later is acceptable to the owner for the derived contracts (it is not a choice: section 2).
  For the owner's own code the owner chose "version 3 or later" of the AGPL on 2026-12-11.
- The Reown and WalletConnect agreements: the commercial thresholds, the gateway condition and the notice; and,
  since the page's own code is under the AGPL, whether the owner gives an additional permission under section 7
  of the AGPL for combining the page with those packages (section 4, last paragraph). None is given.
- `contracts/assets/WBLCH.sol`: whether it was written with WETH9 open could not be established from the
  repository (section 2), and WETH9 is GPL-3.0-or-later. If it was, the file is a derived work like the files of
  section 2: its next version then stays under GPL-3.0-or-later and cannot move to the AGPL. The owner or the
  author should say which before that version is cut.
- The earlier terms. Versions of `frontend/`, `scripts/`, `deployments/`, `docs/` and the top-level files
  published before 2026-12-11 were offered under MIT, and whoever has them may keep using them under MIT; the
  AGPL governs this version and later ones. What that means for a copy made from an earlier version.
- The network clause. Section 13 of the AGPL obliges whoever runs a modified version of the page or of a tool as
  a service to offer its source to the users of that service. Whether the page should carry a visible link to
  its source (today the footer links the third-party notices) is the frontend line's to decide.
- The product's names and logos. `NOTICE` now says that no right to use them is granted (the AGPL allows that
  term: section 7(e)); whether more is needed (a registration, a fuller statement) is not settled here.

## 7. The change of 2026-12-11

**The decision.** The owner, on 2026-12-11 (translated): "you may put all of them as Bloch Inc and AGPL 3.0 or
later". The reason given: it is the licence that best preserves the rights of Bloch Inc. It applies to what was
written for this project; it does not, and cannot, apply to code derived from someone else's work.

**What changed.**

- `LICENSE`: the default for the repository is AGPL-3.0-or-later; the table keeps the excepted paths. The MIT
  text is no longer part of it (it stays in `LICENSES/MIT.txt` for the earlier versions).
- `LICENSES/AGPL-3.0-or-later.txt`: the licence text, added (661 lines, SHA-256 `0d96a4ff…bcb0`).
- `NOTICE`: the licence, the rule for identifier lines, every excepted path with its licence and reason, the
  earlier terms, other terms only from Bloch Inc. in writing, no right to the project's names and marks.
- `frontend/LICENSE`, `scripts/LICENSE`, `script/LICENSE`, `test/LICENSE`, the `README.md` section "Licence".
- `frontend/package.json` (and the root entry of `frontend/package-lock.json`): `"license": "AGPL-3.0-or-later"`.
- The first sentence of the page's third-party notices names the new licence: one line in
  `frontend/scripts/third-party-notices.mjs`, the same line in the generated
  `frontend/public/THIRD-PARTY-NOTICES.txt`, and the line the test `multichain-finish.test.ts` expects.
- Identifier lines, each replaced on its own line (no line added or removed anywhere): the 5 forge scripts under
  `script/`, 32 files under `test/` and 3 under `test/mocks/` now read
  `SPDX-License-Identifier: AGPL-3.0-or-later`, and so does the line of the scratch mock that
  `scripts/staging/render/hold-token.sh` writes for a loopback rehearsal.
- The kit test "licensing: ..." follows the new state and checks one thing more: the identifier line of every
  Solidity file under `contracts/`, `script/` and `test/` (the frozen ones must still read MIT, the others AGPL).

**What did not change, and why.**

- The 14 derived files under `contracts/` (section 2): GPL-3.0-or-later, for good.
- Not one byte of any file under `contracts/`. A deployed contract's source is frozen (the header lines, section
  2). Which contracts are deployed was taken from the repository's own records, and where a file could not be
  shown to be undeployed it was treated as deployed. `docs/DEVNET4-REHEARSAL.md` records devnet4 deployments of
  WBLCH, a `BlochAsset` token, the factory, the router, the lens, the `TreasuryFeeCollector` and a pair;
  `docs/DEVNET4-MAINNET-PROCEDURE.md` records the wrapped native token, factory, router, lens and pairs again;
  `deployments/multichain.json` pins the release candidate for the public chains by its pair init code hash, and
  `docs/MULTICHAIN-DEPLOY.md` section 1 names what is deployed from it (factory, router, lens, and the pairs the
  factory creates). Together these cover every contract and, through their imports, all 18 files. The per-chain
  records `deployments/<chain>/frontend.record.json` read `not-deployed` at the commit this change was made on;
  the rule above does not depend on them. So the four contracts written for this project keep their bytes and
  their licence (GPL-3.0-or-later, as deployed), and each takes AGPL-3.0-or-later with its next version.
- `test/mocks/RehearsalMultisig.sol`, for the same reason (devnet4, 2026-10-16). The other mocks and the tokens
  of `test/TestBase.sol` are deployed by the rehearsal scripts on loopback chains only (anvil, the private L2),
  and a forge script is run, not deployed: these are not frozen. No file under `contracts/` imports a file of
  `script/` or `test/`.
- `test/vendor/bridge-v3/`: vendored, pinned by SHA-256, not edited.
- Third-party packages and their notices (section 4), and `LICENSES/GPL-3.0-or-later.txt`, `LICENSES/MIT.txt`.
- No behaviour: nothing was built, deployed or sent, and no code other than the lines named above was edited.

**Earlier versions.** What was published before this change under other terms remains available under those
terms. This change governs this version of the repository and later ones.
