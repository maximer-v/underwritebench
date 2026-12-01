# UnderwriteBench

A credit risk scoring benchmark and leaderboard comparing tabular foundation models, gradient boosting,
decision encoders, generative language models, simulated quantum classifiers and simulated spiking networks
under one protocol: 2,000 training clients, 1,000 validation clients for every choice, 4,500 frozen test clients,
three seeds per model.

Website: https://maximer-v.github.io/underwritebench/

Release v0.1 (December 2026): one task setting on the UCI Default of Credit Card Clients dataset (CC BY 4.0), 26 entries.

## Contents

| File | What it is |
|---|---|
| `index.html` | Leaderboard, walkthrough, result explorer and quality checklist |
| `deep-dive.html` | Data, prompt format, line-up, training recipes, scoring and releases |
| `explorer.json` | Per-client predictions shown in the result explorer |
| `leaderboard.csv` | The leaderboard as a table |
| `og-image.png`, `sitemap.xml` | Social preview image and sitemap |

## Citation

```bibtex
@misc{mancilla2026underwritebench,
  title        = {{UnderwriteBench}: A Credit Risk Scoring Benchmark for Language Models,
                  Decision Encoders, Tabular Foundation Models and Beyond},
  author       = {Mancilla Montero, Javier},
  year         = {2026},
  howpublished = {Project page},
  note         = {Personal project. Author affiliation: SquareOne Labs. Release v0.1}
}
```

A personal project by Javier Mancilla Montero, currently at SquareOne Labs; it is not a SquareOne Labs product.
Contact: [LinkedIn](https://www.linkedin.com/in/mancillamontero/)
