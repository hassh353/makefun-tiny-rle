# Test results

Local Node v24.22.1 (target runtime: Node 22). Final `main.ts`: 182 bytes.

- Public examples, run one at a time via real `/input` -> `/output` (`node main.ts`, byte-exact `cmp` vs kit reference): ex1-brief OK, p1-runs OK, p2-big OK (~0.35 s, cap 5 s). Also OK with all three inputs present at once.
- Random cross-check vs an independent Python reference encoder: 206 strings (2 files x 100 random/run-heavy/long strings + 6 edges: single char, 10000 same char, 10000 alternating, 10000 cycling alphabet, 9999+1, mixed run lengths 9/10/99/100/1000) — all matched exactly.
- CRLF input variant of ex1-brief: output byte-exact vs reference. Input without trailing newline: correct output, no trailing newline added.
- Golf history: readable v1 (452 B) passed all public examples; a `with(require('fs'))` variant was rejected by Node's TypeScript type-stripping (`with` unsupported in .ts), and a `/^.+\s/` variant failed the CRLF case (`.` excludes `\r`), so both were reverted before the final 182-byte version above was re-tested end to end.
