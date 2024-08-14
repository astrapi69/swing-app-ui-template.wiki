## Preconditions

To effectively use this template repository, familiarity with the following technologies is recommended:

- **Java**: The core language used for development.
- **Gradle**: The build automation tool used for project management.
- **Swing**: The GUI widget toolkit used for creating the user interface.
- **IzPack**: The installer framework for packaging the application.

These technologies are essential for customizing and deploying your application using this template.

## Use This Template

Go to the main page of this repository and click the dropdown-button 'Use this template' and select 'Create new repository'. This will bring you to the creation page of a new repository. Give your new repository a new name, description and select public or private and create the repository. Now you can check out your repository on your IDE, currently, I use IntelliJ, that's why I have also run configurations for it.

Go to the unit test class `io.github.astrapi69.InitialTemplateTest` and set your description for your repository in the
disabled unit test method `testRenameToConcreteProject`. Then enable the unit test method `testRenameToConcreteProject` by
commenting out or deleting the annotation `@Disabled` and running it afterward. This will rename your Gradle project and all related run configurations.
Check if the run configurations are added to git; if not, add them to git.

In the `gradle.properties` file, alter or modify all properties to match your repository properties.
In the `gradle.properties` file, there is also the property `mainClass`, which defines the class that contains the main method and starts the JFrame.
The property `createIzPackInstaller` is set to `false`, and it needs to be set to `true` when we create the IzPack installer.
For signing the jar file, if desired, there are also keystore properties that can be set.

## Available Run Configurations

1. **Build Configuration**
   - **Name**: `swing-app-ui-template [build]`
   - **Purpose**: This configuration is used to execute the Gradle `build` task. It compiles the project, runs tests, and packages the application as specified in your Gradle build file.
   - **Details**:
     - Task: `build`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

2. **Build with Warnings Mode**
   - **Name**: `swing-app-ui-template [build --warning-mode all]`
   - **Purpose**: Similar to the standard build configuration, but with an additional script parameter that enables Gradle's warning mode for all warnings. This is useful for identifying potential issues in your build process.
   - **Details**:
     - Task: `build`
     - Script Parameters: `--warning-mode all`
     - VM Options: *None*
     - Debugging: Enabled for external processes.

3. **Dependencies Report**
   - **Name**: `swing-app-ui-template [dependencies]`
   - **Purpose**: This configuration is used to generate a report of all dependencies in the project. It's useful for reviewing the libraries and versions your project relies on.
   - **Details**:
     - Task: `dependencies`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

4. **Dependency Updates**
   - **Name**: `swing-app-ui-template [dependencyUpdates]`
   - **Purpose**: This configuration checks for available updates for all dependencies used in the project.
   - **Details**:
     - Task: `dependencyUpdates`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

5. **JaCoCo Test Report**
   - **Name**: `swing-app-ui-template [jacocoTestReport]`
   - **Purpose**: This configuration is used to generate a code coverage report using JaCoCo.
   - **Details**:
     - Task: `jacocoTestReport`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

6. **JaCoCo Test Coverage Verification**
   - **Name**: `swing-app-ui-template [jacocoTestCoverageVerification]`
   - **Purpose**: Verifies if the code coverage meets the specified thresholds in the build.
   - **Details**:
     - Task: `jacocoTestCoverageVerification`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

7. **IzPack Create Installer**
   - **Name**: `swing-app-ui-template [izPackCreateInstaller]`
   - **Purpose**: This configuration is used to create an installer for the application using IzPack.
   - **Details**:
     - Task: `izPackCreateInstaller`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

8. **Jar Task**
   - **Name**: `swing-app-ui-template [jar]`
   - **Purpose**: This configuration is used to generate the jar file for the project.
   - **Details**:
     - Task: `jar`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

9. **Javadoc Generation**
   - **Name**: `swing-app-ui-template [javadoc]`
   - **Purpose**: This configuration generates the Javadoc for the project, useful for documentation purposes.
   - **Details**:
     - Task: `javadoc`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

10. **License Formatting**
    - **Name**: `swing-app-ui-template [licenseFormat]`
    - **Purpose**: Formats the project files according to the license specifications.
    - **Details**:
      - Task: `licenseFormat`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

11. **Publish to Maven Local**
    - **Name**: `swing-app-ui-template [publishMavenJavaPublicationToMavenLocal]`
    - **Purpose**: Publishes the Java artifacts to your local Maven repository.
    - **Details**:
      - Task: `publishMavenJavaPublicationToMavenLocal`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

12. **Spotless Apply**
    - **Name**: `swing-app-ui-template [spotlessApply]`
    - **Purpose**: Applies code formatting to the entire project according to Spotless configurations.
    - **Details**:
      - Task: `spotlessApply`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

13. **Spotless Apply (Java Files)**
    - **Name**: `swing-app-ui-template [spotlessJavaApply]`
    - **Purpose**: Applies code formatting specifically to Java files in the project.
    - **Details**:
      - Task: `spotlessJavaApply`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

14. **Spotless Apply (Miscellaneous Files)**
    - **Name**: `swing-app-ui-template [spotlessMiscApply]`
    - **Purpose**: Applies code formatting to miscellaneous files as specified in the Spotless configuration.
    - **Details**:
      - Task: `spotlessMiscApply`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

15. **Tag Release**
    - **Name**: `swing-app-ui-template [tagRelease]`
    - **Purpose**: This configuration tags a new release in the version control system.
    - **Details**:
      - Task: `tagRelease`
      - Script Parameters: *None*
      - VM Options: *None*
      - Debugging: Enabled for external processes.

16. **Clean Task**
   - **Name**: `swing-app-ui-template [clean]`
   - **Purpose**: This configuration is used to clean the project by deleting the `build` directory.
   - **Details**:
     - Task: `clean`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

17. **Version Catalog Format**
   - **Name**: `swing-app-ui-template [versionCatalogFormat]`
   - **Purpose**: Formats the version catalog file for the project.
   - **Details**:
     - Task: `versionCatalogFormat`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

18. **Version Catalog Update**
   - **Name**: `swing-app-ui-template [versionCatalogUpdate]`
   - **Purpose**: Updates the version catalog file with the latest versions.
   - **Details**:
     - Task: `versionCatalogUpdate`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

19. **With All Dependencies Jar**
   - **Name**: `swing-app-ui-template [withAllDependendiesJar]`
   - **Purpose**: This configuration is used to create a jar file that includes all dependencies.
   - **Details**:
     - Task: `withAllDependendiesJar`
     - Script Parameters: *None*
     - VM Options: *None*
     - Debugging: Enabled for external processes.

## Deployment Instructions

Before creating a new version, consider the following changes:

1. Change all SNAPSHOT versions in the following files:
    * `CHANGELOG.md`
    * `gradle.properties`
2. Set the property `createIzPackInstaller` to `true` in the `gradle.properties` file.
3. Execute the `clean` task to delete the `build` directory.
4. Execute the `withAllDependendiesJar` task to create the jar with the suffix `*-all.jar`.
5. Execute the `jar` task process with Gradle. This will generate the jar files in the `build/libs` directory and the signed jar files in the `build/signed` directory.
6. Run the `izPackCreateInstaller` task. This will automatically get the signed jar file and generate the installation jar file in the project's distributions directory `build/distributions`.

The generated signed installation jar file can now be deployed for installation on any OS.

For more detailed information, see the IzPack task in the `build.gradle` file or visit the [Gradle IzPack Plugin page](https://github.com/bmuschko/gradle-izpack-plugin).
