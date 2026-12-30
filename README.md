# Randomized first-order stationarity in six dimensions

Siyuan Li (project lead) · [Read the 24-page paper](main.pdf) · [LaTeX source](main.tex) · [Checksums](SHA256SUMS)

Can one remove the logarithmic loss in the randomized query lower bound for finding an approximate stationary point in six dimensions? [Ou, Paudice and Wang ask this on page 65](https://arxiv.org/pdf/2612.42959v1#page=65). This research note gives a partial answer. It reduces the loss from a power of a logarithm to a power of a **double logarithm**.

$$
R_6(\varepsilon) \ge c\,\frac{\varepsilon^{-2}}{(\log\log(1/\varepsilon))^{5/6}}
$$

Here $c>0$ is an absolute constant and $\varepsilon$ is sufficiently small. **The constant-factor question remains open.** The denominator still grows without bound.

> This is an AI-generated mathematical argument. It has undergone internal AI checks and awaits independent human verification. Comments on the proof are welcome in [Issues](https://github.com/SatoriYoukai/six-dimensional-stationarity/issues).

## What the bound covers

The objective $f$ is defined on all of $\mathbb R^6$, is bounded below, has 1-Lipschitz gradient and satisfies $f(0)-\inf f\le 1$. Each query at an arbitrary point returns the exact function value and full gradient. A randomized, adaptive algorithm must return a point with gradient norm at most $\varepsilon$ with probability at least $2/3$ on every instance. It may return a point it never queried. $R_6$ is the infimum, over these algorithms, of the worst-case expected number of queries.

## Why the timing matters

One coordinate measures time. In the other five coordinates a narrow valley moves through a sequence of nested boxes. Points with small gradient can occur only near the far end of the valley.

A query can try to skip a whole stage by looking near its exit. The construction separates the nominal duration of a stage from the random time at which the valley actually leaves it. The surrounding box uses the nominal duration. Learning its shape alone leaves the exit time uncertain.

Page 2 gives an outline. These are the key checks for readers.

| Question | Where to look |
| --- | --- |
| Can the joins create another point with small gradient? | §5.4, p. 15 |
| What does the prefix disclose about an unfinished stage? | §6.1, p. 17 |
| How does the random ending time limit the expected progress of a query? | §7.3, p. 22 |
| Why does the estimate apply to adaptive algorithms and unqueried outputs? | §8, pp. 23–24 |

## Related work

- [Zhou, Liu and Suzuki](https://arxiv.org/abs/2612.39689v1) prove a constant-factor lower bound for dimensions seven and higher in the smooth setting.
- [Ou, Paudice and Wang](https://arxiv.org/abs/2612.42959v1) establish the optimal randomized exponent in six dimensions. Their Theorem 4 gives the comparison bound used here.
- [Sun and Bao](https://arxiv.org/abs/2612.46252v1) use randomized starting times and a prefix argument in a box-constrained problem with a second-order oracle. The present proof keeps the current stage's ending time hidden in the prefix analysis.

## Contributions

Siyuan Li selected the research direction and organized the project. AI agents developed the construction and proofs, wrote the text and checked the arguments. The work used OpenAI Codex, with Gemini also involved in early exploration. This note has not been peer reviewed. No claim of priority is made.

## Building the paper

Copy `main.tex` into an empty directory and run `tectonic main.tex`. The proof is self-contained and uses no numerical experiments.

The supplied PDF was built with Tectonic `0.17.0+20260731` and cached dependencies. To reproduce that build in PowerShell, run the following commands in the directory containing the copy.

```powershell
$env:SOURCE_DATE_EPOCH = '1798588800'
tectonic -C --untrusted -Z deterministic-mode main.tex
```

The `-C` flag requires the dependencies to be cached. The fixed timestamp is a build parameter. The [SHA-256 checksums](SHA256SUMS) identify the supplied PDF and source.