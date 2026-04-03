# TurboQuant Calculator ⚡

Interactive calculator showing projected GPU memory savings, throughput gains, and cost reduction from KV cache compression (inspired by Google's TurboQuant paper).

## Features

- Input your model config: size, context length, batch size, GPU specs, cost
- Real-time calculation of memory reduction (up to 6x), throughput improvement (up to 8x), and monthly cost savings
- Visual before/after bar charts
- Explanation of how KV cache compression works
- Dark theme, mobile responsive

## Deploy to GitHub Pages

1. Push to GitHub
2. Settings → Pages → Deploy from branch
3. Done — it's a single `index.html`

## Math

Based on TurboQuant paper claims:
- **6x KV cache memory reduction** via 2-bit quantization (from FP16)
- **Up to 8x throughput** from serving larger batches with freed memory
- Cost savings scale linearly with throughput improvement
