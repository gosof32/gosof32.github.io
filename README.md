# Domain Proof — GitHub Pages verified demo

This repo is the live demo for the GenLayer **Domain Proof** Intelligent Contract.
It publishes the proof file for `gosof32.github.io` so anyone can call `verify()`
and watch the domain become VERIFIED on-chain.

- Contract (Studionet, chain 61999): [`0xB086aa47e3c370C595E72474b001f7b5a4e4F71b`](https://explorer-studio.genlayer.com/address/0xB086aa47e3c370C595E72474b001f7b5a4e4F71b)
- Contract source: https://github.com/gosof32/genlayer-domain-proof
- dApp: https://domain-proof-dapp.vercel.app/ (repo: https://github.com/gosof32/domain-proof-dapp)
- Proof file: https://gosof32.github.io/.well-known/genlayer-proof.txt

## The proof format (from the contract, exact)

`contracts/domain_proof.py`, `_expected_file` (lines 347–348):

```python
def _expected_file(claimant_hex: str, nonce: str, chain_id: int, domain: str) -> str: return
f"address={claimant_hex.lower()}\nnonce={nonce}\nchain={chain_id}\ndomain={domain}\n"
```

So the published file must be exactly these four lines (comments are allowed —
lines starting with `#` are dropped by the parser):

```
address=<claimant wallet, lowercase 0x + 40 hex>
nonce=<32-hex nonce from claim()>
chain=61999
domain=gosof32.github.io
```

Parser rules (`_parse_file`, `_normalize_body`, `_collect`, `_judge`):

- Served as HTTP 200 plain text, UTF-8, at most 16 KB (`MAX_BODY_BYTES = 16_384`).
- Normalization: one leading BOM removed, CRLF/CR → LF, every line trimmed,
  blank and `#` lines dropped; the hash is over that normalized form.
- Keys are case-insensitive, spaces around `=` are allowed, unknown keys are
  ignored. A known key repeated with a **different** value → `UNREADABLE`
  (`ambiguous`).
- `address` and `nonce` are both required: neither present → `NOT_FOUND`
  (`no_proof_fields`); only one present → `UNREADABLE` (`incomplete`).
- `address` must match `^0x[0-9a-fA-F]{40}$`, `nonce` must match `^[0-9a-f]{32}$`.
- If present, `chain` must equal the contract's chain id (61999) and `domain`
  must equal the claimed domain — otherwise `MISMATCH` (`chain_mismatch` /
  `domain_mismatch`). A different address → `MISMATCH` (`address_mismatch`);
  a different nonce → `MISMATCH` (`nonce_mismatch`).
- HTML content is never parsed → `NOT_FOUND` (`html`). The file is
  authoritative: the DNS TXT fallback is consulted only when the file is
  `NOT_FOUND`.

## Step-by-step: claim → publish → verify

### Step 1 — Claim (needs the user's wallet; nothing here does it for you)

1. Open the dApp: https://domain-proof-dapp.vercel.app/
2. Connect a wallet (MetaMask / any EIP-1193 wallet) on **Studionet (chain 61999)**.
   The wallet needs a little test GEN for gas.
3. In the **Claim** panel, enter domain `gosof32.github.io` and submit `claim()`.
   (Alternative UI: GenLayer Studio → contract page → `claim("gosof32.github.io")`.)
4. The claim returns: `claim_id` (expected **2** — claim #1 was `github.com`,
   30 Nov 2026), the `nonce` (32 hex), `nonce_expires_at`, and `file_body` —
   the exact proof text to publish. Copy `file_body` verbatim.

Rules that can bite:

- The nonce is valid **72 hours** (`claim_ttl_hours = 72`, verified live via
  `get_config` on 30 Nov). If `verify()` runs after expiry it fails with
  `[EXPIRED] the claim nonce expired before it was verified; open a new claim`
  — then open a fresh claim and repeat.
- One new claim per minute per address (`[TOO_SOON]`).
- If the same wallet already has an open claim for this domain, `claim()`
  fails with `[DUPLICATE] you already have open claim N for this domain; call
  verify(N) instead` — use that claim id, do not open another.

### Step 2 — Fill the proof file

In `.well-known/genlayer-proof.txt`, replace `<NONCE_FROM_CLAIM>` with the
nonce from Step 1. Check the `address=` line is the wallet that called
`claim()`, lowercase (expected `0x23b978d74e73f77988e61558b4aa543Ea19E957e`).
The file must end up as the four lines above — nothing else except `#` comments.

### Step 3 — Push this repo (GitHub Pages)

1. Create the public repo **`gosof32/gosof32.github.io`** — it does not exist yet
   (checked 7 Dec 2026: the repo page 404s and `https://gosof32.github.io/`
   404s; nothing is published there today).
2. Push these files to `main` (root): `.nojekyll`, `.well-known/genlayer-proof.txt`,
   `index.html`, `README.md`.
   - `.nojekyll` is required: without it, GitHub Pages runs Jekyll, which
     ignores dot-directories like `.well-known/` and the proof file would 404.
3. GitHub Pages for a user site (`<user>.github.io`) publishes from `main`
   automatically. Allow a few minutes, then check
   https://gosof32.github.io/.well-known/genlayer-proof.txt in a browser:
   it must load with HTTP 200 as plain text showing the four lines.
   If it does not appear, check Settings → Pages → Source: "Deploy from a branch",
   branch `main`, folder `/ (root)`.

### Step 4 — Verify (anyone can call it)

1. In the dApp **Verify** panel (or Studio contract page), call
   `verify(<claim_id>)` — e.g. `verify(2)`.
2. Expected result: `status: VERIFIED`, `reason: "ok"`, `method: "file"`,
   claim state `PENDING` → `VERIFIED`. Then `owner_of("gosof32.github.io")`
   returns the claimant address, `is_verified("gosof32.github.io", <address>, 0)`
   is true, and the binding stays fresh for 720 h (`proof_ttl_hours`).
3. Limits: at most one check per 5 minutes per claim (`[TOO_SOON]` otherwise).
   If `verify()` runs **before** the file is live it returns `NOT_FOUND`
   (`http_404`) and the claim stays `PENDING` — that is the designed behavior
   (it is exactly what the 30 Nov `github.com` test showed: claim #1,
   `verify(1)` → `NOT_FOUND` / `http_404`, claim stayed `PENDING`).
   Wait for the Pages deploy, then verify again.

### Step 5 — Milestone evidence

Once the claim is `VERIFIED`, this demo is the Domain Proof **Milestone v1**
evidence for the GenLayer Portal: deployed contract + live dApp + a real
verified binding on a domain the owner controls, with the explorer links for
the `claim` and `verify` transactions. Do not submit the milestone before
`verify()` returns `VERIFIED` — the repo was frozen since 30 Nov and a
milestone without new work would be rejected as repackaging.

## Files in this repo

```
.nojekyll                              # disables Jekyll so .well-known/ is served
.well-known/genlayer-proof.txt         # the proof file (nonce placeholder until Step 1)
index.html                             # minimal landing page for the demo
README.md                              # this file
```

No secrets, keys, or passwords anywhere in this repo. The wallet address in
the proof file is the public GenLayer deployer wallet, already on-chain.
