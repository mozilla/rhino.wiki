# _Work in progress: drafting up the Release Notes for the 1.7.14 Release, see #966. Page will be removed once 1.7.14 is released_


# [Rhino 1.7.14](https://github.com/mozilla/rhino/milestone/14)
Links
* [1.7.14 milestone](https://github.com/mozilla/rhino/milestone/14)
* [Issues](https://github.com/mozilla/rhino/issues?q=is%3Aissue+milestone%3A%22Release+1.7.14%22+)
* [Merged PRs](https://github.com/mozilla/rhino/pulls?page=1&q=is%3Apr+merged%3A%3E%3D2020-09-02) (TODO add enddate to search arguments once known)

Note: There are PRs without matching issue and there are PRs with multiple issues. For the best overview of this release, check the [1.7.14 milestone](https://github.com/mozilla/rhino/milestone/14)

## Highlights
### Features
[All features](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.14%22+label%3Afeature+is%3Aclosed)

#### ECMAScript features
* #160 Promise support
* #837 BigInt support
* #243 Template Literal support
* #879 String.raw
* #977 JSON superset
* #932 globalThis
* #838 Exponential operator
* #853 Short-hand property names
* #902 Object.values / Object.entries / Object.fromEntries

#### Non-ECMAScript features
* #153 stack property on Error Constructor
* #888 support for Mozilla-styled Stack formatting

### Bugs
[All bug fixes](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.14%22+label%3Abug)

### Performance
[All performance enhancements](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.14%22+label%3APerformance)

### Java Interop
[All Java Interop related cases](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.14%22+label%3A%22Java+Interop%22)
* #839 JavaScript for-of loop support for Java Iterables
* JSON.stringify support on Java Objects

## Embedding Rhino
[All Rhino embedding related cases](https://github.com/mozilla/rhino/issues?q=milestone%3A%22Release+1.7.14%22+label%3A%22embedding+Rhino%22+)
* #864 Context now implements Closable
* #865 Introduction of LambdaFunction and LambdaConstructor, to be used to represent Java lambda functions as native JavaScript functions and also can be used to construct an entire class out of lambdas
* #911 Throw InternalError instead of wrapped JavaException if thrown Java Exception class is not visible due to class shutter

### Test262 suite
* Running against a much newer version of Test262 suite
* Improved documentation for running the Test262 suite + more options to make running the tests easier & faster
* #930 Support added for automatically regenerating the test262.properties file based on actual passage of tests
* #930 Improved feedback about reason of test failures

### Distribution
* #873 Automatic module names

### Internals
* #878 Removed idSwitch
* #896 SlotMap and Slot refactoring
* #922 Started extracting logic related to Abstract Operations as defined by the ECMAScript specification 

### Misc.
* #661 Rhino now listed in the [kangax ES6 Compatibility table](https://kangax.github.io/compat-table/es6) (must select the `Show obsolete platforms` in the upperleft corner)
* #661 Rhino now available as a compilation target in Babel through @babel/preset-env:
```
{
  "targets": {
    "rhino": "1.7.13"
  }
}
```
* Introduced Java Code Formatting through spotless
* Moved to CircleCI (instead of Travis)
* Enabled Gitlab CI, running tests on multiple Java versions