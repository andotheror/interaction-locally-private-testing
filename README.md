# When Does Interaction Help Locally Private Testing?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/interaction-locally-private-testing.html) | [DOI](https://doi.org/10.5281/zenodo.25778213) | [alphaXiv](https://www.alphaxiv.org/abs/2701.interaction-locally-private-testing)

Under pure local differential privacy with budget at most one, testing a specified distribution against any family of alternatives costs the same up to constants with full interaction as with simultaneous one-bit reports and public randomness. We characterize the common sample size by the largest separation achievable by a bounded Hilbert space embedding of the observations. On a domain of size d, restricting the simultaneous protocol to s shared bits increases the sample cost by at most a factor of order max{1, √(d/2^s)}, which is sharp in the worst case. With k possible null distributions the largest advantage of interaction is of order k. A stopped likelihood argument controls how many candidate nulls can remain close to the same alternative. We also characterize noninteractive agnostic refutation of arbitrary finite concept classes at the specified advantage, with no class-size logarithm or change of accuracy.

Research question: Does interaction reduce the sample complexity of locally private identity testing? A single specified null admits a simultaneous one-bit protocol, while a composite null with k candidates can give interaction an advantage of order k.

Keywords: local differential privacy, hypothesis testing, public randomness, interaction, agnostic refutation
