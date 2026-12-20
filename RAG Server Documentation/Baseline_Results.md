# Retrieval baseline — Data_Ethics_and_Disability

Source pin: `0286f4de6aac49de54260b6ebf7888a1c075d3c3`. 3 selected sources, 94 chunks in 1 compressed JSONL shard(s); 2 soft-target oversize chunks retained intact, 3 sources lack YAML frontmatter. See manifest for source-by-source metadata gaps. All remain review-only.

V1 development measured top-five chunk-hit floor: 24/28. V2 uses separate mandatory evidence groups. V1 and v2 use the same questions, not independently sampled evaluations.

## Development

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 85.7% | 83.9% | 82.1% | 0.679 | 64.3% |
| fielded_lexical | 75.0% | 71.4% | 67.9% | 0.602 | 50.0% |
| lexical_fusion | 85.7% | 85.7% | 85.7% | 0.684 | 71.4% |

28 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

## Challenge

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 87.5% | 56.2% | 25.0% | 0.719 | 0.0% |
| fielded_lexical | 87.5% | 56.2% | 25.0% | 0.681 | 0.0% |
| lexical_fusion | 75.0% | 62.5% | 50.0% | 0.577 | 0.0% |

8 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

Observed floors are regression diagnostics, not targets or release criteria. The public challenge set is small. Complete evidence scores reflect initial, incomplete judgements; unjudged passages may be relevant. No model inference, answer generation, actual abstention, runtime permissions, conformance or participant outcomes evaluated. Run python eval_v2.py --json /tmp/rag-eval.json for full per-case rankings and slices.

Environment: Python 3.12.16 and PyYAML 6.0.3. Existing repository tests run independently; only synthetic fixtures and local preview/export checks, no real publication.
