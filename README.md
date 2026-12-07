# Daily calls: timestamped fingerprints

This repository is a public, tamper-evident log for a daily trading-call experiment (paper trading on India's MCX and NSE markets). Each weekday morning, before the 09:00 IST cutoff, the day's calls are made and fingerprinted. Only the fingerprint is published here. The calls stay private, but anyone shown them later can check that they existed, unchanged, at the time recorded below.

## What's here

- **`log.csv`**: one line per run. It gives when the run was made (IST), the session it is for, the SHA-256 fingerprint of the call file, and the times two timestamp authorities signed that fingerprint (UTC).
- **`proofs/`** holds two kinds of file:
  - Signed timestamps (`.tsr`, RFC 3161) from DigiCert and Sectigo. These fix the time to the second.
  - OpenTimestamps proofs (`.ots`). These anchor the fingerprint in the Bitcoin blockchain within a few hours, so they don't depend on trusting any one company.

Several runs can happen in one morning. The last one made before 09:00 IST is the call for that session. Every run is listed, not just the one that counts.

## Checking a call file you've been shown

Say you have been given `20261208-084512.txt`.

1. Run `sha256sum 20261208-084512.txt`. The result must equal that file's `sha256` in `log.csv`.
2. Run `openssl ts -verify -data 20261208-084512.txt -in proofs/20261208-084512.txt.digicert.tsr -CAfile <your CA bundle>`. It should print `Verification: OK`.
3. Run `openssl ts -reply -in proofs/20261208-084512.txt.digicert.tsr -text`. It shows the signed time.
4. Optionally, run `ots verify 20261208-084512.txt.ots` (the OpenTimestamps client), or drop both files on opentimestamps.org. This confirms the Bitcoin anchor.

The same checks work with the `.sectigo.tsr` file. Each call file ends with a random `nonce` line, so nobody can work out the calls from a fingerprint by trying every combination.
