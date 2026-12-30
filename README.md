# Eleventh return and central localization: reproducibility materials

T. daesaka. These files accompany the Hexagon preprint on the eleventh positive return of the all-white ant on hyperbolic square tilings. This is a finite-depth computer-assisted certificate, not a formal proof-assistant formalization.

## Reproduce

Download the ZIPs in this repository and verify them with the provided SHA-256 manifest:

```sh
sha256sum -c SHA256SUMS
unzip r11_verification_core.zip -d verification
unzip p10_baseline_bridge.zip -d verification
```

Download both verification archives from the preceding paper's public repository, [langton-tenth-return-verification](https://github.com/daesaka/langton-tenth-return-verification), accompanying [hexagon:2612.09863v1](https://hexagonmath.org/2612.09863v1). Keep them together in a directory `prior` beside `verification`:

- [verification-part1-core.zip](https://github.com/daesaka/langton-tenth-return-verification/blob/main/verification-part1-core.zip)
- [verification-part2-root-replay.zip](https://github.com/daesaka/langton-tenth-return-verification/blob/main/verification-part2-root-replay.zip)

Run:

```sh
cd verification
python assemble_p10_baseline.py --prior-dir ../prior
```

The bridge checks both public P10 archive hashes, verifies the five unchanged R11 checkpoint archives, and reconstructs all 3,605 byte-identical J-tree computational files for the P10 baseline. Of these, 3,604 were identical in the previous public archives; the exact historical version of J5/audit.py is supplied in the bridge. It then runs the original dependency assembler. Because the earlier manuscript PDF, TeX, README and old manifest are not computational dependencies, they are not redistributed; the reconstructed P10 ZIP's wrapper hash differs from the original, whose SHA-256 remains recorded in the core's historical manifest. See BASELINE_BRIDGE.md for the verification procedure; use the bridge instead of the historical P10 archive-level instructions in the core README.

Follow verification/README.md for scope, dependencies and full replay commands after assembly. The five R11 proof checkpoints preserve original historical records; incomplete intermediate records are not treated as completed proofs. No new unbounded-depth claim is made.
