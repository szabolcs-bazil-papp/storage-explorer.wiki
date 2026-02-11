# Overview

This page contains centralised information on the steps required to build the various incarnations of StorageExplorer and their components.

# Requirements

You are going to need the following:

- a JDK installation (version 21 or higher)
- a local clone of the [smartbit4all platform](https://github.com/smartbit4all/platform)
  - if you plan to build the desktop application, this should be a version supporting silent mode (no background jobs must run, no write operations are permitted during storage access)
  - if you don't need to build the desktop application, any stable version is okay.

  in any case, point to your local clone of the platform in the `settings.gradle` file:
  ```groovy
    includeBuild '<path-to-platform-repository>'
  ```

If you need to update the application version, do so in all of its occurrences (sadly, there are many):
  - the `version` property in `buildSrc/src/main/groovy/buildlogic.java-conventions.gradle`
  - the `spring.application.version` in `app-swing/src/main/resources/application.properties`
  - the `spring.application.version` in `app-cli/src/main/resources/application.properties`
  - the `version` property of the `medivhPublisher` closure in `spring-boot-starter/build.gradle`
  - the `app-version` option in `distribution/win64.bat`
  - the `version` variable in `com.aestallon.storageexplorer.app.StorageExplorerApplication#initSplashScreen()`

Amend the contents of `~/.gradle/gradle.properties` (you may need to create this file):

```properties
sonatypeUsername=foo
sonatypePassword=bar
```

Medivh publisher sadly requires the presence of this properties, and you need to supply these to let the build pass. If the directory does not exist on your machine, it will be created after your first attempt at building the project.

# Building the Desktop Application

In the repository root execute:

```sh
.\gradlew app-swing:build
```

## Updating Syntax Highlighting for ArScript

1. Make your edits in `swing/src/main/java/com/aestallon/storageexplorer/swing/ui/arcscript/editor/ArcScriptTokenMaker.flex`
2. In the repository root, execute:
    ```sh
      java -jar lib\jflex-1.4.1.jar .\swing\src\main\java\com\aestallon\storageexplorer\swing\ui\arcscript\editor\ArcScriptTokenMaker.flex
    ```
3. Open `swing/src/main/java/com/aestallon/storageexplorer/swing/ui/arcscript/editor/ArcScriptTokenMaker.java`
    1. Remove the second occurrence of the `[[[zzRefill]]]` and `[[[yyReset]]]` methods
    2. Change the initialisation of `[[[zzBuffer]]]` to uninitialized.

## Creating a Windows Installer

Remember the check the version numbers are updated to your liking _everywhere_. Starting from the repository root, execute the following sequence of commands:

```sh
.\gradlew app-swing:build
cd distribution
.\win64.bat
```

# Building the Spring Boot Starter

Standing in the repository root, execute the following:

```sh
.\gradlew spring-boot-starter:build
```

This will build and bundle the `app-angular` web application as well.

# Building the Angular SPA

Only do this if you need the standalone build output of the web application (i.e. not to package the Spring Boot Starter). Starting from the repository root, execute the following commands in sequence:

```sh
cd app-angular
npm i
npm run build
```


