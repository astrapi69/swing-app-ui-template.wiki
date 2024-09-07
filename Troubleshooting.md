# Installation Jar Is Not Generated

If no installation jar file is generated, ensure that the `createIzPackInstaller` property is set to `true`.

# Error messages

## Error Message:unknown property

Following error indicates that you did not create a keystore for sign all classes:

```shell
FAILURE: Build failed with an exception.

* Where:
Script '/path-to-your-project/gradle/packaging.gradle' line: 29

* What went wrong:
Execution failed for task ':jar'.
> Could not get unknown property 'release.key.alias' for root project 'key-pair-cert-generator' of type org.gradle.api.Project.

```
This error means that the property 'release.key.alias' for the keystore is not set. In the project gradle.properties they are the following properties for the keystore:
```
##############################
# keystore properties keys   #
##############################
storeFile=release.store.file
storeType=release.store.type
storePassword=release.store.password
keyPassword=release.key.password
keyAlias=release.key.alias
```

### Solution

You have to create a keystore and set the properties. 
Follow the same pattern as described in this [article](https://asterios-raptis.medium.com/protect-sensible-data-in-your-build-gradle-file-27c908293711).

## Error Message: jarsigner returned: 1

Additionally, you may encounter the error:

```
> jarsigner returned: 1
```

This can occur if the path to the keystore is not properly set in the file `~/.gradle/gradle.properties`.

### Solution

Set the appropriate keystore in the file `~/.gradle/gradle.properties`.


