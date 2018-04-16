Progress on NumPy
=================
I must be the luckiest person in the world. I have been hired by the [BIDS](https://bids.berkeley.edu/) to work on NumPy full-time. Here I will document my work, what went well and also what didn't.

April 16, 2018
==============

While the discussion about ``matmul`` is progressing on the [issue tracker](https://github.com/numpy/numpy/issues/9028), I made some other progress with issue/pr triaging, finished the documentation PR, and started merging multiarray and umath [(nep 0015)](https://github.com/numpy/numpy/pull/10915) While the current pull request passes tests on python2, it crashes in python3. I suspect there are subtle issues with module initialization and the new import mechanism, but it is hard to pin down.

April 12, 2018
==============
Next up - issue #9028 about overriding ``matmul`` if ``__array_ufunc__`` is set. In trying to understand the issue, I got sidetracked reading the relevant [NEPS](http://www.numpy.org/neps/index.html) but then I went down the rabbit hole of looking at the developer docs. It turns out the docs themselves had a few problems: outdated links, relevant info was buried or not even linked into the docs, and way too many warnings when building the docs using `sphinx`. This led me to spend some time updating the docs themselves.

Along the way I started learning about the larger NumPy github workflow - how to label and curate issues and pull requests, as an ongoing task I can do to reduce the core devs' workload.

Now I can get back to reading NEPS and trying to figure out what makes ``matmul`` special.

April 10, 2018
==============
Trying to take a look at the 1.15 release [milestone](https://github.com/numpy/numpy/milestone/52). Touched a few things, then came across a long-standing [issue](https://github.com/numpy/numpy/issues/7895) with complex numbers, negative exponents, and `savetxt` / `loadtxt`. Should be an easy place to start sinking my teeth in.

April 9, 2018
=============
I began onboarding, thinking about how I can best help the community and the project. Basically a day of getting organized. Had a productive meeting with Stefan van der Walt from BIDS, where we laid out some guidelines for my first steps.

