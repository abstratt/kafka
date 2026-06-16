# Migration Notes

Remaining entries are confirmed false positives: the scanner matched a property
*name* against an unrelated Gradle type, but the actual receiver at each call site
is not a migrated lazy property. Each is left unchanged.

## Confirmed false positives — `build.gradle`

- line 113 [Cat-B]: `project.getRootDir()` — receiver is `org.gradle.api.Project`, whose `getRootDir()` returns a plain `java.io.File` (unchanged). The scanner matched the name `rootDir` against `org.gradle.vcs.VersionControlRepository`/`VersionControlSpec`, neither of which is the receiver here.
  - source: `  repo = file("$rootDir/.git").isDirectory() ? Grgit.open(currentDir: project.getRootDir()) : null`
- line 4236 [Cat-B]: `it.javadoc.getIncludes()` — receiver is a `org.gradle.api.tasks.javadoc.Javadoc` task; `getIncludes()` is `org.gradle.api.tasks.util.PatternFilterable.getIncludes()` returning `Set<String>` (unchanged), not the matched `org.gradle.testing.jacoco.plugins.JacocoTaskExtension.includes`.
  - source: `    includes  = projectsWithJavadoc.collectMany { it.javadoc.getIncludes() }`
- line 4237 [Cat-B]: `it.javadoc.getExcludes()` — receiver is a `org.gradle.api.tasks.javadoc.Javadoc` task; `getExcludes()` is `org.gradle.api.tasks.util.PatternFilterable.getExcludes()` returning `Set<String>` (unchanged), not the matched `JacocoTaskExtension.excludes`.
  - source: `    excludes  = projectsWithJavadoc.collectMany { it.javadoc.getExcludes() }`
