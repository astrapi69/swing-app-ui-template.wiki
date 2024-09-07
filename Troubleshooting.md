## Error messages

Following error indicates that you did not create a keystore for sign all classes:

```shell
FAILURE: Build failed with an exception.

* Where:
Script '/path-to-your-project/gradle/packaging.gradle' line: 29

* What went wrong:
Execution failed for task ':jar'.
> Could not get unknown property 'release.key.alias' for root project 'key-pair-cert-generator' of type org.gradle.api.Project.

```

### Solution

You have to create a keystore and set the properties.