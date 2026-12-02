# Skyline — 3-Minute Demo Video Script

> **Recorded on the local production build**, against Base Sepolia:
> `http://localhost:3000/dashboard`
>
> Length: **3:00**. One sentence to land: **the curator cannot run.**
> Record at 1920×1080, bookmarks bar hidden, one browser window.
> The five-minute stage run-of-show is in `docs/11-DEMO.md`.

---

## 0. Blocking pre-flight: start the local build in live mode

`NEXT_PUBLIC_*` variables are **inlined at build time**. Editing `.env.local` does not
change a build that already exists — rebuild, then start the production server (not
`next dev`: the dev overlay shows up in the recording):

```bash
cd dashboard
npm run build && npm run start        # http://localhost:3000/dashboard
```

`dashboard/.env.local` must contain the full deployment config with demo mode off:

```
NEXT_PUBLIC_CHAIN_ID=84532
NEXT_PUBLIC_RPC_URL=https://sepolia.base.org
NEXT_PUBLIC_HOOK_ADDRESS=0x2B263944982CE27D9C90429C6ccf61B0c37c0f80
NEXT_PUBLIC_VAULT_ADDRESS=0xDF5C0a4a4aC83D34EdB73DF3CF3Ca804a49B759F
NEXT_PUBLIC_CURRENCY0=0x036CbD53842c5426634e7929541eC2318f3dCF7e
NEXT_PUBLIC_CURRENCY1=0x4200000000000000000000000000000000000006
NEXT_PUBLIC_POOL_FEE=3000
NEXT_PUBLIC_TICK_SPACING=60
NEXT_PUBLIC_DEMO_MODE=false
```

**Five-second check — which mode am I looking at?**

| On screen | Live (correct) | Demo fixture (wrong) |
|---|---|---|
| Total assets | ≈ **7.87 USDC** | 72,000 USDC |
| NAV / share | **0.9760** | 1.0000 |
| Your shares | **5.000000** of 8.066599 | 50,000 |
| `pendingLiquidity` | **0** | 55,556 |
| Claim list | empty | Claim `#1` |

This is not only cosmetic. **In demo mode the buttons are simulated** — they show a
success toast (and the blocked revert) but the state never changes. The
request → blocked → settle → release arc below **only exists on the live chain**, so
live mode is required for this recording.

> **Wrong account shows the same page with 3.066599 shares.** That is the curator
> (`0x27A2…891E5`), whose own bond position is 3.066599; the depositor
> (`0xc96d…AB5A`) holds 5.000000 of a 8.066599 total supply. If “Your shares” reads
> 3.06, switch MetaMask accounts before recording — the withdrawal request would
> otherwise be filed by the curator against their own 3.066599 vault shares, not by a
> depositor.

> If the numbers still say 72,000 USDC, `.env.local` is incomplete, misnamed, or the
> server was started from an older build. Fix and `npm run build && npm run start`
> again. Quick check without a browser: `grep -rlio 2B263944982CE27D9C90429C6ccf61B0c37c0f80 .next/static/chunks`
> must print a chunk — if it prints nothing, the addresses were not baked in.

---

## 1. Wallet and account setup (once, before recording)

- MetaMask on **Base Sepolia (84532)**. Add the network beforehand so no “Add
  network” prompt appears mid-take.
- Two accounts in MetaMask:
  - **Depositor** `0xc96d811952e6f87EFd0ddEDa3b85fe30F768AB5A` — holds **5.000000**
    shares, ~0.002 ETH for gas. This is a throwaway wallet generated for the demo; its
    key is `DEMO_DEPOSITOR_PRIVATE_KEY` in the gitignored `contracts/.env`. It is **not**
    in MetaMask by default: MetaMask → account menu → **Add account or hardware
    wallet → Import account** → paste the key → rename it “Depositor (demo)”.
  - **Curator** `0x27A2dD1823D883935c9824fbaC0a018cE8e891E5` — the deployer account
    already in MetaMask; ~0.0256 ETH for gas.

  If you would rather not import a key, the whole arc also works from the curator
  account alone (it holds 3.066599 vault shares), but request **1.5** shares instead of
  2.5 and expect a smaller pending figure — and the story reads as the curator blocking
  themselves, which is a weaker take.
- Recording on `localhost` avoids the MetaMask `*.vercel.app` domain-reputation
  interstitial entirely, so no pop-up has to be dismissed on camera.
- Turn off MetaMask notifications and sounds, close every other tab and dapp.

**State snapshot the script assumes** (verified on chain):

```
pendingLiquidity            0
isCuratorExitBlocked        false
curatorExitApproved         false
lastCuratorExitRequest      0        (no cooling-off window active)
outstandingClaims           0
curatorLiquidity            46,536,901,550
depositorLiquidity          364,160,580,020
totalAssets                 7,873,683  (7.87 USDC)
navPerShare                 0.976084592775716259
depositor shares            5.000000
```

If any of these already differ, the demo has been run once — **do not film the arc**.
Either reset on a local fork (§7) or film only what is left.

---

## 2. The one-shot budget (read this before you click anything)

This is the **live chain**, not a fork. The state is consumable.

- The demo wallet holds **5.000000** shares. Each `requestWithdraw(2.5)` spends 2.5
  of them. **Two state-consuming takes, total.**
- The **blocked attempt is free**: it reverts during gas estimation, so no MetaMask
  popup opens, no gas is spent, nothing changes. Rehearse it as often as you like
  while a claim is outstanding.
- `requestWithdraw`, `settleClaims` and the successful `requestCuratorExit` are **not
  retakeable**.
- **Never click `curatorExit`.** The last beat only *requests* approval. Exiting
  consumes the curator bond and ends the whole demo.

**Therefore: record the narration separately from the clicks.**

1. Record the voice-over first (unlimited takes), beat by beat.
2. Then do **one** clean click-through of the live flow, silently, at the same pace.
3. Cut them together to 3:00.

Doing both at once means one fluffed sentence burns a take you cannot get back.

---

## 3. Pre-flight checklist (immediately before recording)

- [ ] Deployment shows **live** numbers (§0)
- [ ] **ENFORCED** badge on Overview, `pendingLiquidity` reads `0`
- [ ] Depositor account selected, shows `5.000000` shares
- [ ] Curator account imported and one click away in MetaMask
- [ ] Base Sepolia already added; both accounts have gas
- [ ] Tabs open in order: Overview → Exit gate → Claims → Verification
- [ ] Notifications off, 1080p, cursor visible

### 3.1 Account switches — one during the film, one after

MetaMask is the only thing you change mid-take, and there is exactly **one** switch in
the film (to the curator at 1:45). It happens **before** a click, never between a click
and its confirmation. The switch back to the depositor comes after the take (§6).

| At | Account | Switch? | What you click | Verify first (Overview → “Your shares”) |
|---|---|---|---|---|
| 0:00 start of film | Depositor `0xc96d…AB5A` | already selected | — | **5.000000** of 8.066599 |
| 1:15 | Depositor | **no — stay put** | Request `2.5` | still 5.000000 (it drops to 2.500000 after) |
| 1:45 | Curator `0x27A2…891E5` | **switch here** | Attempt curator exit | **3.066599** of 8.066599 |
| 2:10 | Curator | no | — | 3.066599 |
| 2:30 | Curator | **no — do not switch back** | Settle claims | settlement is permissionless |
| 2:40 | Curator | no | Request curator exit | 3.066599 |
| 2:50 | Curator | no | — | 3.066599 |
| after the take (§6) | Depositor | **switch back** | Request remaining `2.5` | **2.500000** |

**The tell is the shares figure.** 5.000000 = depositor, 3.066599 = curator. If the
number is wrong, you are on the wrong account — fix it before you click, because
`requestWithdraw` from the curator account files the claim against the curator's own
3.066599 vault shares instead of the depositor's 5, and the rest of the arc then tells
the wrong story.

**How to switch cleanly:** do it while the screen is on Overview (so the change of
account does not interrupt the exit-gate shot), then cut the MetaMask picker out in the
edit. Never switch while a success toast or a revert is on screen — it reads as if the
result came from the other account.

**Do not add accounts or networks mid-take.** Base Sepolia and both accounts are set up
in §1; anything else (a new network prompt, “Add token”) belongs before recording.

---

## 4. The script

### 0:00–0:15 — Cold open (Overview)

**Account:** Depositor `0xc96d…AB5A` (5.000000 shares) — selected before recording.
**Screen:** Overview tab, **Curator Exit Parity: ENFORCED** centred.

**VO:**
> “This is a Uniswap v4 pool with a curated liquidity vault. A curator manages the
> strategy; depositors supply the capital. Standard model.
>
> The problem is at the exit.”

---

### 0:15–0:45 — The problem, in three sentences

**Screen:** Hold on Overview; move the cursor along the exit ladder (depositor
liquidity → curator bond → pro rata).

**VO:**
> “When a curator’s strategy starts degrading, they find out before the depositors do.
> Their exit is contractually permitted — the vault is a plain ERC-4626, and redeem
> is symmetric. And their exit consumes pool liquidity, which moves the price against
> everyone still inside.
>
> The curator was paid to manage the strategy, then left ahead of the people who
> funded it.
>
> Every existing curated-liquidity vault treats withdrawal as symmetric. That
> symmetry is the bug.”

---

### 0:45–1:15 — The mechanism (Exit gate)

**Account:** unchanged — Depositor (this beat shows the rule, nothing is signed).
**Screen:** Switch to **Exit gate**. The rule is visible in the code block.

**VO:**
> “Skyline keeps curator capital in a separate Uniswap v4 position, distinguished by
> its salt. The hook keeps its own ledger of depositor withdrawal obligations.
>
> When a removal of curator-bonded liquidity comes through the PoolManager — any
> removal, from any router — the hook checks that ledger. Outstanding obligation?
> Reverted.
>
> And because the position owner is part of the v4 position key, and the PoolManager
> is the only way to modify liquidity, there is no path around this. Not a different
> router, not an aggregator, not a buggy vault.”

---

### 1:15–1:45 — Register the claim (Claims)

**Account:** **Depositor — do not switch yet.** Confirm “Your shares” still reads
5.000000; the request must spend the depositor's shares, not the curator's.
**Screen:** Claims tab → type `2.5` → **Request** → confirm in MetaMask (one popup,
~10 s on Base Sepolia).

**VO:**
> “A depositor requests a withdrawal. The hook records the obligation on-chain
> immediately — no queue the curator chooses to honour, no timelock.”

**On screen:** Claim `#0` appears; `pendingLiquidity` becomes **112,860,603,472**.

**VO:**
> “That number — one hundred and twelve billion liquidity units — is now an
> outstanding claim. The curator’s exit is locked until it is served.”

> Read the figure off the screen, don’t recite it from this page: it is proportional
> to pool liquidity and can drift by a few units. “About 112.9 billion” is fine.

---

### 1:45–2:10 — The demonstration (Exit gate, curator account)

**Account:** **the one switch** — MetaMask → Curator `0x27A2…891E5`, done here, before
the click. Glance at Overview: “Your shares” must read 3.066599. Do the switch while
Overview is on screen so the exit-gate shot is uninterrupted, then cut the picker.
**Screen:** Exit gate → **Attempt curator exit**.

**No popup should appear.** The call fails gas estimation, so the dashboard prints the
decoded revert directly:

> **CuratorExitBlocked**
> “The hook blocked the curator’s exit: 112,860,603,472 liquidity units of depositor
> obligation are still unsettled.”

**VO (slowly, once):**
> **“The curator cannot run.”**

Pause two full seconds. Let the revert sit on screen. Do not talk over it.

---

### 2:10–2:30 — Who bears the loss (Overview)

**Account:** Curator — stay.
**Screen:** Overview; point at the exit ladder.

**VO:**
> “When claims settle, here’s where the money comes from. Depositor liquidity first.
> The curator’s bond stays locked behind the claim — they can’t extract what
> depositors are owed. Only if depositor liquidity provably cannot cover an obligation
> does the bond supply the remainder, bounded by the shortfall.
>
> A market loss is different. That is borne by the shares that bore the risk. The
> curator is not slashed because the pool moved — locking is not slashing.”

---

### 2:30–2:50 — Settle and release (Claims → Exit gate)

**Account:** Curator, and **no switch back**: `settleClaims` is permissionless, so the
curator settles the depositor's claim. Switching here would look like the depositor was
needed to unlock their own money.
**Screen:** Claims → **Settle claims** → confirm in MetaMask. Claim settles FIFO, `pendingLiquidity`
returns to `0`, and **≈2.44 USDC** is paid to the depositor.

Then Exit gate → **Attempt curator exit** again → confirm in MetaMask.

**On screen:** this time it succeeds — the vault grants exit approval.

**VO:**
> “Claims settle FIFO from depositor liquidity. The queue clears. Now — and only now —
> the vault grants the curator’s exit. The ordering was enforced by the hook, not
> promised by the curator.”

> Do not narrate the payout to the cent: it is `convertToAssets` of the claim at
> settlement time (~2.44 USDC now). Say “two point four four” and move on.

---

### 2:50–3:00 — Close (Verification → Overview)

**Account:** Curator — no switch (the approved exit belongs to them).
**Screen:** Verification tab: pending `0`, `curatorExitBlocked` false, bond and
pending checks corroborated. Cut to Overview.

**VO:**
> “These numbers are recomputed from the Uniswap v4 pool itself. Anyone can check.
>
> Skyline. You manage the liquidity. You share the risk. You don’t get to run first.”

**End card:** *Skyline — Curator Exit Parity for Uniswap v4* + repo URL +
`skyline-beta-nine.vercel.app` (the public link, not `localhost`).

---

## 5. Beat sheet (for the edit)

| Time | Tab | Account | Action | Key on-screen value |
|---|---|---|---|---|
| 0:00–0:15 | Overview | depositor (5.000000) | Hold | CEP badge: ENFORCED |
| 0:15–0:45 | Overview | depositor | Point at ladder | depositor → bond → pro rata |
| 0:45–1:15 | Exit gate | depositor | Show rule code | `pendingLiquidity == 0` |
| 1:15–1:45 | Claims | depositor (no switch) | Request `2.5` + confirm | pending `112,860,603,472` |
| 1:45–2:10 | Exit gate | **switch → curator (3.066599)** | Attempt exit (free) | `CuratorExitBlocked(112860603472)` |
| 2:10–2:30 | Overview | curator | Point at ladder | “locking is not slashing” |
| 2:30–2:40 | Claims | curator (no switch back) | Settle + confirm | pending `0`; ≈2.44 USDC paid |
| 2:40–2:50 | Exit gate | curator | Attempt exit + confirm | exit **approved** |
| 2:50–3:00 | Verification → Overview | curator | Cut | pending `0`; blocked `false` |

Only **three** MetaMask confirmations in the whole film: request, settle, approved
exit. Budget ~10 s each and cut the wait.

---

## 6. After the take — leave a blocked state for the judges

Recording locally does **not** change what judges see. Before submission, the Vercel
project still needs one cache-free production build of the same config (`Vercel →
Deployments → ⋯ → Redeploy → uncheck “Use existing build cache”`), otherwise
`https://skyline-beta-nine.vercel.app` keeps serving the 72,000 USDC fixture. Check the
deployed page after the redeploy: it must show ≈7.87 USDC.

The public URL is what judges click. After a clean take it shows a settled claim and an
approved exit, which tells the story backwards.

**Switch back to the Depositor account** (`0xc96d…AB5A`, now showing 2.500000 shares —
the last switch of the session). With the remaining **2.5** shares, request one
more withdrawal from that account. The site then sits in the **blocked** state — a live outstanding obligation and
`curatorExitBlocked = true` — for anyone who opens the link. That claim expires after
the mandate’s `claimTtl` (**86,400 s = 24 h**), so do this close to the judging window.

---

## 7. Fallbacks

- **RPC hiccup / stale read:** reload the page. The dashboard reads
  `https://sepolia.base.org`; a public-RPC lag just needs a refresh, not a rebuild.
- **Local build still in demo mode** (env not baked): `?scenario=blocked` renders the
  blocked panel with fixture numbers and needs no wallet, but the buttons are
  simulated. It is a *panel* shot, not the arc. Fix `.env.local`, rebuild.
- **Port 3000 already in use:** stop the old server (`lsof -ti:3000 | xargs kill`) and
  restart, so you film the new build, not a stale one.
- **State already spent:** record on a local fork. This preserves the live seed and
  gives unlimited retakes:

  ```bash
  anvil --fork-url "$BASE_SEPOLIA_RPC_URL" --chain-id 84532 --port 8546 --auto-impersonate

  cd dashboard
  NEXT_PUBLIC_CHAIN_ID=84532 \
  NEXT_PUBLIC_RPC_URL=http://127.0.0.1:8546 \
  NEXT_PUBLIC_HOOK_ADDRESS=0x2B263944982CE27D9C90429C6ccf61B0c37c0f80 \
  NEXT_PUBLIC_VAULT_ADDRESS=0xDF5C0a4a4aC83D34EdB73DF3CF3Ca804a49B759F \
  NEXT_PUBLIC_CURRENCY0=0x036CbD53842c5426634e7929541eC2318f3dCF7e \
  NEXT_PUBLIC_CURRENCY1=0x4200000000000000000000000000000000000006 \
  NEXT_PUBLIC_POOL_FEE=3000 \
  NEXT_PUBLIC_TICK_SPACING=60 \
  NEXT_PUBLIC_DEMO_MODE=false \
  npm run build && npm run start -- -p 3001
  ```

  On a fork the same wallet works (impersonated), and a fluffed take costs nothing but
  a restart.

---

## Recording notes

- Export 1080p, H.264, under the hackathon upload limit.
- The numbers carry the story; narration is optional but the two pauses at 1:45 and
  2:50 are not.
- A successful `requestCuratorExit` starts a **1-hour cooldown** (`CURATOR_EXIT_COOLDOWN`),
  and a second request inside it reverts `CoolingOff`. This only matters if you try to
  film the arc twice on the live chain — after the approved request, wait an hour or
  film on a fork.
