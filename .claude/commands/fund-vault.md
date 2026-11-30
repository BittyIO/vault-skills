Fund a BittyVault by sending the chain's native coin from the asset manager's wallet — ETH, or BNB
on BSC. The vault wraps it on arrival (WETH, or WBNB on BSC).

**Usage:** `/fund-vault [amount]`

- `[amount]` — native coin to send (default `0.01`)

Below, `<native>` and `<wrapped>` are `NATIVE` and `WRAPPED_NATIVE` from `bin/bitty env`.

Arguments: $ARGUMENTS

Run every command from the repo root.

---

Funding never deposits anywhere by itself: an auto-yield route the owner set is swept later by the
keeper, not on arrival. Any other token is funded with an ordinary ERC-20 `transfer` to the vault.

---

## Steps

### 1. Who pays

```bash
bin/bitty env                                          # NETWORK, VAULT_ADDRESS, NATIVE, WRAPPED_NATIVE
bin/bitty me                                           # → <payer>, the asset manager's address
bin/bitty role                                         # must not be "owner"
bin/bitty token <wrapped>                              # → <weth> 18 <wrapped>
```

- `VAULT_ADDRESS=<unset>` → stop: `Error: no vault yet — run /deploy-vault first.`
- `bin/bitty me` errors → stop: no key yet, run `/new-assetmanager` first.
- `role` prints `owner` → stop: the owner's key must never be used here.

No preflight: funding works before the manager's grant is in force.

### 2. Enough <native>?

```bash
bin/bitty cast balance <payer> --ether
```

Below `<amount> + 0.005` (gas headroom) → stop:
```
Error: <payer> holds <balance> <native>; it needs <amount> plus gas.
```
On Sepolia, add: `Get Sepolia ETH from https://cloud.google.com/application/web3/faucet/ethereum/sepolia`.
On any other network, say this is real <native>.

### 3. Preview and confirm

```bash
bin/bitty balance <weth>                               # the vault's <wrapped> before
```

```
Fund vault
  Vault : <vault>
  Send  : <amount> <native> from <payer>, wrapped to <wrapped> by the vault
```

Ask: `Send <amount> <native> to the vault? (yes/no)`. Stop on anything but yes.

### 4. Send

```bash
bin/bitty send --value <amount>ether      # "ether" is cast's unit for 10^18 — BNB too
```

### 5. Result

```bash
bin/bitty balance <weth>
```

```
Vault funded!
  Tx         : <hash and explorer link>
  Sent       : <amount> <native> (wrapped to <wrapped>)
  Vault <wrapped> : <before> → <after>   (bin/bitty human <raw> 18)
```
