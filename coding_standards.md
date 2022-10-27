# Coding Standards

We are working to make the code conform to both the [Tidyverse style guide](https://style.tidyverse.org), and [Google's R style guide](https://google.github.io/styleguide/Rguide.html). The latter extends the former with a few additions:

- don't use `attach`
- use explicit `return`s
- fully qualify namespaces for non-base functions

The last point above is important, and (unfortunately) complicated. 

Qualifying namespaces (e.g. `dplyr::mutate` instead of just `mutate`) is a very good idea with strong justification. It avoids conflicts between packages that have identically-named functions, and disambiguates which one is being referred to (for example, `dplyr` and `igraph` both have a `union()` function, and which one you will get if you just call `union()` depends solely on which library was loaded last). It is also good for learning (quick: is `vcount` an `igraph` function or a `network` function?).

Unfortunately, it does get complicated in some cases, notably with S3 generics with dispatch methods, like `print()`. A full discussion of this can be found in [Advanced R](https://adv-r.hadley.nz/s3.html), but when `print` is called with a `network` object, as in:

```r
print(karate.stat)
```

What actually gets called, via dispatch, is:

```r
print.network(karate.stat)
```

This might lead one to conclude that the correct way to call this function is to fully qualify it, but you can't say

```r
network::print(karate.stat)
```

because `print` isn't a function in `network`. And although you can say

```r
network::print.network(karate.stat)
```

Hadley Wickham [specifically says not to do this in Advanced R](https://adv-r.hadley.nz/s3.html#s3-basics):

> ...note that S3 methods are functions with a special naming scheme, generic.class(). For example, the factor method for the [print()](https://rdrr.io/r/base/print.html) generic is called [print.factor()](https://rdrr.io/r/base/print.html). You should never call the method directly, but instead rely on the generic to find it for you.

This brings us back to just:

```r
print(karate.stat)
```

which appears to violate Google's otherwise very sensible rule about fully qualifying namespaces.
