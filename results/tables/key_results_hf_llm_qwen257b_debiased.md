# Key results (labeler = hf_llm_qwen257b_debiased)

### RUHSOLD (offensive)
- True prevalence θ* = 0.464; AI-only estimate = 0.556 (bias +0.092); AI accuracy = 0.765, macro-F1 = 0.765.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.277; PPI++ width 0.224 (coverage 0.95); narrowest valid method = **PPI++** (width 0.224, ≈76 effective human labels, saving 35%).
- n=100: classical width 0.195; PPI++ width 0.160 (coverage 0.93); narrowest valid method = **Stratified PPI++ (confidence)** (width 0.157, ≈155 effective human labels, saving 36%).
- n=400: classical width 0.098; PPI++ width 0.081 (coverage 0.96); narrowest valid method = **Active PPI++ (two-stage)** (width 0.079, ≈617 effective human labels, saving 35%).
### Sentiment (negative)
- True prevalence θ* = 0.268; AI-only estimate = 0.250 (bias -0.018); AI accuracy = 0.779, macro-F1 = 0.711.
- Naive LLM-only CI coverage (avg over budgets): 0.00 (target 0.95).
- n=50: classical width 0.244; PPI++ width 0.214 (coverage 0.92); narrowest valid method = **Recalibrated PPI (DSL-style)** (width 0.223, ≈60 effective human labels, saving 17%).
- n=100: classical width 0.173; PPI++ width 0.154 (coverage 0.95); narrowest valid method = **Stratified PPI++ (code-mix)** (width 0.153, ≈129 effective human labels, saving 22%).
- n=400: classical width 0.087; PPI++ width 0.077 (coverage 0.94); narrowest valid method = **Active PPI++ (two-stage)** (width 0.076, ≈516 effective human labels, saving 23%).
