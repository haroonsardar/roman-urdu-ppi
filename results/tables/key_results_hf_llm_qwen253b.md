# Key results (labeler = hf_llm_qwen253b)

### RUHSOLD (offensive)
- True prevalence θ* = 0.464; AI-only estimate = 0.916 (bias +0.452); AI accuracy = 0.534, macro-F1 = 0.455.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.277; PPI++ width 0.269 (coverage 0.94); narrowest valid method = **Stratified PPI++ (code-mix)** (width 0.266, ≈54 effective human labels, saving 8%).
- n=100: classical width 0.195; PPI++ width 0.190 (coverage 0.93); narrowest valid method = **Recalibrated PPI (DSL-style)** (width 0.190, ≈106 effective human labels, saving 6%).
- n=400: classical width 0.098; PPI++ width 0.095 (coverage 0.96); narrowest valid method = **Active PPI++ (two-stage)** (width 0.093, ≈438 effective human labels, saving 9%).
### Sentiment (negative)
- True prevalence θ* = 0.268; AI-only estimate = 0.605 (bias +0.337); AI accuracy = 0.595, macro-F1 = 0.588.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.244; PPI++ width 0.228 (coverage 0.93); narrowest valid method = **Recalibrated PPI (DSL-style)** (width 0.236, ≈54 effective human labels, saving 7%).
- n=100: classical width 0.173; PPI++ width 0.163 (coverage 0.96); narrowest valid method = **Stratified PPI++ (code-mix)** (width 0.162, ≈115 effective human labels, saving 13%).
- n=400: classical width 0.087; PPI++ width 0.082 (coverage 0.95); narrowest valid method = **Active PPI++ (two-stage)** (width 0.081, ≈460 effective human labels, saving 13%).
