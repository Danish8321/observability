Status: done 2026-12-12 (check.sh, test-fast.sh 368/368, contract.sh 189/189 + otelcol validate, e2e-stack.sh)
Priority: medium

# The card-number pattern redacts zero span IDs and millisecond timestamps

Found 2026-11-20 running circle on preview.4 (issue 01, friction 4 note).
The ADR-0043 value pattern treats any 13–19 digit run as a card number, so
circle's Serilog `ParentId` on a root span, `0000000000000000`, reaches Loki as
`[redacted]`. The same rule redacts every epoch-millisecond timestamp
(`1732075378000`, 13 digits), which `docs/allowlist.md` records as an accepted
cost. ADR-0043 says false positives are corrected when the patterns are
reviewed, and this ticket is that correction.

## Fix

The card alternative's first digit becomes `[2-9]`. Card numbers do not start
with 0, and only UATP airline cards start with 1. Excluding 0 and 1 lets zero
IDs through, along with epoch-ms until 2033-05-18 and epoch-µs/ns, which also
start with 1. `[2-6]`, the main card schemes, was rejected because it would let
national schemes with 7-, 8- or 9-prefixed BINs through unredacted.

## Known limits, accepted

- UATP card numbers (leading 1) now pass unredacted.
- A compact datetime starting with 2, such as `20261119100000`
  (yyyyMMddHHmmss), is still redacted. This is the next false positive someone
  will hit.
- From 2033-05-18, epoch-ms values start with 2 and are redacted again.
- A purely numeric span ID starting 2–9 is still redacted (rare; hex IDs
  contain letters).

## Done when

- `CollectorAllowlistContractTests` holds `0000000000000000` and
  `1732075378000` as ordinary values, and holds cards starting 2, 5, 6 and 9 as
  redacted.
- `e2e-stack.sh` sends both values through the collector, and they reach Loki
  unchanged.
- `docs/allowlist.md` describes the new boundary.
