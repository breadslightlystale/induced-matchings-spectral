# References and comparison

**Weighted Spectral v0.3 · 13 December 2026**

## Published comparison

Jacob Fox, Hao Huang and Benny Sudakov, [On graphs decomposable into induced matchings of linear sizes](https://people.math.ethz.ch/~sudakovb/linear-induced-matchings.pdf), *Bulletin of the London Mathematical Society* 49 (2017), 45–57. [Journal DOI](https://doi.org/10.1112/blms.12005) · [Preprint](https://arxiv.org/abs/1512.07852).

| Earlier result | Use in this paper |
| --- | --- |
| Theorem 1.4 and the remark after its proof | The equal-size estimate is $O(n/\log n)$ between $1/5$ and $1/4$. The remark discusses the extension above $1/6$ under near regularity. Section 10 adapts the pivot method with weights from an eigenvector. |
| Theorem 1.5 | Sufficiently close to a quarter, the previous denominator gains a factor $2^{\Omega(\log^* n)}$ multiplying $\log n$. Theorem B gives powers depending explicitly on a sufficiently small fixed deficit. |
| Section 5, third question | The gap for linear matching sizes motivates this work. The results improve the upper bound without closing the gap. |

## Companion paper

*Induced matchings at and near a quarter* (Quarter v0.1), Sections 11–13, develops the entropy method used in Theorem C. Sections 11–14 of the [current paper](Weighted-spectral.pdf) give the needed argument in full. Theorems A and B do not use it.

## Earlier draft

[Spectral bounds for induced matchings of linear size](Spectral-v0.1.zip) (Spectral v0.1) developed the unweighted method. The [review](Weighted-spectral-review.md#comparison-with-v01) shows how the present bounds recover its fixed-power statements. The weighted and unweighted drafts belong to one research line. The intermediate weighted draft was circulated for review. This release incorporates the revised argument and all reproducibility files.

## Limits of the search

Searches covered linear-size induced matchings, ordinary and ordered Ruzsa–Szemerédi graphs, spectral estimates and the cited results. The [ordered problem](https://arxiv.org/abs/2404.06069) allows other edges between endpoints outside the relevant part of the order. Its bounds cannot automatically be transferred in both directions. I found no matching earlier statement for the full weighted estimates. This targeted search cannot establish priority.
