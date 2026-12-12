# Referee brief · Weighted spectral bounds for induced matchings of linear size

**Spectral v0.3 · 13 December 2026**

Start with the [manuscript](Weighted-spectral.pdf). Try to refute A, B and C separately. Please give the earliest invalid inference, a counterexample if possible, and which claims still follow. Report earlier results with matching hypotheses separately from proof issues.

1. **Pages 2–4.** Allow unused colours, irregular degrees and several components with the same norm. In a restriction, can the upper bound on the row sum of the squared class matrix fail when most incident edges are external? Derive the net size in (7), including the case of rank zero. Check which constants can depend on the threshold.
2. **Pages 5–7 and 17.** Try columns with disjoint supports and zero entries. Track the factor of two when estimating the sampled bilinear form and the conversion to squared Frobenius norm. Does discarding the zero suffix in (11) lose any required exponent? Check each printed floor using the [supplement](Weighted-spectral-supplement.zip). On page 17, try to interchange the loss and denominator endpoints or claim equality in (11). Check the strict inequality at $v=9.375$ and the small gap between $499$ and $499.0005$. Does one fixed weight suffice for all earlier thresholds?
3. **Pages 8–10.** Take the number of thresholds to infinity. Test the first and last stages of (14) and the total rounding cost. Try a sequence where $2\eta\ln t$ grows very slowly. Does one choice of cutoff suffice for all steps in (13)?
4. **Page 11.** For a graph with isolates and highly unequal degrees, check the first successful sampled neighbour and the weighting by the Perron vector. Distinguish the union of neighbourhoods for a colour class from the set of sampled vertices.
5. **Pages 12–14.** Test the orientation of the edge after conditioning. Re-derive (20) for a tail of different degrees with $g=k+1$ allowed. Verify both list lengths in (21), including the change of graph when retaining the largest colours. Check the new ten-term bound at $0.90$ and the passage to $0.18$.
6. **Page 15.** Try $\ln t=o(\ln n)$ and deficits with $\ln(1/\eta)\sim\ln\ln n$. Can (1) be applied where it is used? Does the simultaneous quantifier in (17) follow? Page 16 describes the limits of the method.

Use GitHub Issues to report the version, page and first disputed step.
