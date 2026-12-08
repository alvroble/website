+++
title = "Signing a quantum-safe Bitcoin transaction with a SeedSigner (no soft fork)"
date = "2026-12-08"
draft = false
categories = ["Development", "Bitcoin"]
tags = ["bitcoin", "seedsigner", "sparrow", "pqsb", "quantum", "psbt"]
description = "I spent coins from a PQSB quantum-safe vault on testnet5 with an air-gapped SeedSigner and Sparrow. What I built, how a spend goes, and why it's not practical yet."
+++

This week I spent coins from a quantum-safe vault on testnet5 ([here is the transaction](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13)). The keys stayed in an air-gapped SeedSigner, Sparrow was the coordinator, and everything went between them with QR codes.

The scheme is [PQSB (Practical Quantum Safe Bitcoin)](https://github.com/EspressoSystems/PQSB), a paper and implementation by Espresso Systems. What caught my attention is that it works on Bitcoin as it is today, with the opcodes we already have. I wanted to see how it feels with a real hardware wallet, so I built it.

In this post, a "vault" is one PQSB output: a P2WSH address that looks like any other, but its script is the PQSB lock. Each vault can be spent only once. The SeedSigner derives every vault from the seed, a security level and a vault number, so your seed words back up all of them.

It works, and I had a lot of fun with it. But I don't think it's practical yet, and in this post I want to explain why: what I built, how a spend goes step by step, and the problems I found on the way.

**Important: this is not audited. I only used test networks, please don't use it with real money.**

![The PQSB screens on SeedSigner: vault export, level picker, spend review and search progress](images/seedsigner-pqsb-screens.png)

## Why it doesn't need a soft fork

Most proposals to protect Bitcoin from quantum computers need new opcodes or a new output type, so a soft fork. PQSB only uses opcodes that already work in SegWit v0 scripts: `OP_HASH160`, `OP_RIPEMD160`, `OP_PICK`, `OP_ROLL`, `OP_SIZE`, `OP_CHECKSIGVERIFY` and `OP_CODESEPARATOR`. It uses ECDSA signature checks in a strange way: not to prove that you own a key, but to force the transaction to have a special property that only the owner can find.

I'll try to explain how it works with the SegWit version, which is the one I used:

1. When you create a vault, the signer generates 79 secret numbers. Each one is turned into a one-time "opening", which is an ECDSA signature with a fixed public nonce (its r is only 21 bytes). The script only stores the HASH160 of each opening. And because it's P2WSH, nobody sees the script until the coins are spent.
2. To spend, the witness reveals 9 of these openings. For each one it also includes a second signature T and two public keys, and the script does four ECDSA checks against the sighashes of the transaction. With `OP_CODESEPARATOR` the same transaction gives ten different sighashes. Then `OP_SIZE` checks that each T is exactly 58 or 59 bytes. A normal signature has around 71 bytes, so such a short one only appears when the sighash and the secret match in a specific way.
3. The signer knows the 79 secrets, so it can check very fast if a transaction works with 9 of them. It changes `nLockTime` and `nSequence`, which don't matter for anything else, until one works. At level 64 this takes around 57,000 tries on average.
4. Now the attacker. A quantum computer could break any ECDSA key, but when the spend is in the mempool the attacker only knows those 9 openings. To steal the coins, they need another transaction, paying to them, that also works with the same openings. The paper says the chance is at most 2^-level per try, so around 2^64 tries at level 64 and 2^80 at level 80. This depends on hashes and on work, not on discrete logarithms.
5. At the end the script also checks a normal key with `OP_CHECKSIG`, so against classical attackers it's not weaker than a normal output.

The spend also respects the standard P2WSH relay rules: the script is 1,985 bytes, there are 51 witness items and none is bigger than 80 bytes. So any Bitcoin Core node relays it with the default settings, you don't need to send it to a miner. This is why I only built the SegWit version. Legacy PQSB uses bare scripts of around 10 KB that nodes don't relay, so a miner would have to include it directly.

## Where quantum work in Bitcoin is now, and where PQSB is

In December 2026 nothing quantum-resistant is active in Bitcoin, and all the official proposals are still drafts. But the last days have been busy:

- BIP 360 (P2MR, Pay to Merkle Root), by Hunter Beast, Ethan Heilman and Isabel Foxen Duke, was [published in the BIPs repo in February](https://www.forbes.com/sites/digital-assets/2026/02/23/bitcoin-took-its-first-step-against-quantum-computers/). It's like Taproot without the key path: the output only commits to a Merkle root of scripts, so there is no public key on-chain while you hold the coins. This solves the long exposure problem, but not the moment when you spend and your key is in the mempool. For that you need post-quantum signatures, and those are other BIPs.
- BIP 361, [published in April](https://www.theblock.co/news/ecosystems/2026-04-15-bitcoin-researchers-propose-phased-sunset-of-legacy-signatures-to-address-quantum-risks-397556), proposes a migration in phases: first stop new payments to vulnerable outputs, and years later make old ECDSA and Schnorr spends invalid. It's the most controversial one, because coins that don't move would be frozen.
- On December 2, the NSA, CISA and the Office of the National Cyber Director [asked for an immediate move to post-quantum cryptography](https://bitcoinmagazine.com/news/bitcoin-developers-post-quantum-signatures), because of new findings that they didn't explain.
- On December 3, nine Bitcoin Core contributors (Pieter Wuille, Antoine Poinsot, Jonas Nick, Tim Ruffing and Murch among them) said that post-quantum signatures are now their top priority. They plan drafts for a signature scheme, its Script integration and at least one new output type before the end of January 2027 ([Optech #434](https://bitcoinops.org/en/newsletters/2026/12/04/)). Mike Schmidt from Brink says it [would be opt-in and no coins would be frozen](https://cryptobriefing.com/brink-quantum-resistant-bitcoin-signatures-opt-in/).
- On December 7, Antoine Poinsot published the [design of that group on Delving Bitcoin](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338). It's a new output type with a Merkle tree of scripts, similar to P2MR, with two leaf versions. The post-quantum leaf uses SHRINCS signatures, or SHRINCS together with P-521. The classical leaf uses only P-521, not secp256k1. There is also a "tripwire", a P-521 point that disables the classical leaf if someone shows they can break elliptic curves. Wallets always need a SHRINCS path, and the group doesn't take a position on freezing old coins. The thread already has a lot of discussion, mainly about removing secp256k1, about P-521 and about the tripwire.
- Post-quantum signatures are big. A stateless SHRINCS signature is up to 5,777 bytes and SLH-DSA is 7,856 bytes, although a stateful SHRINCS signature can be only 548 bytes. Compared to this, the ~4 KB witness of PQSB is not so crazy.
- About 35.6% of the value in the UTXO set (around 7.16 million BTC) is already in outputs with the key or script public ([Optech #434](https://bitcoinops.org/en/newsletters/2026/12/04/)).

So where is PQSB in all this? It's the only option you can use on mainnet today: it doesn't need any activation, and there are already PQSB spends mined. I see it as a bridge for people who want protection before a soft fork, not as a replacement. It also has clear limits. It only protects coins that you move into a vault, each vault is used once, the transactions are heavy, it's not audited, and the security depends on the level you can afford to compute. When real post-quantum signatures are active, they will be the better option. Until then, it's nice to know that we have something.

## What I built (both sides)

A hardware wallet alone is not enough. You also need a coordinator that understands these scripts, and there was none. So I built both: the signer on SeedSigner and the coordinator on Sparrow. Both are experimental forks.

On SeedSigner ([code on GitHub](https://github.com/alvroble/seedsigner/tree/claude/project-thread-ljcfmf)):

- PQSB's SegWit lock code, taken from their Python implementation (an earlier version, the "P2WSH lock with pins"), running without changes on the device.
- Vaults derived from the seed. PQSB's tool generates random secrets and saves them in a JSON file, but SeedSigner doesn't store anything. So each vault comes from the seed at `m/20819'/coin'/level'/index'`, using a deterministic generator instead of randomness. If you have your seed words, you have all your vaults. The path is hardened, so even if a quantum computer gets a vault's normal key from the chain, it can't go back to the seed.
- No randomness at all. Apart from the seed, nothing on the device is random: the openings use PQSB's fixed public nonce, the one normal signature uses RFC 6979, and the search counts up in order. So a bad random number generator can't leak anything, but everything depends on the seed. A weak seed exposes every vault. Also, the generator that turns the seed into vault secrets is my own construction, and nobody has reviewed it.
- New screens. In Tools > PQSB vault you choose the seed, the level (64, 72, 80 or 88) and the vault number, and you export it to the coordinator with an animated QR. Signing has its own review screens, a progress screen for the search, and error screens.
- Two ways to export a vault. "Export to coordinator" is an animated QR (UR bytes) of 2,007 bytes: a "PQSBVAULT" header and a version byte, the seed fingerprint, the network, the level, the vault number, and the full 1,985-byte witness script. The coordinator needs the script to build the spend and to check the signed result. "Address QR" is a normal static QR with only the vault's address. It's enough to send coins to the vault or watch it from another wallet, but not to spend it.
- Checks before signing. The device rebuilds the script from the seed and refuses if it doesn't match. It also checks that the change goes to another vault of the same seed, and never to the vault being spent.
- The search is in pure Python. No new dependencies, which is good for SeedSigner, but it's slow (more about this later).
- I also made a small CLI/TUI coordinator, a regtest network in Docker and a simulated SeedSigner, to test the whole flow without hardware.

On Sparrow ([code on GitHub](https://github.com/alvroble/sparrow/tree/pqsb-coordinator)):

- A new dialog in Tools > PQSB Vaults (Experimental). From there you scan or paste a vault, refresh its balance, fund it from your wallet, create the spend, show it as an animated QR, scan the signed result and broadcast it.
- A Java port of PQSB's script model. Sparrow checks the signed spend with it, and with the relay limits, before letting you broadcast.
- It remembers which vaults are spent and refuses to create a second spend from the same vault.
- It creates exactly the same PSBT bytes as the Python coordinator, so the same SeedSigner works with both.

Both sides talk through a new proprietary PSBT field that I defined. It goes on the vault input and on the change output, with the key `0xFC | "pqsb" | 0x00` and a 10-byte value: the seed fingerprint (4 bytes), the network (1), the level (1) and the vault index (4, little-endian). With it, the SeedSigner knows which vault to rebuild from the seed without storing anything. The input also carries the witness UTXO and the witness script, and the device refuses to sign if that script doesn't match the one it rebuilds. When it signs, it writes the nLockTime and nSequence it found into the unsigned transaction and returns the final witness.

What I didn't build:

- Legacy PQSB, because its spends are not standard and nodes don't relay them.
- PQSB's fast solvers. They have C, CUDA and Metal versions, but the device uses the Python one, and this is why only level 64 is fast.
- PQSB's newer SegWit layout. They moved from "pins" to "tags over groups", and I used the older one.
- More than one vault per transaction, and fee bumping. There is one PQSB input per spend, and bumping the fee would mean a second spend of the vault.
- Standard PSBT handling. PQSB needs custom PSBT fields, and the signer changes the transaction (I explain this later).

## A spend, step by step

This is what I did on testnet5, with Sparrow on testnet5 and the SeedSigner set to Testnet.

1. Create two vaults on the SeedSigner: Tools > PQSB vault > choose the seed > Level 64 (~3 s) > Vault #0 > Export to coordinator, and the same for Vault #1. You need the second one from the beginning, because the change of the spend has to go to a new vault.
2. Import both into Sparrow with Tools > PQSB Vaults > Scan Vault. The export includes the full 1,985-byte script, so even this is an animated QR.
3. Fund vault #0. "Fund…" opens the normal Send tab of Sparrow with the vault address. For everybody else it's just a P2WSH output, and nobody can know it's PQSB until it's spent.
4. Create the spend. "Spend…" asks for the destination, the amount, and which new vault receives the change. Sparrow creates a PSBT with one input, my payment and the change to vault #1. It includes both scripts (input and change) and custom `pqsb` fields with the fingerprint, level and index of the vault.
5. Send it to the SeedSigner. "Show PSBT" shows it as an animated QR of about 4.3 KB, and I scan it with the SeedSigner.
6. The SeedSigner checks it. It sees the `pqsb` field and goes to the PQSB screens. It rebuilds the script of vault #0 from the seed, checks that the coin and the change vault are its own, and shows me the amount sent, the change and the fee.
7. Review and sign. I review the outputs and press "Sign (PQSB search)". The screen says it expects about 57,000 tries, and then a progress screen counts them. I was not lucky this time. You can see the number of tries in the transaction itself: the locktime is 468,811 seconds after the start of the range, so the device tried around 468,800 locktimes, about 8 times more than the average. The search goes in order, but you can't predict where the hit is, so 57,000 is only the expected value. It took about 30 seconds, so my SeedSigner does around 15,600 tries per second.
8. Before showing anything, the device checks the final spend with PQSB's Script model and with Bitcoin Core's relay limits.
9. Back to Sparrow. The SeedSigner shows the signed PSBT as another animated QR and I scan it with Sparrow. Sparrow accepts that the device changed only the locktime and the sequence, and nothing more. Then it does its own script check and I press Broadcast.
10. Vault #0 is now used. Sparrow marks it as spent, and if I try to spend it again it refuses.

![Sparrow's PQSB Vaults dialog: vault 64/300 spent, its change in 64/301, and a second spend refused](images/sparrow-pqsb-vaults.jpg)

*The PQSB Vaults dialog in Sparrow, from my regtest tests: one vault spent, its change in the next one, and the second spend refused.*

### Inside the transaction

The [transaction](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13) was mined on testnet5 in block 9,079, on December 7. It spends 100,000 sats from the vault, sends 50,000 to a normal address and 48,896 as change to the next vault, with a fee of 1,104 sats (1 sat/vB). Some details I found interesting:

- The locktime is 500,468,811. This is a timestamp: Sunday, November 10, 1985. It's one of the two fields the device changes during the search. PQSB keeps it between 1985 and 2002, so it's always in the past and never delays the transaction.
- The nSequence is 0x80000001. It's the other field of the search, and bit 31 is set, so there is no relative timelock.
- There are 51 witness items: one normal signature, then 9 groups of (T, key A, opening, key B, index), then 4 "pin" tags, and at the end the 1,985-byte witness script with the 79 HASH160 commitments.
- Size: 4,039 bytes, 3,858 of them witness. That's 1,104 vB (Sparrow shows 1,103.50) and 4,414 weight units. A normal P2WPKH transaction with one input and two outputs is about 141 vB, so this one uses about 8 times more block space and pays about 8 times more fee.
- The change vault was spent in the same block. The 48,896 sats went to a new P2WSH address that looks like any other, and then I spent that vault too, in the [next transaction of block 9,079](https://testnet5.com/explorer/tx/1a842d8cc494d4a46ef2cb5056a7ae4f60ac89cc9d4d30fb3db105fe2dc8f4a0): 1,061 vB, no change, and again a locktime in 1985. So two quantum-safe spends, one after the other, in the same block.

![The testnet5 spend in Sparrow: 4,039 B, 1,103.50 vB, 1,104 sat fee, locktime 1985-11-10](images/testnet5-spend-details.jpg)

*The spend in Sparrow. The locktime appears as a date in November 1985, because it's the field the SeedSigner changed during the search.*

![The vault input in Sparrow, with the PQSB witness items labelled as generic signatures and pubkeys](images/testnet5-spend-input.jpg)

*The vault input. Sparrow doesn't know PQSB, so it shows the witness items as normal signatures and pubkeys. In reality they are the openings, the short T signatures, the A and B keys and the indexes.*

## Problems I found

It works, but I wouldn't use it with real money yet. These are the problems I found, more or less from the most to the least important.

**1. Someone has to remember which vaults are used, and it can't be the SeedSigner.** A vault can only be spent once. If you sign a second, different spend, you reveal more openings and the lock becomes weaker. Signing the same PSBT twice is fine, because the device is deterministic and gives exactly the same transaction. SeedSigner is stateless by design, so it doesn't know if it already signed something for vault #0. Only the coordinator knows it. If you use two coordinators, restore your seed in another wallet or lose your Sparrow wallet file, you have to rebuild this state by checking the chain vault by vault. And if someone sends coins to a vault twice, the second coin can't be spent safely. Every spend empties the vault (the change goes to the next one), but keeping track between devices is your job. At least there are enough vaults: about 2.1 billion per level and per seed.

**2. The QR codes are very big.** The PSBT that goes to the SeedSigner is about 4.3 KB, because the 1,985-byte script is included twice, once for the input and once for the change vault (without change it's about 2.2 KB). The signed PSBT that comes back has a similar size. By default, SeedSigner's animated QRs carry 30 bytes per frame, at most about 6 frames per second. In theory that's 15 to 30 s to send the PSBT to the device and 30 to 45 s to get the signed one back (about 10 s with High density). In reality it was worse: about 45 seconds to scan the PSBT with the SeedSigner, and about 1 minute 30 seconds holding the SeedSigner in front of my laptop camera to get the signed spend into Sparrow.

**3. Above level 64 the device is too slow.** Every 8 extra bits of security multiply the work by 256. The transaction has the same size at every level, only the search gets longer.

| Level | Expected tries | Time on my SeedSigner |
| --- | --- | --- |
| 64 | ~57 thousand | ~4 s |
| 72 | ~15 million | ~16 min |
| 80 | ~3.7 billion | ~2.7 days |
| 88 | ~950 billion | ~2 years |

These times use the speed I measured on my SeedSigner, around 15,600 tries per second in Python. They are averages, and as you saw in my spend, one search can take several times longer. The problem is that PQSB's authors recommend 80 bits or more for real value, and on a SeedSigner that's almost three days of computing. To fix it we need a native search on the device or faster hardware. You could send the search to a GPU, which is fast, but then that computer sees all your secrets.

**4. It uses about 8 times more block space.** Around 1,100 vB per spend, compared to about 141 for a normal one. And you can't use RBF to bump the fee, because the replacement would be a second spend of the vault.

**5. It doesn't follow wallet standards.** It needs custom PSBT fields. The signer also changes the locktime and the sequence of the unsigned transaction, and BIP 174 doesn't allow that, so every coordinator needs special code for it. Today only two coordinators understand it: my Sparrow fork and my Python tool.

### What I would do differently in the UX

This was an experiment, and some of my choices made things harder than needed:

- Don't send the scripts in the PSBT. The device can rebuild them from the seed with the level and index, so the PSBT going in could be under 1 KB instead of 4.3 KB.
- Send back only what's new (the witness items, the locktime and the sequence), not the full signed PSBT. The coordinator already has the rest, and the 1,985-byte script too.
- Export vaults as addresses only. The coordinator needs the address to fund and watch a vault, not the full script, so many vaults could fit in one QR instead of one animated QR per vault.
- Pick the change vault automatically (the next unused index) instead of asking for it.
- Watch a range of vault addresses, like the gap limit in normal wallets, so a coordinator can find used vaults from the chain after a restore.
- Use a higher QR density by default for PQSB transfers.
- Offer only level 64 on the device, or show a clear warning for 72 and above, since they are not usable today.

## Is it practical?

Not yet, but it's closer than I thought. An air-gapped, stateless and open-source signer can make quantum-safe spends on Bitcoin today, and a normal coordinator like Sparrow can work with it. What's missing is not cryptography or a consensus change. We need a fast native search on the device, a standard way to keep track of vaults between wallets, and PSBT rules so that wallets don't need special code for it.

I like that these are wallet problems and not consensus problems. If quantum computers become a real threat, fixing wallets is much faster than agreeing on a soft fork.

If you want to look at it in more detail:

- PQSB repo and paper: [github.com/EspressoSystems/PQSB](https://github.com/EspressoSystems/PQSB)
- My SeedSigner fork: [github.com/alvroble/seedsigner](https://github.com/alvroble/seedsigner/tree/claude/project-thread-ljcfmf)
- My Sparrow fork: [github.com/alvroble/sparrow](https://github.com/alvroble/sparrow/tree/pqsb-coordinator)
- The testnet5 spend: [ed3e0e0f…6b13](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13)

Remember that this is unaudited research code. Use it only on test networks.

That said, I might test it myself with a small amount of real money on mainnet in the next weeks :)
