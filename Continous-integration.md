# Continous integration
## Importance

Continous integration provides a fast and convenient way to avoid getting the repository in a state where the code either doesn't compile or where the compiled code is not correct (which manifests in failing unit tests). Given the latter point, it's incredibly important for the project to have good unit test coverage. Modern CI services are capable of automatically checking both the main repository and pull requests (in the case where they can be automatically merged)

## State before the fork

Following best practices, CI was set up for the original repository, [szarnyasg/neo4j-drivers](https://github.com/szarnyasg/neo4j-drivers). This builds the project in a Linux environment, using the latest Java 1.8 distribution. Since Java should be consistent between platforms this is an adequate, but not complete, solution.

## Changes

After the fork we made the following changes:
* changing Travis to track the forked repository ([issue](../issues/4), [pull request](../pull/10))
* disabling the Slack notifications set up by the original author: ([issue](../issues/3), [pull request](../pull/3))
* adding AppVeyor support for testing on Windows. This ensures that the code does not exploit some platform-specific behavior (issues: [#1](../issues/1), [#12](../issues/12), [pull request](../pull/8))

## Results

The project's:
* [AppVeyor](https://ci.appveyor.com/project/baldan42/neo4j-drivers) page
* [Travis](https://ci.appveyor.com/project/baldan42/neo4j-drivers) page

## Room for improvement

* Adding OS X build target to Travis 