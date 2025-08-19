# What is it?

StorageExplorer is available as a Spring Boot Starter Java library to enhance Spring Boot applications utilising the [smartbit4all platform](https://github.com/smartbit4all/platform) for persistence, by providing remote access to query and inspect documents stored inside their ObjectStorage.

The library aims to be a "batteries included" single dependency, providing features in three distinct levels:

1. Provide Spring-compatible access to the `core` library's most important components through the `StorageIndexProvider` and `StorageIndexService` `@Bean`s, enabling programmatic introspection of your `ObjectStorage`.
2. Serve a RESTful API to enable you to
    - load document versions remotely for inspection
    - execute queries against your `ObjectStorage` using the [ArcScript](https://github.com/szabolcs-bazil-papp/storage-explorer/wiki/ArcScript) query language
3. Serve a web application to facilitate said inspection and queries - similarly how the H2 Database serves it's H2 Console web application.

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

Using the above annotation will configure your embedded StorageExplorer with some sensible defaults, but you can further customise its behaviour using the following configuration properties in your `application.properties` file:

| Property | Description | Default Value |
| -------- | ----------- | ------------- |
| `storage-explorer.api-path` | The base path where the explorer's REST API is served. Starts with a `/` and does not terminate with it. | null |
| `storage-explorer.ui-enabled` | Whether to serve the web application for consuming the aforementioned REST API. | false |
| `storage-explorer.ui-path` | The base path where the web application is served. **Must start and end with `/`!**. This property is only evaluated if `storage-explorer.ui-enabled=true` | /se-ui/ |
| `storage-explorer.username` | The username to access the web application (if the default auth implementation is used). | |
| `storage-explorer.password` | The password to access the web application (if the default auth implementation is used). | |
| `storage-explorer.settings.web-allow-others` | Whether enable access to the web application from remote addresses. By default, only local access is enabled | false |
| `storage-explorer.settings.trust-platform-beans` | Whether to delegate all `ObjectStorage` access operations to the corresponding smartbit4all platform APIs. | false |

# Prerequisites for Accessing Various Features

The Spring Boot Starter features 3 levels of facilities, as described in the first chapter. This facilities build on each other: You have to match the prerequisites for configuring the core services to let you serve the REST API, and similary, you have to serve the REST API to enable the web console.

## 1. Core Services

## 2. REST API

## 3. Web Application

# Using the Web Application

# Customizing API Security