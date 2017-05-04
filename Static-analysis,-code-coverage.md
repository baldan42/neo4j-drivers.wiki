# Static analysis, code coverage
## Importance

As detailed on the [continous integration](./Continous-integration) page, having good unit test coverage is incredibly important when it comes to merging pull requests with confidence. With a high enough coverage one can be reasonably certain that adding a new feature, refactoring existing ones or just fixing a bug won't break other parts of the codebase.

Another tool to ensure code quality is to use static analysis tools to find non-obvious bugs, bad or inefficient patterns and code style violations. Several tools and services exist for this purpose in the Java ecosystem, both offline and online. When integrated into the build system, these provide useful reports (in human readable or easily processed formats) and in the case of online services, a history of codebase quality. 

## State before the fork

No static analysis or code coverage tools were set up in either the build system or integrated with CI.

## Changes

After the fork we made the following changes:
### Completed
* setting up the online Codecov coverage analysis ([issue](../issues/5), [pull request](../pull/9))
* setting up FindBugs, a Java static analysis tool: ([issue](../issues/5), [pull request](../pull/6))
* adding Sonar static analysis tool: ([issue](../issues/5), [pull request](../pull/16))

### In need of finishing touches
* adding Coverity support (needs to be moved to a Coverity project opened by the repo owner) (issues: [#5](../issues/5), [#15](../issues/15), pull requests: [#7](../pull/7), [#14](../pull/14))
* adding Checkstyle support to check against Sun's Java style guide: completed in the checkstyle_integration branch, needs a PR

## Results

The project's [Codecov](https://codecov.io/gh/baldan42/neo4j-drivers) page

* Some FindBugs warnings have been fixed regarding the cross-platform handling of newline characters, see [PR #6](../pull/6)
* The build system is now improved to:
  * Generate HTML FindBugs reports and fail when new warnings are raised
  * Generate HTML CheckStyle reports, the stylistic fixes are pending, after which these can be elevated into errors as well
* Travis is set up to automatically send the contents of the `coverity_scan` branch to static analysis. This needs the correct security token (corresponding to a Coverity project created by the repo owner) to work perfectly

## Room for improvement

* Adding the [PMD](https://pmd.github.io) static analysis tool to the build system
* Fixing CheckStyle warnings
* Sonar is only set up locally (analysis can be started manually), should be automated/integrated with the CI in the future