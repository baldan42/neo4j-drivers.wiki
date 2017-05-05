# Unit testing
## Importance

Unit testing provides a way to make changes to a codebase without the fear of breaking existing functionality. Coupled with code coverage/static analysis tools they also provide a good way to estimate code quality.

## State before the fork

Contrary to initial impressions, the repository was in a sorry state regarding unit tests. While some *were* available, they printed messages to the console, they didn't actually test any functionality. We would argue that this is even worse than having no unit tests at all: it provides a false sense of security and inflicated coverage metrics. The state of the issue is being tracked in [#20](../issues/20).

## Changes

After the fork we made the following changes:
* removed misleading unit tests (PR: [#22](../pull/22))
* added proper unit tests to `PrettyPrinter` (PR: [#22](../pull/22))
* reworked existing unit tests for `Neo4jReactiveDriver` to actually act like unit tests (PR: [#21](../pull/21))
* added some extra tests for `Neo4jReactiveSession` (PR: [#21](../pull/21))
* renamed existing unit tests to actually reflect what they're testing ([#21](../pull/21) and [#22](../pull/22))
* added some unit tests to EmbeddedTestkitDriver and EmbeddedTestkitSession ([#25](../pull/25))

## Results

After recent changes the coverage is around `80%`. This isn't drastically different from the pre-fork state, but because of the issues outlined, the original repo had a realistic coverage of around zero.

## Room for improvement

* 100% unit test coverage
* Add integration tests