## Available Run Configurations

Here are the documetation of all run configurations in the repository:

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