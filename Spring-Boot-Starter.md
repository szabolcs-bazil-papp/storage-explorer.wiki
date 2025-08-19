# What is it?

The project offers a Spring Boot Starter Java library to enhance Spring Boot applications utilising the [smartbit4all platform](https://github.com/smartbit4all/platform) for persistence, by providing remote access to query and inspect documents stored inside its ObjectStorage.

# Getting Started

## Declaring the Dependency

### Maven

Add the following to the `dependencies` section of your `pom.xml`:

```xml
<dependency>
    <groupId>com.aestallon.storageexplorer</groupId>
    <artifactId>storageexplorer-spring-boot-starter</artifactId>
    <version>0.4.1</version>
</dependency>
```


### Gradle

Add the following to the `dependencies` closure of your `build.gradle(.kts)`:

#### Groovy

```groovy
implementation 'com.aestallon.storageexplorer:storageexplorer-spring-boot-starter:0.5.0'
```

#### Kotlin

```kotlin
implementation("com.aestallon.storageexplorer:storageexplorer-spring-boot-starter:0.5.0")
```

## Enabling the Library

Annotate the main class of your application with `@EnableStorageExplorer`:

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import com.aestallon.storageexplorer.springstarter.EnableStorageExplorer;

@SpringBootApplication
@EnableStorageExplorer
public class ExampleApplication {
  public static void main(String[] args) { SpringApplication.run(ExampleApplication.class, args); }
}
```

## External Configuration

# Using the Web Application

# Customizing API Security