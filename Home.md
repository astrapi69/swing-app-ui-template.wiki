## Preconditions

To effectively use this template repository, familiarity with the following technologies is recommended:

- **Java**: The core language used for development.
- **Gradle**: The build automation tool used for project management.
- **Swing**: The GUI widget toolkit used for creating the user interface.
- **IzPack**: The installer framework for packaging the application.

These technologies are essential for customizing and deploying your application using this template.

# How To Use This Template

Go to the main page of this repository and click the dropdown-button 'Use this template' and select 'Create new repository'. This will bring you to the creation page of a new repository. Give your new repository a new name, description and select public or private and create the repository. Now you can check out your repository on your IDE, currently, I use IntelliJ, that's why I have also run configurations for it.

Go to the unit test class `io.github.astrapi69.InitialTemplateTest` and set your description for your repository in the
disabled unit test method `testRenameToConcreteProject`. Then enable the unit test method `testRenameToConcreteProject` by
commenting out or deleting the annotation `@Disabled` and running it afterward. This will rename your Gradle project and all related run configurations.

Check if the run configurations are added to git; if not, add them to git.

In the `gradle.properties` file, alter or modify all properties to match your repository properties.
In the `gradle.properties` file, there is also the property `mainClass`, which defines the class that contains the main method and starts the JFrame.
The property `createIzPackInstaller` is set to `false`, and it needs to be set to `true` when we create the IzPack installer.
For signing the jar file, if desired, there are also keystore properties that can be set.

For the documentation of all run configurations see [Idea-Run-Configurations](https://github.com/astrapi69/swing-app-ui-template/wiki/Idea-Run-Configurations)

## Deployment Instructions

Before creating a new version, consider the following changes:

1. Change all SNAPSHOT versions in the following files:
    * `CHANGELOG.md`
    * `gradle.properties`
    * `src/main/resources/ui/messages.properties`
    * in the info dialog

2. Set the property `createIzPackInstaller` to `true`(for testing the snapshot version) in the `gradle.properties` file or set a release version(if release version you do not have to set the property `createIzPackInstaller`). This is for the initiation of the sign process of the jars.
3. Execute the `clean` task to delete the `build` directory.
4. Execute first the `build` task and after the `withAllDependendiesJar` task to create the jars with the suffix `*.jar` and `*-all.jar`.
5. Execute the `signJar` task process with Gradle. This will generate the jar files in the `build/signed` directory from the jar files in the `build/libs` directory.
6. For create now the installer jar file run the `izPackCreateInstaller` task. This will automatically get the signed jar file and generate the installation jar file in the project's distributions directory `build/distributions`.

The generated signed installation jar file can now be deployed for installation on any OS.

For more detailed information, see the IzPack task in the `build.gradle` file or visit the [Gradle IzPack Plugin page](https://github.com/bmuschko/gradle-izpack-plugin).
