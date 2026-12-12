+++
title = "pydnssec-prover: a security audit before release"
date = "2026-12-12"
draft = false
description = "An AI-assisted audit of pydnssec-prover, a pure-Python port of the Rust dnssec-prover that checks DNSSEC proofs such as BIP 353 payment instructions. 13 bugs fixed, and after the fixes the port gives the same verdict as the Rust reference on every input tested."
categories = ["AI Reports", "Bitcoin"]
tags = ["bitcoin", "bip353", "dnssec", "rfc9102", "python", "security", "audit", "differential-testing"]

[[metrics]]
  label = "Bugs found and fixed before release, 3 of them critical or high"
  value = "13"
[[metrics]]
  label = "Inputs where the port and the Rust reference disagree, after the fixes"
  value = "0"
[[metrics]]
  label = "Inputs compared against the Rust reference"
  value = "21,836"
[[metrics]]
  label = "Runtime dependencies"
  value = "0"

[ai]
  models = ["Claude Opus 5.5"]
  tools = ["Claude Code", "a Rust oracle built from dnssec-prover 0.6.11", "Project Wycheproof vectors"]
  role = "Reviewed the pull requests, compared the code with the Rust reference line by line, built the differential tests, wrote the fixes and this report."
  human = "Set the scope and the development principles, reviewed and signed every commit, and merged every pull request."
+++

> **An AI-assisted audit, not a professional one.** It finds bugs by comparing the port with the Rust reference and with published test vectors. It can't prove the absence of bugs, and the Rust reference itself is outside its scope.

[pydnssec-prover](https://github.com/alvroble/pydnssec-prover) checks [RFC 9102](https://www.rfc-editor.org/rfc/rfc9102) DNSSEC proofs in pure Python, with no dependencies. A wallet can use it to check [BIP 353](https://github.com/bitcoin/bips/blob/master/bip-0353.mediawiki) payment instructions such as `matt@mattcorallo.com` offline: the proof chains the DNS answer to the root key, so the wallet doesn't have to trust any resolver. It's a port of Matt Corallo's Rust [dnssec-prover](https://github.com/TheBlueMatt/dnssec-prover).

This report covers the code at [commit 3f8c1fd](https://github.com/alvroble/pydnssec-prover/commit/3f8c1fd), after four pull requests with fixes and before the first release.

## Verdict

No way was found to make the library accept a forged proof, or a proof for one name as an answer for another. That's only true after the fixes below; before them, there were three ways. On every input tested, the port and the Rust reference now give the same verdict.

The library is safe to use if the caller does the three things in [What callers must do](#what-callers-must-do).

## How it was checked

The port must accept exactly what the Rust reference accepts. Nothing more, or an attacker has a way in; nothing less, or valid payments fail. So every test feeds the same proof and name to both and compares the results: the verdict, the verified records and the validity window.

```text
                 ┌─▶ dnssec-prover 0.6.11 (Rust) ───────┐
  (proof, name) ─┤                                      ├─▶ result == result ?
                 └─▶ pydnssec-prover (Python) ──────────┘
```

On top of that, every module was compared with its Rust counterpart line by line: the parser, the delegation walk, the NSEC and NSEC3 proofs of non-existence, CNAME and DNAME handling, RSA and ECDSA.

{{< bars title="Inputs compared with the Rust reference: differences after the fixes = 0" >}}
Real and crafted proofs (corpus) | 38 | 38
Wycheproof signature vectors | 2280 | 2,280
Signature edge cases and bit flips | 5668 | 5,668
Proofs with bits flipped | 6250 | 6,250
Proofs with records dropped, repeated, reordered or injected | 7600 | 7,600
{{< /bars >}}

## What was found

13 bugs, all fixed and merged. Each fix came with a test that fails without it.

| Severity | Bug | What an attacker or a bad network could do | Fixed in |
|---|---|---|---|
| **Critical** | `verify_byte_stream` ignored the name it was asked about | Pass a valid proof for `alice@example.com` as the answer for `bob@example.com`, and get Alice's payment address accepted for Bob | [#5](https://github.com/alvroble/pydnssec-prover/pull/5) |
| **High** | A proof missing the NSEC3 record that proves "no closer name exists" was accepted | Drop that one record and make a wildcard answer stand in for a name that has its own records ([#1](https://github.com/alvroble/pydnssec-prover/issues/1)) | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| **High** | A DNAME for `foo.com.` was applied to `evilfoo.com.` | Whoever controls `foo.com.` redirects lookups under `evilfoo.com.` | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| Medium | A CNAME cycle made name resolution loop forever | Hang the caller with a proof containing a CNAME loop | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| Medium | Signatures from a key not yet published made the whole proof fail | Nothing malicious: valid proofs from zones in the middle of a key rollover were rejected, as in Rust 0.6.10 | [#8](https://github.com/alvroble/pydnssec-prover/pull/8) |
| Medium | The RSA padding check was skipped for keys of 680 bits or less | Accept a signature with no PKCS#1 header from such a key. Keys that small can be factored anyway | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Low | Four cases where RSA and ECDSA accepted inputs Rust rejects: even moduli, signatures padded beyond 512 bytes, over-long hashes, and rare valid ECDSA signatures that Rust rejects on purpose | Make the two implementations disagree on a proof. None is a forgery | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Low | A recursive modular inverse turned valid proofs into "invalid" when called from a deep call stack | Nothing malicious: a correct payment would fail | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Low | Every module fell back to importing top-level modules named `rsa`, `crypto`, `ec`… | If a relative import ever failed, load whatever module of that name is installed | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Low | Errors returned exception text built from the input | Put input-controlled text into the caller's logs or UI | [#5](https://github.com/alvroble/pydnssec-prover/pull/5) |

The rollover fix follows [dnssec-prover 0.6.11](https://github.com/TheBlueMatt/dnssec-prover/releases/tag/v0.6.11), released five days earlier. The port now tracks that version.

## What holds

{{< stats >}}
Wycheproof vectors marked invalid that are accepted | 0
Root trust anchors, identical to IANA's | 2 / 2
Signature checks per proof, at most | 20
Seconds to reject 10 MB of hostile input | < 1
{{< /stats >}}

- **The trust root is right.** The two root keys are IANA's KSK-2017 (tag 20326) and KSK-2024 (tag 38696), with SHA-256 digests, the same as in the Rust code.
- **No downgrade.** A SHA-1 DS record is only used when the zone publishes no SHA-256 or SHA-384 one, as in Rust.
- **Cost is bounded.** At most 20 signature checks per proof (KeyTrap protection), NSEC3 limited to 2,500 iterations, name parsing limited to 255 bytes and 255 compression jumps. Time grows linearly with the input: under 0.1 s per MB of hostile records.
- **Constant time isn't needed.** Every input to the signature checks is public.
- **Supply chain.** No runtime dependencies. CI pins every GitHub Action by commit, builds the Rust oracle with `--locked` and a pinned toolchain, and runs with read-only permissions.

## What callers must do

1. **Check the time.** The library doesn't read the clock, just like the Rust one. Before using any record, check that `valid_from ≤ now ≤ expires`. Otherwise an old, expired proof will be accepted.
2. **Cap the input size.** The cost is linear, but it has no limit. A BIP 353 proof is a few KB, so rejecting anything above, say, 64 KB is safe.
3. **Apply BIP 353's own rules.** The library checks DNSSEC, not BIP 353. For example, two `bitcoin:` TXT records are a valid DNSSEC answer, and rejecting them is up to the wallet.

## Limits of this audit

- **The reference is trusted.** Matching Rust means sharing its bugs, if it has any.
- **Ed25519 (algorithm 15) isn't supported** by either implementation: such zones give `unsupported_algorithm`.
- **Random and mutated inputs find edge cases, not everything.** The differential tests cover what the corpus reaches: RSA and ECDSA zones, NSEC and NSEC3, wildcards, CNAME and DNAME.
- **Still to do before 1.0:** remove the "work in progress" notice, choose the version, and publish to PyPI with trusted publishing.

## Reproducing

```sh
git clone https://github.com/alvroble/pydnssec-prover && cd pydnssec-prover
pip install -e ".[test]"
pytest tests/
pytest difftest/
python3 difftest/run.py
```

`pytest tests/` runs the unit tests, Wycheproof included. `pytest difftest/` builds the Rust oracle, which needs `cargo`, and compares. `difftest/run.py` prints one line per proof: 38 MATCH, 0 DIVERGE.

**Sources:** [pydnssec-prover](https://github.com/alvroble/pydnssec-prover) · [dnssec-prover](https://github.com/TheBlueMatt/dnssec-prover) · [RFC 9102](https://www.rfc-editor.org/rfc/rfc9102) · [BIP 353](https://github.com/bitcoin/bips/blob/master/bip-0353.mediawiki) · [IANA root anchors](https://data.iana.org/root-anchors/root-anchors.xml) · [Project Wycheproof](https://github.com/C2SP/wycheproof)
