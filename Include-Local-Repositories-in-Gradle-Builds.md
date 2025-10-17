Create the gradle init script `~/.gradle/init.d/common-library.init.gradle.kts`:
```gradle
gradle.settingsEvaluated {
    val localDependencies = settings.providers.gradleProperty("localDependencies").getOrElse("")
    if (localDependencies.isBlank()) {
        println("Build will not include local files. Define 'localDependencies' property to include them.")
    } else {
        println("Build will include dependencies from $localDependencies. Undefine 'localDependencies' property to exclude them.")
        settings.includeBuild(localDependencies)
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

