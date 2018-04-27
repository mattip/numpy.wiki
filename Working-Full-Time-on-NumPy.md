Progress on NumPy
=================
I have been hired by the [BIDS](https://bids.berkeley.edu/) to work on NumPy full-time. Here I will document my work, what went well and also what didn't.

April 25, 2019
==============

Jupyter has a nice repo for long term planning, perhaps we should do something like that. Continued working on the nep 0015 refactor, triaging, and tweaking documentation. The nep refactor now achieves the major aims, now need to think about further refactoring `_import_array` and _import_umath`.

Looking at the matmul and __array_ufunc__ issue, it seems there was some work done in PR #5015 that might be applicable. I rebased that to master, and am thinking how the extra data info without changing the size of PyUFuncObject.

April 24, 2018
==============

We tried an "Office Hours" meeting, about 7 people showed up for a one hour conversation that ranged from details about how to close duplicate issues on the issue tracker to how to manage the project and how to create a roadmap for NumPy (the one on this [wiki](Numpy-Project-outline-(rough-guide,-suggestions-welcome)) is just for my work). I am working on a summary that will be sent to the NumPy dev mailing list. 

April 23, 2018
==============

I looked more at the [implement-nep-0015](https://github.com/numpy/numpy/pull/10915) branch, trying to understand why it segfaults on CPython3. I found the best way to debug was to run `CFLAGS='-O0 -g' pip install -e . --upgrade` in a virtualenv, then `gdb --args python -c "import numpy as np"`. When things are a bit further along, `CFLAGS='-O0 -g' python runtests.py -t file_that_segfaults` is also effective. 

Along the way, I tried diving into the ufunc mechanism, in preperation for tackling [matmul and ufuncs](https://github.com/numpy/numpy/issues/9028).

It is annoying that sometimes when running `runtests.py`, the tests all pass but then CircleCI fails since there was a warning during the `build_ext` compilation. I took a look at using `CFLAGS=-Werror` but there are many warnings during the configuration stage. I [fixed some](https://github.com/mattip/numpy/tree/reduce-config-warnings), by making the distutils.command.config tool even more complicated, it seems it will turn into a new `autoconfig` utility so I will try a different approach.

April 18, 2018
==============

The doc changes were merged, now visible at [devdocs](http://www.numpy.org/devdocs/index.html). Also the link on [scipy](https://docs.scipy.org/doc/) will be updated to point to that link [soon](https://github.com/scipy/docs.scipy.org/pull/14). I am now following the https://github.com/numpy/numpy firehose of changes to the repo (pull requests, issues). It is awe-inspiring to see the level of dedication from the volunteers.  I have started sifting through old pull requests and issues, trying to find low-hanging fruit. 

In a conversation about the new [quantile function](https://github.com/numpy/numpy/pull/10199) that close to ready for merging, I peeked at the rendering of the [percentile function](http://www.numpy.org/devdocs/reference/generated/numpy.percentile.html#numpy.percentile) and noticed a few formatting problems, which sent me down the documentation site rabbit hole again. A new [pull request](https://github.com/numpy/numpy/pull/10921) to fix some quirks in rendering and reduce the number of sphinx warnings was born. There are many warnings about "document isn't included in any toctree", it seems something is not quite right with the [autoclass template](https://raw.githubusercontent.com/numpy/numpy/master/doc/source/_templates/autosummary/class.rst) even though it is the same one used by scipy. 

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

