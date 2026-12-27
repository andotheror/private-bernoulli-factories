# Private Bernoulli Factories: Acting on a Probability without Learning It

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/private-bernoulli-factories-acting-on-a-probability-without-learning-it.html) | [DOI](https://doi.org/10.5281/zenodo.25673916)

How many private coin flips are needed to act with probability f(p) when the bias p of the coin is unknown and f is a known decision rule?

Estimating f(p) up to error α takes of order 1/α² + 1/(αε) records under ε-differential privacy. We show that acting with the right probability is much cheaper than knowing it. If f has β > 1 derivatives and values bounded away from zero and one, then 1/ε + α^(-2/β)/log(1/α) records are necessary and sufficient up to constants. The error α does not appear in the cost of privacy at all.

Keywords: differential privacy, Bernoulli factory, randomized decisions, polynomial approximation, Bernstein polynomials, private sampling
