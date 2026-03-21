With the use of multiple dependent repositories, such as when one has a library repository and a few repositories that use the library, it is sometimes convenient to develop feature in the library along with prototype the usage in one of the client repository. Gradle has the concept of a [composite build](https://docs.gradle.org/current/userguide/composite_builds.html) for this use case.

This post explains to turn this feature on and off in a manner that would apply to any set of repositories by taking advantage of [Initialization Scripts](https://docs.gradle.org/current/userguide/init_scripts.html) and Global [Gradle configuration properties](https://docs.gradle.org/current/userguide/build_environment.html#sec:gradle_configuration_properties).

Create the gradle init script `~/.gradle/init.d/localDependencies.init.gradle.kts`:
```gradle
gradle.settingsEvaluated {
    if (settings.gradle.parent == null) {
        val localDependencies = settings.providers.gradleProperty("localDependencies").getOrElse("")
        if (localDependencies.isBlank()) {
            println("Build will not include local files. Define 'localDependencies' property in '~/.gradle/gradle.properties' to include them.")
        } else {
            println("Build will include dependencies from $localDependencies. Undefine 'localDependencies' in '~/.gradle/gradle.properties' property to exclude them.")
            settings.includeBuild(localDependencies)
        }
    }
}
```

Define the property `localDependencies` in `~/.gradle/gradle.properties`:
```properties
# absolute path to the shared repository, or path relative from the caller
# localDependencies: ../libraries
```

To perform a local build that includes libraries-in-development, uncomment the property.
To perform a local build that relies on the libraries from an artifact repository, comment the property.

