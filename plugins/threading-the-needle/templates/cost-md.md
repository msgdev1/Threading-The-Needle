# COST.md — Stream {{STREAM_ID}}

Append one row per completed wave. Do not delete prior rows.

| wave | model  | in_tokens | out_tokens | cost_usd |
|------|--------|-----------|------------|----------|

---

## How to fill in a row

**When:** Write this BEFORE setting `STATUS=done` at the end of each wave.

**in_tokens:** rough count of tokens you consumed this wave — brief length + all files you read.
Use file sizes as a proxy: 1 KB ≈ 250 tokens.

**out_tokens:** rough count of tokens you produced — all files you wrote this wave.
Use output file sizes: 1 KB ≈ 250 tokens.

**cost_usd:** multiply and add:
- Sonnet 4.6 input: $3.00 / 1M tokens → `(in_tokens / 1_000_000) * 3.00`
- Sonnet 4.6 output: $15.00 / 1M tokens → `(out_tokens / 1_000_000) * 15.00`
- `cost_usd = input_cost + output_cost`

**Example row:**
```
| 2    | sonnet  | 52000     | 14000      | $0.37    |
```

---

## Key principle

Approximate is fine. **Visible beats invisible.**

The manager cannot aggregate what it cannot see. An estimate that is off by 20% is infinitely better than nothing — a 2.6× cost undercount happened because nested spawn costs were never written anywhere. Write the row.
