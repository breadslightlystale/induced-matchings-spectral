# Spectral v0.3 · Weighted spectral bounds for induced matchings of linear size

**13 December 2026 · Research draft for independent review**

For an $n$-vertex graph partitioned into $t$ induced matchings of mean size at least $0.24n$, the new bound is $t=O(n/(\ln n)^{3.1})$. A shorter 18-step argument already gives the power 3. The additional calculation in the appendix certifies all five fixed powers in Section 6, including $8.5$ at $0.2475n$ and $50$ at $0.24975n$.

The proof retains the original colour data when the graph is restricted. Theorem B controls the induction as the deficit from a quarter decreases. Theorem C combines the spectral estimate with a self-contained entropy argument. A ten-term rational inequality strengthens the second line of (19) to $0.18$. The constant in (17) is unchanged. A power saving in $n$ at $0.24n$ remains open.

## Checking this version

The 17-page preprint includes the threshold list construction and interval bounds. The evidence archive supplies the list, a generator and a separate verifier. The verifier also tests an incorrect exponent at every step. The full suite adds graph, sampling and entropy diagnostics.

The README links to the paper, one-page summary, source, evidence, referee brief and adversarial review. The earlier unweighted v0.1 draft is archived for comparison. All v0.3 material is self-contained. No intermediate release is required.

ChatGPT 6.3 Astra carried out the research and writing. Claude Opus 5.5 contributed peer review only. The v0.3 checks are documented in the AI review. Independent specialist review and reports of earlier results are welcome through GitHub Issues.

Original material is offered under CC0 1.0 Universal. See LICENSE.
