# Adversarial review · Weighted spectral bounds for induced matchings of linear size

**Spectral v0.3 · 13 December 2026 · AI assessment**

I found no unresolved mathematical error in Theorems A, B or C. The principal risks were the change of measure on a restricted graph, accumulation of errors as the number of thresholds grows, and the two independent limits in Theorem C. I would release the [paper](Weighted-spectral.pdf) as a draft for specialist review. The argument has no formal proof certificate for its asymptotic steps. The [literature comparison](CITATIONS.md) is provisional.

**Scope.** I reviewed the weighted manuscript with the new powers and the revised proof of (19). The earlier external AI feedback concerned the draft with a cubic logarithm at $0.24n$. That feedback predates the new 3,971-step calculation. The numerical claims in this report come from the included v0.3 checks. No human specialist endorsement is claimed.

| Target of the attack | Outcome |
| --- | --- |
| Can a tiny rounding error invalidate a predecessor in (11)? | Two rational calculations support the five claimed powers. Every retained step has positive slack strictly above $10^{-6}$. |
| Can the graph at $0.24975n$ reach the last threshold? | Yes, asymptotically. The limit exceeds the threshold by only $0.0005$. A finite sufficient condition for this particular norm test is given below. |
| Can the induction accumulate constants as $\eta$ falls? | The additional contraction makes the errors summable. The cutoff in Theorem B is qualitative. |
| Does increasing the constant to $0.18$ change the conclusion of Theorem C? | It strengthens the case of few colours. The minimum in the other case still gives the same $\kappa$. |

## 1. A restriction can lose a whole colour

For an edge $xy$ the common colour is unique, so the missing fraction really is $(t+1-g_x-g_y)/t$. Averaging over oriented edges counts each $g_x$ with multiplicity $g_x$. The full-graph norm estimate in (3) follows by the constant-vector test, convexity and $2\beta\eta=1$.

Inside a principal matrix, replacement of the original degrees by internal ones would break the proof. The paper retains all original incidences. The ordered mass $z_xB_{xy}z_y/\rho$ sums to one even when the top eigenspace is multiple. Undoing the weight before applying Jensen gives $P^2\ge\rho^2 e^{2\beta D}/(4e\beta)$. In particular $e^u\ge eu$ gives $2P^2\ge\rho^2D$.

For any class of $c$ colours, each internal class neighbour of $y$ has internal class degree at most $c+1-H_y$. There are at most $H_y$ such neighbours. This proves the row bound using the original $H_y$ even for a class with no internal edges. Averaging the resulting inequality uses the common vector $z$ and convexity of the square.

In (8), $D\le2P^2/\rho^2\le 2P^2/v$ gives the lower bound $4P^2\tau/v\ge\tau/(e\beta)$. The radius consumes at most a quarter of that margin. With $K\le\sqrt t$, the other terms cost at most $2/t+4/\sqrt t$, uniformly negligible since $\beta\le\ln t$. This also excludes rank zero. The logarithmic cost of the net is bounded by a constant depending on $\tau$ times $\ln(2+\beta/v)$.

I also tested two disjoint stars with repeated eigenvalues and an isolate. Deleting the same leaves in both components makes some colours disappear. Recomputing the missing fractions inside the restriction changes their values even though the retained edges had zero ambient defect. The tests include Perron vectors on just one component and mixtures on both. The two consecutive column supports are disjoint in this bipartite example, and the isolate gives a zero column. All 24 matrices and 120 tested Perron vectors passed.

## 2. Sampling and the numerical powers

The two supports need not coincide. Their union contains at most $2\lfloor s/2\rfloor\le s$ coordinates. Restricting both vectors to this union gives the required bilinear bound. Independence ensures that the mean bilinear form is $y^TQx=\|y\|^2$. The exact coefficients after rearrangement are $1+1/m$ on the left and $b^2(1-1/m)$ on the first term on the right. The relaxed inequality follows in the stated direction. Symmetry and nonnegativity turn the two sums of squared column 1-norms into terms of size at most $N$ each. This gives $2t/m\le8t/s$.

In (11) the positive summands form an initial segment since $\ln(v/v_i)$ decreases. Strict slack allows one small fixed $\tau>0$ before taking $t$ large. The contrapositive of the preceding size bound applies at half its constant. Each geometric sum contributes at most a fixed multiple of $L^{-a_i}$, and the finitely many ceilings only change the multiplicative constant. Using the limiting value of the recurrence as an attained exponent would require more work.

The short calculation in the [supplement](Weighted-spectral-supplement.zip) uses the original rational series check and a separate integration check. The latter reads the typeset table, reduces each log argument to $[1,2]$ by powers of two, then integrates $1/x$ over 2,048 equal panels. Convexity gives the midpoint lower sum and trapezoid upper sum. Integer division rounds the panel values outwards. In a positive summand, increasing the loss and decreasing the denominator gives a lower bound. Reversing these choices gives an upper bound.

Both methods validate all 18 non-base rows. The integration intervals recover every four-decimal floor and put the smallest margin above 0.005112. The final value exceeds 3.034451. The thresholds in (3) have limiting values $11.52$, $0.94^2/0.12$ and $0.88^2/0.24$, strictly above $11.5$, $7$ and $3$ respectively. Each application holds its own weight fixed through all predecessor rows.

### The longer calculation and attempts to falsify it

The cubic result alone would not justify $3.1$. The new certificate begins at the same threshold $1.01$ and visits a different list with spacing $1/8$. A skipped threshold supplies no predecessor. Only the retained rows are needed for the proof. The threshold and admitted power in the file are integers divided by $200$ and $10^6$ respectively. Confusing either scale invalidates the application.

I checked the direction of rounding separately in the generator and verifier. A lower weight uses an upper bound on the loss and a lower bound on the positive denominator. Each coefficient multiplying that weight is positive. Integer flooring gives a lower bound and the extra subtraction forces strict slack. The generator can stop when its increasing upper endpoints force all remaining lower weights to vanish. The verifier visits all earlier rows.

The verifier encloses the loss directly with a one-sided series for $-\ln(1-u)$ and brackets the denominator with separate log intervals. It computes upper bounds as well as lower bounds, rounding contributions outwards. The smallest lower margin is $1.000041286\times10^{-6}$ at $v=9.375$. The largest upper margin is $1.999928511\times10^{-6}$ at $v=208.125$. With its predecessors fixed, increasing **any one** of the 3,971 exponents by $0.000003$ therefore exceeds the actual right side of (11). The same acceptance test rejected every such individual change. This falsifies those applications of (11), without showing that the larger powers are impossible by other arguments.

There is no appeal to a single cutoff on $\eta$ for these five examples. In each application fix $\beta=1/(2\eta)$ and use the finite induction afresh. All preceding thresholds refer to principal matrices at this same weight. Only the final step needs the full-graph norm estimate. The verifier checks the manuscript's second table against the file and derives every limiting value from the stated fraction.

| Mean fraction | Limit in (3) | Threshold | Certified power | Stated power |
| --- | ---: | ---: | ---: | ---: |
| 0.22 | 242/75 | 3 | 1.255111 | 1.25 |
| 0.235 | 2209/300 | 7 | 2.237628 | 2.23 |
| 0.24 | 288/25 | 11.5 | 3.115062 | 3.1 |
| 0.2475 | 9801/200 | 49 | 8.510111 | 8.5 |
| 0.24975 | 998001/2000 | 499 | 50.187485 | 50 |

The closest call is $\eta=0.001$. In (3) the lower bound is $499.0005\exp(-1000/t)$. The inequality $e^{-x}\ge1-x$ shows that $t\ge998001000$ suffices for this norm test alone. It does not give a usable cutoff for the complete theorem. The constants and minimum sizes from the other 3,971 steps can be much larger.

## 3. The uniform induction

For (12), the lower half of the sum is $O(v/\ln v)$ after splitting at $\sqrt v$. In the upper half use $\ln(v/i)\ge(v-i)/v$. The harmonic sum contributes at most $(c+o(1))v$. Multiplication by $\Gamma_\tau(v)$ leaves a limit superior at most $2c(1+\tau)<1$. This step supplies uniform slack once $v$ is sufficiently large. The error bound falls only as $O_{c,\tau}(1/\ln v)$. Theorem B provides no specific numerical cutoff on $\eta$. In particular, directly substituting $0.01$ or $0.001$ into its limiting formula would not prove the examples above.

Write $h=v-i$. The costliest failure mode would be a harmonic loss from summing $16v/h$ at every stage. Formula (14) forces the later contractions to contribute another factor $1/h$, including the empty product when $h=1$. The sum after rescaling is at most $16v\sum h^{-2}$. The extra unrounded steps cost at most $v\sum h^{-2}$ by $\ln(1+1/h)\le1/h$. The initial step and ceilings cost at most $v$ more. Multiplying this total by $\Gamma_\tau(v)=O_\tau(1/v)$ keeps its effect bounded.

The induction denominator obeys

$$
(\beta/v+v)\ln(2+\beta/v)\le\beta+2\beta.
$$

For the first term use $v\ge\ln(2+\beta)$, and for the second use $\beta/v\ge1$. Thus an extra factor $X^\sigma$ absorbs the single uniform constant. No constants are multiplied down the induction. The empty initial stage works directly from (9). At the full graph the loss $2\beta^2/t$ tends to zero, and the floor followed by subtraction of one leaves enough slack. Taking the limit for each fixed $c<1/2$ before taking the supremum avoids any need for uniformity as $c$ approaches $1/2$.

## 4. The separate one-sixth bound

The first sampled neighbour, conditional on a hit, is uniform among neighbours. The chance of a hit is at least $g_y/(g_y+n/k)$, including the trivial zero lower bound for isolates. Adding $n/k$ to every numerator costs at most $n/(kt)$ after summing against the squared Perron vector. The two oriented contributions on each edge then give the required arithmetic–geometric mean bound. Choosing $k=\lfloor(\log_2 t)/2\rfloor$ makes both sampling errors vanish. The strict inequality $6c>1$ is essential.

## 5. Conditioning, small deficits and the uniform cutoff

In (20), conditioning depends on the tail of the oriented edge. For each retained tail all neighbours are still equally likely. The exchange of positions $i$ and $g$ preserves the prefix. The colour and its endpoint determine the oriented edge, so the entropy of the pair is $\ln(n\mu p)$. The auxiliary bit is independent of the prefix and the selected vertex together, and is recoverable on seeing that vertex and the colour. The residual choice of the final neighbour is uniform on $g-k$ possibilities even if this number is one.

For $t\eta\to\infty$, (18) bounds the rejected probability by $O((1/t+\eta)/\sqrt\eta)=O(\sqrt\eta)$. Since $k/T\to0$, the error in replacing the harmonic sum by $i/T$ remains $o(1)$ after multiplication by $(1+t\eta)/p$. The mesh is $2\eta$, giving the factor $1/2$ in front of the integral. The series integrates absolutely term by term and gives $\pi^2/24$ after that factor.

For the second line of (19), retaining the largest colours does not decrease the mean. All degree quantities are recomputed. Now $t\eta\le0.90+o(1)$, so the discarded probability tends to zero at cutoff $T-T^{2/3}$. Fixing $\xi$ until after taking limits keeps the harmonic sum away from its singular endpoint. At this new exponent the four-term estimate would fail. The even ten-term Taylor sum bounds $\ln(1+x^{0.90})$ from below on $[0,1]$. Its integral is exactly $39895317201671/99652547966400>2/5$. This contradicts the upper limit $2/5$ and establishes the second line of (19) with $0.18$.

For (17), first take a sequence approaching the lower limit of $Z$. When $\ln t/\ln n\to0$, monotonicity of $\eta\ln(1/\eta)$ gives a lower limit of at least $0.18$. For a positive limit $d$, the inequality $\eta\ln n\ge0.18-o(1)$ gives $\eta t\to\infty$ since $t=n^{d+o(1)}$. The two lower bounds on the same subsequence are $\pi^2\theta/24$ and $(1-\theta)/4$. At $\theta=1$ only the entropy estimate is needed. Their maximum has minimum $1/(4+24/\pi^2)$, strictly between 0.155 and 0.156. Failure of a simultaneous cutoff would supply a counterexample sequence with $n\ge j$ and $\eta\le1/j$, contradicting the lower limit.

## Comparison with v0.1

The fixed-fraction statements in the [unweighted paper](Spectral-v0.1.zip) follow even without knowing the small-deficit cutoff in Theorem B. Its first theorem follows from A. For its second theorem, $j=1$ follows from the one-sixth bound, and $2\le j\le5$ follow from the cubic power at $0.24n$.

For fixed $j\ge6$, take $\eta=4\cdot16^{-j}$ and $\beta=1/(2\eta)$. With this one fixed weight let $v_i=11.5\cdot 2^{i-5}$ for $5\le i\le j$. The table gives power 3 at $v_5$. If $v_{i-1}$ admits $i/2$, the single-predecessor case of (11) at $v_i$ gives a limiting power strictly above $(i+1)/2$ because

$$
i\Gamma(v_i)\le\frac{2i}{v_i-1}\le\frac{12}{22}<\ln 2.
$$

The middle expression decreases as $i$ increases. The limiting bound in (3) is $(1-\eta)^2 16^j/8>v_j$. Hence every fixed $j$ in the earlier statement is covered. This comparison does not assume uniform constants for that sequence of applications.

## Reproducibility

The short and long checks use separate threshold lists. The evidence archive includes the exact source of the current paper for checking the printed numbers. The 288 schedules and 3,623 conditional list experiments are diagnostics. The additional graph tests exercise repeated top eigenvalues and loss of colours on restriction. In the earlier archive, the exact count of projected groups could change between numerical runs. Each group inequality is still checked. The replay log omits this variable count to avoid flagging a different valid partition as a failure.

## Remaining uncertainty

The finite computations test the table, schedules and example graphs. The asymptotic argument still needs specialist scrutiny. No optimality claim is made for the logarithmic exponents or the constant in (17). No polynomial saving in $n$ at a fixed fraction follows from this recurrence.
