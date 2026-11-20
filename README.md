# Neural Posterior Estimation for Cosmological Inference from Weak Lensing Maps

Weak gravitational lensing leaves patterns in sky maps that carry information about the distribution of matter in the universe. This project uses neural posterior estimation to estimate cosmological parameters from weak lensing convergence maps. We examine how well the resulting posterior distributions quantify uncertainty on held-out simulations and how they behave on a reference map from a different simulator.

## My Contribution

I implemented and tuned a full-covariance Gaussian posterior estimator and a conditional flow-matching model, both using a ResNet encoder to summarize the maps. I revised the data pipeline to split the simulated sky into disjoint regions before sampling training, validation, and test patches. I assessed credible interval coverage on held-out CosmoGrid simulations and compared posterior contours with the known cosmology of a separate DC2 reference map.

## Code

The implementation is part of the collaborative [blissWL repository](https://github.com/prob-ml/blissWL), in the [maps_to_cosmology module](https://github.com/prob-ml/blissWL/tree/main/maps_to_cosmology).
