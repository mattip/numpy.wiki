Progress on NumPy
=================
I have been hired by the [BIDS](https://bids.berkeley.edu/) to work on NumPy full-time. Here I will document my work, what went well and also what didn't.

May 7. 2018
===========

Still working through the two issues from May 4. I have learned how hard it is to create a decorator class in C, compared to the 4 lines in python. The main problem is how to move between a c function pointer to a PyMethodObject. I ended up writing the actual decorator in python, and calling that from C. It seems to work, at least enough to get some feedback whether this is the direction the solution will take.

The SSE optimization work around now is green on the buildbots, after much back and forth between the different compiler quirks.

May 4, 2018
===========

In addition to triaging and cleaning up other pull requests, I have been spending the last few days around two issues:
- creating a decorator class in C that can wrap a "ufunc-like" class method (looking at you, `matmul`) and apply the `__array_ufunc__` resolution machinery, which is what I described below
- working through a solution to optimizer compiler's reordering of operations involving SSE calls, [issue 10370](https://github.com/numpy/numpy/issues/10370). It took quite a lot of digging to come up with a ["solution"](https://github.com/numpy/numpy/pull/11036) that hopefully works on all compilers, at least it works on gcc and clang.
It turns out using floating point error handling is non-trivial.

May 1, 2019
===========

As an alternative to modifying ufunc signatures, there is a suggestion to try to wrap the `__array_ufunc__` override mechanism in a function decorator. So today I worked through what that means. In each of the methods of `numpy.ufunc` in `umath/ufunc_object.c` (`__call__`, `reduce`, `accumulate`, `reduceat`, `outer`, and `at`) there is a call to `PyUFunc_CheckOverride`. If it returns a value, this is called instead of the ufunc. OK, so maybe if I could create a ufunc object that wraps a python function, my work could be done. So I tried to make a wrapper out of `numpy.frompyfunc`. 

Along the way I noticed its implementation is a copy-paste from somewhere else, so I refactored out the duplicated code in favor of calling `PyUFunc_FromFuncAndData`. 

Unfortunately, this path is not applicable since `frompyfunc` does not accept a signature and `matmul` definitely needs a signature, the default is `(n),(n)->(n)`. Even if we extended `frompyfunc` to accept a signature, we would be back where we started, that is needing to extend gufunc for a number of signatures.

Hmm, I could create another class, much like numpy.ufunc:
```
    def __init__(self, func):
        self.func = func
    def __call__(self, *args, **kwargs):
        # the c call is a bit different
        result = PyUFunc_CheckOverride(self.func, "__call__", args, kwargs)
        if result:
           return result
        return self.func(*args, **kwargs)
``` 
Then perhaps this class would be suitable as a wrapper ...

April 30, 2019
==============

Diving deep into parsing [generalized ufunc signatures](http://www.numpy.org/devdocs/reference/c-api.generalized-ufuncs.html?highlight=generalized#details-of-signature). I think I have to add a new field to the `PyUFuncObject`, I spent some time considering adding options to existing fields (like making them negative to represent flexible dimensions). The general idea is to allow signatures like `(n?, k), (k, m?) -> (n?, m?)`, the question mark means "it is OK if that dimension is missing in the input/output". This would enable `matmul` to become a generic ufunc, handling `(k),(k,m)->(m)`, `(n,k),(k,m)->(n,m)`, `(k),(k)->()` and `(n,k),(k)->(n)` operations (`vecmat`, `matmat`, `vecvec`, `matvec` respectively). I am also completing an old pull request for fixed dimensions, like `(3),(3)->()` which would allow `func(shape(4,3), shape(3,)) -> shape(4)` ufuncs. What would `(3?), (3?) -> ()` mean? In the end I rejected this, let's keep it simple. Progress can be viewed here https://github.com/mattip/numpy/tree/expand-gufunc-signature

I also took a look at the `numpydoc` [repo](https://github.com/numpy/numpydoc) which has a number of issues and open pull requests, and also spent some time with the wonderful [tool to show compiled assembler](https://godbolt.org/g/Ydb9YZ) mentioned in [issue #10370](https://github.com/numpy/numpy/issues/10370)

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

