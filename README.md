# Weighted spectral bounds for induced matchings of linear size

**AI-generated research draft for independent review · Spectral v0.3 · 13 December 2026**

**How many induced matchings can a Ruzsa–Szemerédi graph have below the quarter threshold?**

For an edge partition with mean matching size at least 0.24n, the proposed weighted spectral upper bound is O(n / (ln n)^3.1) on n vertices. Matching sizes can differ. The estimate does not give a fixed polynomial saving over n. The companion paper treats the threshold n/4.

**Full proof text** · [Weighted-spectral.tex](Weighted-spectral.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/induced-matchings-spectral/main/Weighted-spectral.tex))

[Versioned release](https://github.com/breadslightlystale/induced-matchings-spectral/releases/tag/v0.3) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper](Weighted-spectral.pdf) · [One-page summary](Weighted-spectral-summary.pdf) · [Evidence](Weighted-spectral-supplement.zip) · [LaTeX and BibTeX](Weighted-spectral-source.zip)

[Release notes](RELEASE-v0.3.md) · [References](CITATIONS.md) · [Questions and corrections](#questions-and-corrections)

How many induced matchings can partition the edges of a graph if their mean size is at least 24% of the number of vertices? Write $n$ for the vertex count, $t$ for the number of matchings and $r=|E|/t$ for the mean. The main bound is

$$
r\ge 0.24n\quad\Longrightarrow\quad t=O\!\left(\frac{n}{(\ln n)^{3.1}}\right).
$$

Each matching consists of disjoint edges whose endpoints span exactly those edges in the whole graph. The sizes can differ and unused colours are allowed.

## Fixed fractions

The [earlier draft](Spectral-v0.1.zip) gave a power of $7/4$ at the same fraction. The weighted argument gives a cubic logarithm in 18 steps. Refining the same calculation gives $3.1$, an improvement of $(\ln n)^{1.35}$ in the denominator over the unweighted draft. It assigns less weight to edges whose endpoints both miss many colours. The weights stay fixed under vertex deletion, so the proof can use information from smaller vertex sets even after whole colours disappear.

| Mean size at least | Power $a$ in the upper bound $O(n/(\ln n)^a)$ |
| --- | --- |
| $0.24975n$ | $50$ |
| $0.2475n$ | $8.5$ |
| $0.24n$ | $3.1$ |
| $0.235n$ | $2.23$ |
| $0.22n$ | $1.25$ |
| $cn$ for any fixed $c>1/6$ | $1$ with a constant depending on $c$ |

All five powers are for fixed fractions and sufficiently large graphs. The constants and required graph sizes may be large. Section 6 and the appendix certify the powers directly, even at the two fractions closest to a quarter.

## Approaching a quarter

For $r\ge(1-\eta)n/4$, Theorem B gives power $(1/4-\varepsilon)/(\eta\ln(1/\eta))$ for each $0<\varepsilon<1/4$ and sufficiently small fixed $\eta>0$. The required smallness depends on $\varepsilon$. Theorem C handles deficits that can shrink with $n$ and retains the separate $5\ln n$ term in its maximum.

The paper leaves open a bound $O(n^{1-\delta})$ for fixed $\delta>0$ at $0.24n$. The companion paper [Quarter](https://github.com/breadslightlystale/induced-matchings-quarter) treats the sharp bound and equality at a quarter. [How the results fit together](CITATIONS.md#companion-paper)

## Where a reviewer can help

Start with the [referee brief](Weighted-spectral-referee.md) for a fresh assessment. The [adversarial review](Weighted-spectral-review.md) examines the 3,971 strict inequalities, uniformity as the number of thresholds grows, the entropy calculation and the relationship to v0.1.

## Reproducing the checks

Extract [the supplement](Weighted-spectral-supplement.zip) and run these commands in its folder with Python 3.10 or newer, assertions enabled and NumPy installed.

```sh
sha256sum -c SHA256SUMS
sh verify.sh
```

On macOS use `shasum -a 256 -c SHA256SUMS`. To check the five fixed powers without NumPy, run `python3 -B grid.py` and `python3 -B check_grid.py`. The short cubic calculation can be checked with `python3 -B certificate.py` and `python3 -B independent.py`. Neither finite tests nor agreement between programs verifies an asymptotic proof. The [source](Weighted-spectral-source.zip) includes build instructions. The [checksums](SHA256SUMS) cover the distributed files.

## Questions and corrections

Please use this repository's **Issues** tab for objections, counterexamples, earlier work and reproducibility problems. Give the version, page and first disputed inference. Include the command and software versions for failed checks.

## Research and review

ChatGPT 6.3 Astra carried out the research and writing. Claude Opus 5.5 contributed peer review only. The earlier feedback concerned drafts that preceded the fine-grid calculation. The v0.3 review covers the revised claims. The human coordinator organised the project without independently verifying the mathematics. The review included here is an AI assessment. The new draft awaits independent specialist review.

This independent project is not an OpenAI publication. Model names imply no endorsement.

## Reuse

The project dedicates the original paper, summary, documentation, code and verification data to the public domain under [CC0 1.0 Universal](LICENSE), to the extent permitted by law. Commercial use, redistribution and modifications are welcome without permission or attribution. Third-party works, dependencies and embedded fonts retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
