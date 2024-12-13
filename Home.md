## Preconditions

To effectively use this template repository, familiarity with the following technologies is recommended:

- **Java**: The primary programming language for development.
- **Gradle**: The build automation tool used for dependency management and project tasks.
- **Swing**: The GUI toolkit for creating the application's user interface.
- **IzPack**: The installer framework for packaging and distributing the application.

These technologies are essential for customizing and deploying applications using this template.

## How to Use This Template

1. **Create a New Repository**:
   - Navigate to the main page of this repository.
   - Click the 'Use this template' dropdown button and select 'Create a new repository'.
   - On the repository creation page, provide a name, description, and visibility setting (public or private) for your new repository, then click 'Create repository'.

2. **Set Up in Your IDE**:
   - Clone your new repository to your development environment.
   - Open it in your IDE. (For example, IntelliJ is recommended as this template includes IntelliJ run configurations.)

3. **Update Project Details**:
   - Open the unit test class `io.github.astrapi69.InitialTemplateTest`.
   - Set your repository description in the disabled test method `testRenameToConcreteProject`.
   - Enable the method by removing or commenting out the `@Disabled` annotation and run the test. This renames the Gradle project and updates all related run configurations.

4. **Verify and Commit Run Configurations**:
   - Ensure the updated run configurations are added to version control. If not, add them manually.

5. **Update Properties**:
   - Modify all properties in the `gradle.properties` file to match your repository details.
   - Set the `mainClass` property to the fully qualified name of the class containing the main method (which starts the JFrame).
   - If creating an IzPack installer, set `createIzPackInstaller` to `true`.
   - For JAR signing, update the keystore properties as needed.

6. **Refer to Additional Documentation**:
   - Detailed information on run configurations is available in the [Idea-Run-Configurations Wiki](https://github.com/astrapi69/swing-app-ui-template/wiki/Idea-Run-Configurations).

## Deployment Instructions

Before creating a new version, ensure the following steps are completed:

1. **Update Version Information**:
   - Change all `SNAPSHOT` versions in:
     - `CHANGELOG.md`
     - `gradle.properties`
     - `src/main/resources/ui/messages.properties`
     - The application's info dialog.

2. **Prepare for Release**:
   - Set the `createIzPackInstaller` property to `true` in `gradle.properties` (for testing the snapshot version).
   - For a release version, set the release version and omit the `createIzPackInstaller` property.

3. **Clean Build Directory**:
   - Execute the `clean` Gradle task to remove the `build` directory.

4. **Build Project**:
   - Run the `build` task to compile the project.
   - Run the `withAllDependendiesJar` task to create JAR files (`*.jar` and `*-all.jar`).

5. **Sign JAR Files**:
   - Execute the `signJar` task to sign the JAR files. Signed JARs will be available in the `build/signed` directory.

6. **Create Installer**:
   - Run the `izPackCreateInstaller` task to generate the installer JAR file.
   - The installer JAR will be available in the `build/distributions` directory.

7. **Deploy the Installer**:
   - The signed installation JAR file can now be deployed and used for application installation on any OS.

For additional details, refer to the IzPack task in the `build.gradle` file or visit the [Gradle IzPack Plugin page](https://github.com/bmuschko/gradle-izpack-plugin).
