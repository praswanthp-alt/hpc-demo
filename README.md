# HPC Research Hybrid Portal — Demo

An interactive demo of a hybrid research compute platform. Researchers submit jobs exactly as they do today. A policy layer decides whether each job runs on the on-prem HPC cluster or bursts to Google Cloud, moves the data safely, and brings the results back.

**Live demo:** https://praswanthp-alt.github.io/hpc-demo/

## Pages

| Page | Audience | What it shows |
|---|---|---|
| [`index.html`](index.html) | Leadership, researchers, IT & security, finance | The story: problem statement, approach, policy check logic, data strategy, the researcher journey, problem → outcome mapping, roadmap and decisions needed. An audience switcher changes the intent and key message. |
| [`digital-twin.html`](digital-twin.html) | Technical deep dive | A live simulation of on-prem + cloud bursting with the same job stream run with and without the platform, plus a request-flow policy explorer, data lifecycle with failure injection, pipeline benchmarks and architecture. |

## Run locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Styling loads Tailwind from a CDN, so an internet connection is needed.

## Disclaimer

Illustrative only. Pipeline speedups and costs are based on reference benchmarks; simulation inputs (arrival rates, load, transfer efficiency, pricing uplifts) are assumptions for demonstration, not quotes.
