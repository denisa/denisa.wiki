# Preview

It might happen that IntelliJ IDEA stops previewing Markdown files.

Check `Editor` -> `File Types` -> `Go template files`: By default, it this plugin associates itself with `*.md`.
At the same time, ensure that `Editor` -> `File Types` -> `Markdown` is associated with `*.md`.

# PlantUML

The markdown plugin installs an outdated version of PlantUML.

On a Mac, fix this by fetching a recent version of PlantUML from [GitHub](https://github.com/plantuml/plantuml/releases) and save the jar as `~/Library/Caches/JetBrains/IntelliJIdea2025.2/markdown/download/plantumllanguageextension/plantuml.jar`, overwriting the existing jar.

*OR*

Open the IntelliJ IDEA registry ( command - shift - A, then `Registry...`), search for `markdown.plantuml.download.link` and set the value to the URL of a recent version (eg: https://github.com/plantuml/plantuml/releases/download/v1.2025.8/plantuml-1.2025.8.jar)