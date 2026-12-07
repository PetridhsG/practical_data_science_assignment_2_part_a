# Greek Website Crawl

**Practical Data Science – Assignment 2, Part A**  
MSc in Data Science, Athens University of Economics and Business  
Team members: Alexander Iatropoulos, Giannis Petridis

## Project overview

The goal is to find as many Greek websites as possible. A website is identified by its domain (`blog.news.gr` → `news.gr`) and is Greek when at least 50% of the words on its homepage are Greek.

We built a focused crawler: it checks each domain's homepage with the Greek rule and follows links only from Greek pages. It starts from a hand-picked list, the external links of Greek Wikipedia, Wikidata, and Common Crawl's `.gr`/`.cy` domains.

## Methodology

- Focused, parallel crawling: one worker per domain, at most 1 request per second per domain.
- robots.txt read before every homepage (with fixes for two pitfalls of Python's parser).
- Domain normalisation with `tldextract`; each domain counted once.
- Greek check: visible text only, words = runs of letters, Greek letters in U+0370–03FF and U+1F00–1FFF.
- Encoding handling for Greek pages (header, `<meta charset>`, guess from the bytes).
- Random sample with a fixed seed, checked live.

## Final results

| Metric | Value |
|---|---:|
| Domains checked | 558,822 |
| Greek domains (N) | 142,582 |
| Random seed | 2026 |
| Sample size (n) | 400 |
| Passed (k) | 400 |
| k ÷ n | 1.000 |
| Projected (P) | 142,582 |
| **Score** | **142,582** |

## Repository contents

- `greek_crawl.ipynb`: the notebook (crawler, Greek check, sampling, score, figures).
- `domains.txt`: the final list, one Greek domain per line.
- `sample.csv`: the 400 sampled domains, with today's homepage text and the text the crawler saw.
- `data/seeds.txt`: the 469,855 seed domains.
- `data/crawl_log.csv`: every checked domain with its status, Greek share and time.
- `figures/`: the figures of the report.

## How to run

```bash
pip install requests beautifulsoup4 lxml tldextract pandas matplotlib
```

Open `greek_crawl.ipynb` and run all cells. With `RUN_CRAWL = False` (the default) nothing is crawled: the notebook reads the saved seeds, crawl log and sample, and reproduces N, k, P, the score and the figures in a few seconds. Set `RUN_CRAWL = True` only to crawl again (several hours).

## Notes

- The homepage texts of all checked domains (~4 GB) and the full crawl records with links are not included because of their size; the texts of the sampled domains are in `sample.csv`.
