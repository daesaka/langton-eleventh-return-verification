# Eleventh return and central localization: reproducibility materials
T. daesaka. These files accompany the Hexagon paper on the eleventh positive return of the all-white ant on hyperbolic square tilings. This is a finite-depth computer-assisted certificate, not a formal proof-assistant formalization.

Download all three files, verify their SHA-256 sums, and reconstruct the baseline in a fresh directory:
```sh
sha256sum -c SHA256SUMS
unzip r11_verification_core.zip -d verification
cat p10.zip.part1 p10.zip.part2 > verification/evidence/p10.zip
cd verification
sha256sum -c EVIDENCE_SHA256SUMS
python prepare_evidence.py replay
```
Follow verification/README.md for scope, dependencies and full replay commands. The two baseline parts reconstruct the exact unchanged P10 evidence archive. The six proof checkpoints preserve original historical records; incomplete intermediate records are not treated as completed proofs. No new unbounded-depth claim is made.
