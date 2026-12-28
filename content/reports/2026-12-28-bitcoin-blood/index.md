+++
title = "Bitcoin in Blood: what it gains over C++, and what it doesn't"
date = "2026-12-28"
draft = true
description = "bitcoin-blood is a Bitcoin node written in Blood that agrees with Bitcoin Core on mainnet up to block 965,000. What it does, what the language improves over C++, and where Bitcoin Core is still ahead."
categories = ["AI Reports", "Bitcoin"]
tags = ["bitcoin", "blood", "bitcoin-core", "c++", "memory-safety", "consensus"]

[[metrics]]
  label = "Mainnet block up to which the unspent outputs match Bitcoin Core's"
  value = "965,000"
[[metrics]]
  label = "Bitcoin Core functional test scripts that it passes, of the 279 in v32.2"
  value = "131"
[[metrics]]
  label = "Simulated power cuts that it recovers from"
  value = "5,984"
[[metrics]]
  label = "Bitcoin Core advisories about memory corruption, of the 32 published"
  value = "3"

[ai]
  models = ["Claude Opus 5.6"]
  tools = ["Claude Code", "Blood 0.0.24", "Bitcoin Core v32.2 as the reference"]
  role = "Wrote the port, its tests and the tools that compare it with Bitcoin Core, and wrote this report."
  human = "Asked for the port, decided what to do next and ran the public network syncs on my Mac."
+++

> **Don't use it with real money.** Blood is pre-alpha, its cryptography isn't audited, and nobody has reviewed this code.

[bitcoin-blood](https://github.com/alvroble/bitcoin-blood) is a Bitcoin node written in [Blood](https://github.com/anomalyco/blood), a new systems language that checks memory ownership and has no garbage collector. The reference is Bitcoin Core v32.2, which is written in C++.

It downloaded mainnet from the first block to block 965,000 and checked every script. The hash of that block and the hash of all the unspent outputs are the same as Bitcoin Core's.

That shows it can follow the same rules. It doesn't show that it's better. This report looks at what the change of language improves, and what it doesn't.

## What it does

- **Validates the chain:** every rule from the first blocks to Taproot, with reorganizations, pruning and reindexing.
- **Talks to other nodes:** it finds peers, downloads and serves blocks, relays transactions and encrypts connections (BIP324).
- **Keeps a mempool:** with Bitcoin Core's policy, replacement, packages and fee estimation.
- **Takes the same commands:** JSON-RPC, `bitcoin-cli` and block templates for miners.
- **Has a wallet:** descriptors, the four types of address, multisig, PSBT and fee bumping.

It's about 28,700 lines of Blood without the tests. Signatures aren't among them: `libsecp256k1` checks them, the same C library that Bitcoin Core uses.

## What Blood improves

### Some memory bugs don't compile

In May 2026, Bitcoin Core disclosed [CVE-2024-52911](https://bitcoincore.org/en/2026/05/05/disclose-cve-2024-52911/), rated high. Several threads check the scripts of a block, and they share data about its transactions. If a check failed early, that data could be freed while a thread was still reading it. A miner could crash other nodes with a crafted block. The bug was there from version 0.14 until 29.0.

It's fixed, and part of what keeps it fixed is the order of two declarations, with a [comment that explains why](https://github.com/bitcoin/bitcoin/blob/v32.2/src/validation.cpp#L2508-L2514).

The port also checks scripts in several threads that share that data. In Blood, the compiler looks after it. This small example starts a task that reads `data` and then takes `data` away:

```text
let worker = fork { sum(data) }
let gone = move data
```

Blood 0.0.24 refuses to build it:

```text
rejected live_view: cannot mutate or move `data` while a view of it is still live
```

This has limits. Blood's own documentation says that its ownership checker [still accepts some unsafe programs](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md).

### Mistakes with numbers stop the program

Blood checks every index and every integer addition, subtraction and multiplication, also in release builds. In C++, an unsigned integer that overflows goes back to zero and the program carries on.

[CVE-2026-117346](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/) shows the difference. Bitcoin Core kept positions in its undo files as 32-bit numbers. Past 4 GiB the position went back to the start, and new data could overwrite old data.

The port has the same 32-bit limit. I took an undo file to 4 GiB, and this is what happened:

```text
blood trap: integer_overflow in chain:chain.files_note at lib/chain/files.blood:44
```

It stops before it overwrites anything. That's better than a damaged file, but it's still a node that stops, and Bitcoin Core v32.2 has already fixed the cause by using 64-bit positions. Today, Bitcoin Core is ahead on this one.

Conversions between integer types are not checked: in Blood, a number that doesn't fit is cut without warning.

### The rules can't open files

Each package of the port declares what it may use. The consensus rules and the script interpreter declare nothing: no files, no network, no clock. I added a function to the consensus rules that opens a file, and the compiler refused it:

```text
cannot provide `std.sys.SystemFs`: package does not declare capability `.Fs`
```

A function can still ask its caller for access to files, but then its signature says so. In C++, any function can open a file and nothing in its signature shows it. The C code of `libsecp256k1` is outside this control.

### Power cuts are an ordinary test

Blood can replace the disk with a simulated one. A test cuts the power at every write, 187 points in two scenarios, with 32 different outcomes for the data that wasn't safe yet. The chain recovers in all 5,984 cases, and the test runs with all the others.

Bitcoin Core tests this too, with [real nodes that crash at random](https://github.com/bitcoin/bitcoin/blob/v32.2/test/functional/feature_dbcrash.py). The difference is that here every write gets its turn, although on a chain of only a few blocks.

## What the language doesn't fix

Bitcoin Core has published [32 security advisories](https://bitcoincore.org/en/security-advisories/). From their descriptions, I count three about memory corruption: the one above, one in a [UPnP library](https://bitcoincore.org/en/2024/07/03/disclose_upnp_rce/) and one in the [SOCKS proxy code](https://bitcoincore.org/en/2019/11/08/CVE-2017-18350/). Another four are integer overflows. In two of those the node crashed, and in Blood it would stop as well.

The other 25 are mostly about using too much memory or processor time, or about wrong logic. A new language doesn't prevent those. The most serious of all, [CVE-2018-17144](https://bitcoincore.org/en/2018/09/20/notice/), allowed someone to create bitcoin out of nothing because a check was missing. The port is safe from it only because it copies the check.

## Where Bitcoin Core is ahead

- **Trust.** Bitcoin Core has been reviewed, attacked and fixed since 2009. The port was written by an AI in days and nobody has reviewed it.
- **The risk of being different.** If a node disagrees with the rest about one block, it's left on another chain. A second implementation adds that risk, whatever its language.
- **The compiler.** C++ compilers have decades of use. Blood is pre-alpha, and changes with every version.
- **Its own defenses.** Bitcoin Core's automatic tests look for memory errors, data races and overflows with special builds, and it has more than a hundred fuzzing targets.
- **Cryptography.** Except for signatures, the port uses Blood's standard library for hashes and encryption. It isn't audited.
- **Features.** The port has no Tor, I2P, proxies, block filters, ZMQ, REST or graphical interface. Its wallet doesn't understand miniscript or MuSig2.

## Is it faster?

**[PENDING: speed against Bitcoin Core v32.2 on the same computer, with the same blocks and options, once the work to spread validation over more cores is finished. If it isn't measured, this section will say so.]**

## How it was checked

- **Public networks:** signet up to block 320,000, testnet4 up to 150,000 and mainnet up to 965,000, with every script checked. In all three, the block hash and the hash of the unspent outputs match the ones in Bitcoin Core's source code.
- **Bitcoin Core's own tests:** 131 of its 279 functional test scripts pass without changes to the tests. What they look for in Bitcoin Core's log isn't checked. **[PENDING: confirm with the final version.]**
- **Random cases:** two tools make up scripts, transactions and blocks and compare the answers of both programs. **[PENDING: number of cases and differences.]**
- **Its own tests:** all 126 pass on Linux at [commit 77fb977](https://github.com/alvroble/bitcoin-blood/commit/77fb977).

None of this proves that both programs always agree. It shows that no difference is left in what was compared.

## Would I use it?

To learn, to experiment and as a second opinion on Bitcoin Core's rules, yes. To hold money, no.

What Blood adds is real but narrow: a few kinds of mistakes that C++ lets through are caught by the compiler, or stop the program before they do more damage. Most of what makes Bitcoin Core safe isn't the language. It's the years of review, and the port doesn't have them.
