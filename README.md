# What 34,434 Claude Code requests actually cost

**Readable version: <https://alexenabled.github.io/claude-code-token-costs/>**

Claude Code writes a transcript of every session to `~/.claude/projects`. Those transcripts
contain the API's own per-request usage accounting — and, in recent versions, the exact *shape* of
each request, including every tool schema sent with it.

That is enough to answer a question I had not seen answered with data: **not "how do I cut my
token bill", but "where does it actually go?"**

What follows is one developer's eleven days — 1,318 sessions, 34,434 requests, 4.70 billion input
tokens. Every token count here is exact, straight from the API's own accounting. Dollar figures
are estimates from list prices and are labelled as such.

---

## Every broken test suite scored a perfect 1.000

Do the tests a coding agent writes actually catch bugs? 599 validated mutants, 32 runs.

- Every arm reached **100% statement and decision coverage**, while mutation scores ran 0.96 to 1.00. Coverage could not tell any of them apart.
- Three suites did not pass against the unmodified module — all three from the one arm that cannot run what it writes. **Each scored 1.000**, because a suite that fails everywhere kills every mutant.
- Mutation-guided iteration reached 1.000 every time, for about eight times the first round's cost.
- A careful hand-written suite killed **276 of 282 (97.9%)** mutants a hand-picked edge case can detect, and **1 of 8 (12.5%)** that only a random draw can — so any mutation score built on unvalidated mutants is optimistic.

Write-up: <https://alexenabled.github.io/claude-code-token-costs/test-strength.html> · Harness: [Test Strength, €49](https://appenable.gumroad.com/l/ymouwf)

## The finding that changed my mind

I started out expecting to find waste and cut it. I found the waste. Then I found out it was worth
about a twentieth of what the standard arithmetic says.

**59 tool schemas were sent on request after request and never once invoked**, costing 30.67M
tokens. That is the number a "cut your AI bill" post would quote. Multiply by the input rate and
you get a headline: *$117 of pure waste.*

It isn't $117. It's about **$7.43**.

```
    priced as cache reads   $7.43   <- realistic
    priced as fresh input   $117    <- what the naive figure implies
```

Tool schemas sit at the very front of the prompt. That makes them the single most *cached* thing
in it — and on this data **97.0% of input tokens were served from cache**, billed at roughly a
twentieth of the input rate. The tokens you would "save" by deleting a tool are the cheapest
tokens you have.

The standard method — count removable tokens, multiply by the input price — overstates the saving
here by about **16x**. The trim is still worth doing. It is not the transformation it looks like.

---

## Where the money actually went

| model | requests | input (incl. cache) | output | est. cost |
|---|---|---|---|---|
| Opus 5.5 | 16,202 | 3.17B | 12.07M | $1,362 |
| Opus 5 | 4,333 | 962.40M | 4.90M | $778 |
| Haiku 5.5 | 8,832 | 385.99M | 13.76M | $18.15 |
| Sonnet 5.5 | 4,634 | 177.69M | 2.63M | $90.46 |
| **total** | **34,434** | **4.70B** | **33.37M** | **~$2,249** |

Haiku did 8,832 requests — 26% of all traffic — for **0.8% of the cost**. That ratio is the single
biggest lever on this list, and it has nothing to do with trimming tool schemas.

### Cache

```
served from cache          4.56B    97.0%
written to cache         138.72M     3.0%
    of which 1h TTL      120.27M   (billed at 2x input)
    of which 5m TTL       18.45M   (billed at 1.25x input)
never cached              71.04k
```

97% is healthy, and it is also the reason the waste number above collapses. Note the split: most
cache writes were at the 1-hour TTL, which bills at **2x** input, not 1.25x. Cache writes are not
free, and a prompt prefix that keeps getting invalidated pays that premium every time.

### Fixed overhead

```
Across 17,214 requests, before a single word of conversation:

  system prompt          43.28M tokens   (2.51k per request)
  tool schemas          211.96M tokens   (12.31k per request)
  fixed overhead        255.24M tokens
```

**~14.8k tokens of fixed prefix on every single request**, five-sixths of it tool schemas. As a
share of all billed input that is only 5%, because conversations grow much larger than their
prefix — but it is the part you pay on request one and on request ten thousand.

### Thinking

**15.98M thinking tokens — 47.9% of all output.** Billed as output. On a long Opus session this is
a bigger line item than anything in the schema table, and `effort` is the lever.

---

## The specific tools

| tool | per request | requests carried | total | actually called |
|---|---|---|---|---|
| Artifact | 7.56k | 3,841 | 29.03M | 161 |
| ScheduleWakeup | 1.32k | 15,937 | 20.97M | **2** |
| Agent | 1.17k | 17,119 | 20.10M | 119 |
| Bash | 1.10k | 17,120 | 18.80M | 24,921 |
| ReportFindings | 682 | 16,409 | 11.19M | **0** |
| Read | 543 | 17,120 | 9.30M | 339 |
| ListAgents | 560 | 16,409 | 9.19M | **1** |

`Bash` is what a well-earned schema looks like: 18.80M tokens, 24,921 calls. `ScheduleWakeup` cost
more than `Bash` and was called twice.

Rolled up by MCP server, which is the unit you actually toggle:

| server | tools | tokens | calls |
|---|---|---|---|
| claude-artifacts | 8 | 11.80M | 7 |
| Gmail | 19 | 11.12M | 106 |
| Claude Docs | 5 | 1.31M | **0** |
| Gumroad | 32 | 884.52k | 298 |
| Google Calendar | 2 | 552.30k | **0** |
| Google Drive | 2 | 548.09k | **0** |

Three servers carried on every request for eleven days and never called once. Gumroad is the
counter-example worth noticing: **32 tools for 884k tokens** — one thirteenth the cost of Gmail's 19,
and the most-used server on the list (298 calls). Tool *count* is a bad proxy for cost; schema *size* is the thing.

---

## Measure your own

The transcripts are JSONL. Two record types carry everything above:

- `assistant` records hold `message.usage` — `input_tokens`, `output_tokens`,
  `cache_read_input_tokens`, `cache_creation_input_tokens`, and `cache_creation` split into
  `ephemeral_5m_input_tokens` / `ephemeral_1h_input_tokens`. Also
  `output_tokens_details.thinking_tokens`.
- `api-request-shape` records hold the full `system` array and `tools` array for a request shape,
  keyed by `shapeHash`; `api-request` records reference that hash.

So you can attribute cost to individual tool schemas without instrumenting anything. Here is the
whole idea in twenty lines:

```python
import json, glob, os, collections

usage = collections.Counter()
calls = collections.Counter()

for path in glob.glob(os.path.expanduser("~/.claude/projects/**/*.jsonl"), recursive=True):
    for line in open(path, encoding="utf-8", errors="replace"):
        try:
            d = json.loads(line)
        except ValueError:
            continue
        msg = d.get("message") or {}
        u = msg.get("usage") or {}
        for k in ("input_tokens", "output_tokens",
                  "cache_read_input_tokens", "cache_creation_input_tokens"):
            usage[k] += u.get(k) or 0
        for block in msg.get("content") or []:
            if isinstance(block, dict) and block.get("type") == "tool_use":
                calls[block["name"]] += 1

print(usage)
print(calls.most_common(20))
```

That gets you totals and call counts. Attributing *schema* cost needs the `api-request-shape`
join, and pricing it honestly needs the cache split — which is the part everyone skips, and the
part that produced the 16x correction above.

### Two caveats worth stating

- The split of the prompt into system prompt versus individual schemas is an **estimate** from
  serialized size. The API reports one total per request, not a breakdown. Do not let anyone
  (including me) present that split as measured.
- Resist the temptation to "calibrate" a chars-per-token ratio by dividing your billed cache
  tokens by your prefix size. Those totals cover the whole conversation, not just the prefix, so
  the ratio is arithmetic dressed up as a measurement. Use `count_tokens` if you need it exact.

---

## Also measured

**[Your headless Claude Code evals are probably not reading CLAUDE.md](https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html)** — `claude -p` does not load the project `CLAUDE.md`. The same rule was followed 3/3 when passed with `--append-system-prompt` and 0/3 sitting in `CLAUDE.md`, because it was never in context. If you built your own harness to measure rule compliance, it may be measuring a prompt that never contained your rules.

---

## The tool

I packaged this as **token-xray** — one Python file, no dependencies, 26 tests. It reads local
transcripts, sends nothing anywhere, needs no API key, and prints every section above against your
own data, including the honest-versus-naive bracket.

**<https://appenable.gumroad.com/l/token-xray>** — $39.

It is paid, which I would rather say plainly than bury. Everything needed to reproduce the method
is above, and the twenty lines will get most people most of the way.

---

*Numbers from one developer's usage, 2026-11-24 to 2026-12-05. Token counts exact; dollars
estimated from list prices. Project and session names omitted.*

---

## Also measured: which Claude Code token fixes actually save money

**[Full write-up with the method and the limits](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html)**

Fifteen configurations, changed one at a time, measured with the CLI's own per-request accounting
(`claude -p --output-format json`). Run in an empty directory with a trivial prompt, so almost the
whole request is prefix and a change in the number is a change in the prefix. 30 trials, **every
configuration reproduced to the exact token**, $0.18 of total measurement spend, Claude Code
2.1.337.

`prefix = input_tokens + cache_creation_input_tokens + cache_read_input_tokens` — the whole prompt
the request carried. It does not move with cache state, so it is the figure to compare.

| configuration | prefix | vs baseline | $/10k warm |
|---|---|---|---|
| `--tools ""` | 3,803 | **−16,418 (−81.2%)** | 0.40 |
| `--tools "Read,Grep"` | 6,171 | −14,050 (−69.5%) | 0.64 |
| `--tools` working set | 8,640 | −11,581 (−57.3%) | 0.89 |
| `--disallowedTools Bash` | 20,171 | −50 (−0.2%) | 2.04 |
| **baseline** (Haiku) | 20,221 | — | 2.04 |
| `--allowedTools ""` | 20,221 | **0 (0.0%)** | 2.04 |
| +10 MCP tools | 20,414 | +193 | 2.06 |
| +40 MCP tools | 20,993 | +772 | 2.12 |
| `--allowedTools "Read,Grep"` | 21,784 | **+1,563 (+7.7%)** | 2.20 |
| +40 MCP, `ENABLE_TOOL_SEARCH=off` | 51,150 | **+30,929 (+153%)** | 5.14 |

**`--allowedTools` does not remove a single token.** It governs permission, not payload. The
narrowing form *adds* 1,563.

**`--tools` is the flag that works** — and `--tools ""` is a trap. Given a real task (read a file,
return the matching line), it answered with the literal text `<invoke name="Read">` while the CLI
reported `is_error: false` and exit 0. A batch pipeline would write malformed strings into its
results with no signal. `--tools "Read,Grep"` answered correctly at −69.5%.

**40 MCP tools cost 772 tokens**, about 19 each rather than the ~250 a full schema serializes to.
The widely-quoted "50–70k of MCP overhead" reproduces exactly, but only with
`ENABLE_TOOL_SEARCH=off`. It was true before schema deferral became the default. Inverted: **do
not disable tool search** — it is worth more than every trim combined and it is already on.

**Model choice beat every trim by 23x.** Same prompt, warm cache: Haiku $2.04 per 10k requests,
Sonnet $19.91, Opus $39.81. The best prefix trim saved $1.64 per 10k; Opus → Haiku saved $37.77.
Across 14 days of ordinary usage on the same machine (35,894 requests), Opus took 60% of requests
and **95.4% of the cost** while Haiku did 25.5% for **0.8%**.

**Cold and warm differ by 11–20x** on the identical configuration seconds apart, so any benchmark
that runs each candidate once is reporting cache luck.

**Limits:** one machine, one CLI version, one day. The trivial-prompt design isolates the prefix
on purpose, so in a long session the conversation dominates and every percentage shrinks as a
share of the real bill — the ranking travels, the percentages are an upper bound. Two trials per
configuration, defensible only because the spread was exactly zero on all fifteen.

The report and the one-file harness that produced it, so you can run the matrix on your own MCP
servers and your own task, are at
[appenable.gumroad.com/l/token-savings-audit](https://appenable.gumroad.com/l/token-savings-audit)
(€39). Everything needed to reproduce the method is above.


## Also measured

Four write-ups, all free, all from runs that are recorded rather than recalled:

- [Where 34,434 real Claude Code requests' tokens actually went](https://alexenabled.github.io/claude-code-token-costs/) — the "wasted tokens" figure everyone quotes is about 16x too high.
- [Which token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html) — `--allowedTools ""` saves exactly zero; model choice beat every trim by 23x.
- [Your headless evals are probably not reading CLAUDE.md](https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html) — a rule obeyed 3/3 injected properly and 0/3 sitting in `CLAUDE.md`.
- [When Claude Code subagents actually pay for themselves](https://alexenabled.github.io/claude-code-token-costs/subagent-economics.html) — splitting the work costs 1.97x as much at 1,668 lines and is 4.3x cheaper at 10,328; on a sparse audit it takes precision from 1.000 to 0.714.

The tools behind them are at [appenable.gumroad.com](https://appenable.gumroad.com).
