# Private Bernoulli Factories: Acting on a Probability without Learning It

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/private-bernoulli-factories-acting-on-a-probability-without-learning-it.html) | [DOI](https://doi.org/10.5281/zenodo.25691379)

How many private observations of a biased coin are needed to act with probability f(p) when the bias p is unknown?

We study randomized decisions whose output law approximates a prescribed function of the input probability while protecting each observation under differential privacy. For Hölder continuous rules bounded away from zero and one, the sample complexity depends on both smoothness and the privacy budget. A transition for rough rules quantifies when privacy limits the improvement available from polynomial approximation. For nonconstant polynomial rules, we also determine the optimal cost of producing m actions whose joint law is close in total variation to m independent draws. The results extend to analytic rules with matching bounds for nonpolynomial rational functions. Exact joint simulation of polynomial rules costs order m/ε records at pure privacy level ε up to one.

Keywords: differential privacy, Bernoulli factory, private sampling, polynomial approximation, joint simulation

[Supplementary material](supplement.zip)

[First release](main_old.pdf)
