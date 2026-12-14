# Suno v6.1 release-day evaluation plan

**2026-12-14 — proposed, not run.** Provider claims are indexed in the knowledge records; no controlled independent evidence yet. Neither an authorized credit budget nor an experimental result is implied by this plan.

## Interface gate

- Inspect the web UI model picker and supported MIDI/reference routes.
- On MCP, read account-usage allowed_models and the current create schema. Release-day discovery returned both new labels, but the exposed MIDI input contract still named only v6-wild. Do not infer compatibility from labels. If no common route supports the intended pair, mark that comparison blocked rather than change multiple variables. ChatGPT's connection is not proof of Omega connectivity.
- Ordinary generation is advertised at 10 credits for two tracks. No creation until operator approves a bounded budget. Keep Max Mode off unless expressly requested.

## Proposed musical tests

| Task | Fixed fixture | Measure |
| --- | --- | --- |
| MIDI conditioning | Original short melody with deliberate rests, repeated notes and octave changes; same MIDI bytes, text, and eligible route | Onset-aligned pitch and rhythm precision/recall, interval errors, rest violations, tempo and transposition separately |
| Production cues | Original two-voice lyric with distinct verse/chorus entries, one deliberate silence and clear handoff | Correct entry order, missed or extra events, handoff timing relative to section, unintended overlap or sung cues |
| Long-track consistency | Repeated original refrain, fixed requested duration, identical arrangement directions | Compare matched early and late passages for lyric errors, unplanned structural change and blinded quality ratings; normalize loudness for listening |
| Sparse arrangement and diversity | Original minimal instrumental with explicit instrument roles and phrase-level rests | Relative activity in intended gaps, unexpected layers, melodic contour diversity across takes; separately score constraint adherence |
| Stems | Same supported separation workflow applied to each generated mix | Inventory, alignment, listening for cross-source contamination and mix reconstruction residual; correlation alone does not establish isolation |

Pair normal v6/v6.1 and Wild v6-wild/v6.1-wild. Compare normal versus Wild separately at a fixed version if budget allows. Keep style, lyric, controls (including Variety, Weirdness, style influence), duration, references and interface fixed within a comparison. Capture requested and realized model labels and whether defaults were explicit or omitted. Randomize request order when practical and blind model labels for listening. Do not assume random seed control. Store exact original fixture and hashes, request metadata, output IDs, duration, rejection reasons, measurements and rater uncertainty; do not publish private audio or account identifiers.

A budget-limited pilot could use one task, two models, two requests per model (eight outputs, nominal 40 credits); siblings are clustered by request, not eight independent trials. This is an exploratory screening design, not sufficient for a reliable superiority claim. Scale and preregister outcomes only after approval. Never cherry-pick the best sibling. Compare score recoverability using the established Friendliness workflow but do not treat its editorial score as independent truth about the original prompt.

## Sources

- [Official release announcement](https://suno.com/blog/v6-1-and-v6-1-wild-crisper-vocals-more-control-and-bigger-exploration)
- [Official FAQ](https://help.suno.com/en/articles/15140993)
- [Official model page](https://suno.com/v6.1)
- [MIDI Create guide](https://help.suno.com/en/articles/14594177)
- [Official MCP overview](https://suno.com/mcp)

See record IDs in `knowledge/records` and preserve earlier v6 findings.
