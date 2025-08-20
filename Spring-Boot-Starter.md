# Overview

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

The minimal configuration in your `application.properties` looks like this:

```properties
# define a base path for serving the REST API
storage-explorer.api-path=/my-custom-api-path
# enable the web application
storage-explorer.ui-enabled=true
```

And you should reach the embedded Storage Explorer on `http://localhost:<portNumber>/se-ui`.

## External Configuration

Using the above annotation will configure your embedded StorageExplorer with some sensible defaults, but you can further customise its behaviour using the following configuration properties in your `application.properties` file:

| Property | Description | Default Value |
| -------- | ----------- | ------------- |
| `storage-explorer.api-path` | The base path where the explorer's REST API is served. Starts with a `/` and does not terminate with it. _Disabled by default._ | null |
| `storage-explorer.ui-enabled` | Whether to serve the web application for consuming the aforementioned REST API. _Disabled by default._ | false |
| `storage-explorer.ui-path` | The base path where the web application is served. **Must start and end with `/`!**. This property is only evaluated if `storage-explorer.ui-enabled=true` | /se-ui/ |
| `storage-explorer.username` | The username to access the web application (if the default auth implementation is used). | |
| `storage-explorer.password` | The password to access the web application (if the default auth implementation is used). | |
| `storage-explorer.settings.web-allow-others` | Whether enable access to the web application from remote addresses. By default, only local access is enabled | false |
| `storage-explorer.settings.trust-platform-beans` | Whether to delegate all `ObjectStorage` access operations to the corresponding smartbit4all platform APIs. | false |

# Prerequisites for Accessing Various Features

The Spring Boot Starter features 3 levels of facilities, as described in the first chapter. This facilities build on each other: You have to match the prerequisites for configuring the core services to let you serve the REST API, and similary, you have to serve the REST API to enable the web console.

## 1. Core Services

Apart from using the `@EnableStorageExplorer` annotation, some beans must be present in your application context to enable the starter to autoconfigure the explorer.

### If you are using a file system based `ObjectStorage`

Make sure you have an explicit `StorageFS` bean defined in your application, such as:

```java
@Bean StorageFS objectStorage(ObjectDefinitionApi objectDefinitionApi) {  
  return new StorageFS(new File("root-dir"), objectDefinitionApi);
}
```

### If your `ObjectStorage` runs on a relational database

Make sure to have an explicit `StorageSQL` bean defined in your application, along with a `JdbcTemplate` using the `DataSource` of the object storage.

```java
@Bean StorageSQL objectStorage(ObjectDefinitionApi objectDefinitionApi) {
  return new StorageSQL(objectDefinitionApi);
}

@Bean JdbcTemplate jdbcTemplate(DataSource dataSource) {
  return new JdbcTemplate(dataSource);
}
```

> [!IMPORTANT]
> Whichever `ObjectStorage` implementation you are using, make sure your `@Bean` method returns the explicit subclass, not just the `ObjectStorage` parent interface!

> [!TIP]
> If you are having troubles, run your application with the following flag in your `application.properties`
>
> ```properties
>   debug=true
> ```
>
> Confirm either `EmbeddedStorageExplorerAutoConfiguration.FileSystemConfiguration` or `EmbeddedStorageExplorerAutoConfiguration.RelationalDatabaseConfiguration` matched.

### Bean Overriding and Service Access

Having configured the embedded explorer, two following two beans are available in your application context:

- `StorageIndexProvider`, which is responsible for acquiring an instance of `StorageIndex` over your object storage, and
- `StorageIndexService`, which enables you to run common StorageExplorer operations on your object storage, returning serialisable DTOs.

You may supply your own `@Bean`s of the above two types, by defining a custom bean method, e.g.:

```java
@Bean StorageIndexService myCustomStorageIndexService(StorageIndexProvider indexProvider) {
  return new StorageIndexService() {
    @Override public StorageIndexDto index(final IndexingMethod indexingMethod) {
      throw new UnsupportedOperationException("this implementation is restricted to not perform expensive indexing operations!");
    }
  };
}
```

> [!IMPORTANT]
> StorageIndexService lets you execute _ArcScript queries_ against your object storage, but this Spring Boot starter library does not package or depend on the Groovy language library (which is necessary to run these scripts). To enable this aspect of the Storage Explorer, declare the relevant Groovy dependencies.
>
> On Gradle, this can be achieved by adding the following to the `dependencies` closure of your `build.gradle(.kts)` file:
> ```groovy
>  implementation 'org.apache.groovy:groovy:4.0.14'
>  implementation 'org.apache.groovy:groovy-json:4.0.24'
> ```

## 2. REST API

To enable serving the REST API, you have to supply a base path for it in your `application.properties`:

```properties
storage-explorer.api-path=/my-storage-explorer
```

> [!IMPORTANT]
> The API path must start with a `/` character, but not end with `/`.
> The API path should not conflict with any other paths your application is already serving!

If you have Spring Security enabled in your application, this starter will automatically configure a `SecurityFilterChain` for your provided API path. The default implementation provides [HTTP Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) using the (optionally) provided `storage-explorer.username` and `storage-explorer.password` credentials.

You can override this behaviour to supply your own custom authentication protocol (see the **Customizing API Security** chapter). If you don't wish to do so, the default basic authentication is usually "enough" for local development. **It is strongly encouraged to provide a more robust authentication mechanism if you plan to enable remote access to the Storage Explorer REST API!**

> [!CAUTION]
> If you are using the default auth implementation and have enabled remote access, make sure:
>
> - your application is served behind TLS - that is, only accessible behind an URL starting with `https://` 😉
> - you have provided a sensible username/password combination
> - your username/password combination is **not** available in plaintext (e.g. in your repository), but stored in a vault.

> [!TIP]
> If you are having troubles reaching the API, make sure it is properly autoconfigured: run your application with the following flag in your `application.properties`
>
> ```properties
>   debug=true
> ```
>
> Confirm that `EmbeddedStorageExplorerWebAutoConfiguration` is matched.

## 3. Web Application

To enable the web application, turn on the corresponding flag in your `application.properties`:

```properties
storage-explorer.ui-enabled=true
```

By default, the application is served on `/se-ui/`. You can define a different base path by specifying the `storage-explorer.ui-path` property. Make sure it starts **and ends** with the `/` character.

Whichever base path you choose, you should amend your security configuration and allow access to this path and all its children (e.g. `/se-ui/**`) when appropriate. **This starter makes no assumptions about the requested auth around the web application itself. Be mindful that your modifications to your application security config is only applied when suitable!**

# Using the Web Application

Visiting the configured `storage-explorer.ui-path` (assuming your server runs on port `8080`, this should be `http://localhost:8080/se-ui`) should redirect you to the login screen:

![login](https://github.com/user-attachments/assets/80d31850-4fb6-4e82-a99d-81037d4391b4)

Assuming you left Storage Explorer's API security configuration at its default, you may log in with the values of your `storage-explorer.username` and `storage-explorer.password` properties (both empty by default).

After log-in, you are greeted by the "Dashboard", where you can find a brief description of the client's capabilities:

![dashboard](https://github.com/user-attachments/assets/0ff83126-3e4f-44df-ab9d-54aea83c211b)

After executing any query on the `ArcScript` tab, the results of your last query are rendered on the bottom of the screen:

![arcscript](https://github.com/user-attachments/assets/448d4410-2fe4-49cc-a060-7506cfe2e848)

Double clicking any row opens the `Inspector` for the given entry:

![inspector](https://github.com/user-attachments/assets/3cf2ec2a-4280-46db-8ff9-044fac7b7584)

You can quick inspect entry denoted by `URI`s, by selecting a valid `URI` in the inspector's text content, and pressing the `Alt+I` key combination.

By clicking the spinner button on the top of the tree, or pressing the `Ctrl+Shift+L` key combination, you are presented with a dialogue, where you can provide an exact URI to load directly:

![loaderdialog](https://github.com/user-attachments/assets/6bce4c33-aaec-4919-ba74-f15ac42227d5)

Your application state is not persisted: consider saving queries and `URI`s of interest locally!

# Customizing API Security