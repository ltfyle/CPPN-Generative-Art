# CPPN-Generative-Art
Lately I've been getting interested in CPPN-NEAT. So far, by following this [blog post](https://blog.otoro.net/2016/03/25/generating-abstract-patterns-with-tensorflow/) by David Ha, and reimplementing his code in Keras + TensorFlow 2, I've built a small CPPN that generates abstract images. I'm looking forward to more experiments, and maybe a NEAT implementation in the future!
**PS:** If anyone comes across this looking for ML project ideas, I highly recommend David Ha's blog, [otoro.net](https://blog.otoro.net/). He has a lot of fascinating content on evolutionary algorithms and generative art that is surprisingly easy to digest.
## Experiments 
So far, I've experimented with many settings, from the number of points in the latent vector, to the distance formula used for r, to the number of color channels. I'm interested in exploring more advanced ideas, like how to make the final image look like a fractal, but first I want to systematically explore the basics:
* camera zoom
* z scale
* n points in z
* number of units
* activation functions
* distance metrics
Most importantly, I want to build intuition for how each of these affects the final image. I think that will make it easier to come up with more creative experiments later.
