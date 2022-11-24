## %%releaseDate%%

# Links
* [1.7.15 milestone](https://github.com/mozilla/rhino/milestone/17)
* [All merged PRs](https://github.com/mozilla/rhino/pulls?q=is%3Apr+merged%3A%3E%3D2022-01-07+is%3Aclosed+)

# Highlights
## Features
#### ECMAScript features
* #1052 ES2022 Object.hasOwn() (@archethic)
* #1061 ES2020 Promise.allSettled() (@grob)
* #965 ES2019 Optional Catch binding (@tuchida)
* #934 ES2017 Object.getOwnPropertyDescriptors  (@tuchida)
* #961 ES2015 Regex y flag (Sticky) (@rbri)
* ECMA-402 Added new [INTL_402 feature flag](https://github.com/mozilla/rhino/blob/49fa79350ea14df784fc08f07d3f44c9f3801f34/src/org/mozilla/javascript/Context.java#L350) in Context (@rbri)
* ECMA-402 Support for (single) Locale param on .toLocaleLower/UpperCase methods of String (@rbri)

#### Non-ECMAScript features
* #1012 console implementation (@MaxisTekfield):  
    Enabled by default in the Shell, available for embedders to implement by calling [`NativeConsole.init(...)`](https://github.com/mozilla/rhino/blob/master/src/org/mozilla/javascript/NativeConsole.java#L49), providing an implementation of [`NativeConsole.ConsolePrinter`](https://github.com/mozilla/rhino/blob/master/src/org/mozilla/javascript/NativeConsole.java#L40) as 3rd parameter

[All features](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.15%22+label%3Afeature+is%3Aclosed)

## Bugs
[All bug fixes](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.15%22+label%3Abug)

* Proper handling of Symbols in JSON.stringify (@rbri)
* Properly send the `key` parameter as String into .toJSON(key) for array indexes (@rbri)

## Performance
[All performance enhancements](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.15%22+label%3APerformance)

## Java Interop
* 

[All Java Interop related cases](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.15%22+label%3A%22Java+Interop%22)

## Embedding Rhino
* #1012 Rhino now ships with a console.log/debug/warn/... implementation. However, it's only enabled by default in the Shell. Embedders who choose to can include it in their embedding by calling [`NativeConsole.init(...)`](https://github.com/mozilla/rhino/blob/master/src/org/mozilla/javascript/NativeConsole.java#L49), providing an implementation of [`NativeConsole.ConsolePrinter`](https://github.com/mozilla/rhino/blob/master/src/org/mozilla/javascript/NativeConsole.java#L40) as 3rd parameter

Also see #1012 console implementation
[All Rhino embedding related cases](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.15%22+label%3A%22embedding+Rhino%22+)

## Test262 suite
* 

## Distribution
* #1163 proper import package instructions in the OSGi manifest (@makusuko)

## Internals
* #1159 reformatted all remaining files to confirm to our formatting rules (@tuchida)

## Misc.
* #1185 Made sure the language stats on the GitHub repo are correct (@pbakker)
  
## Thanks!

This release contains more than ??? commits from ?? contributors. Thanks to everyone who helped!