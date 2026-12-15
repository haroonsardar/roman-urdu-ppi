# Key results (labeler = hf_llm_qwen253b_debiased)

### RUHSOLD (offensive)
- True prevalence θ* = 0.464; AI-only estimate = 0.861 (bias +0.397); AI accuracy = 0.571, macro-F1 = 0.520.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.277; PPI++ width 0.262 (coverage 0.94); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.252, ≈60 effective human labels, saving 17%).
- n=100: classical width 0.195; PPI++ width 0.186 (coverage 0.93); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.182, ≈115 effective human labels, saving 13%).
- n=400: classical width 0.098; PPI++ width 0.093 (coverage 0.96); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.091, ≈463 effective human labels, saving 14%).
### Sentiment (negative)
- True prevalence θ* = 0.268; AI-only estimate = 0.665 (bias +0.397); AI accuracy = 0.542, macro-F1 = 0.540.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.244; PPI++ width 0.230 (coverage 0.92); narrowest valid method = **PPI** (width 0.264, ≈43 effective human labels, saving -16%).
- n=100: classical width 0.173; PPI++ width 0.164 (coverage 0.95); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.160, ≈117 effective human labels, saving 15%).
- n=400: classical width 0.087; PPI++ width 0.082 (coverage 0.94); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.081, ≈461 effective human labels, saving 13%).
