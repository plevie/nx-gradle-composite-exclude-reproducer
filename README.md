# Nx reproducer: @nx/gradle excludes cached included-build tasks, and the batch never runs the requested tasks

A Gradle composite build with one included build, run through Nx with `@nx/gradle`:

- `settings.gradle`: `includeBuild('lib-build')` and `include 'app'`
- `app` (root build) depends on `demo:lib:1.0`, which Gradle substitutes with `lib-build/lib`
- `build.gradle` and `lib-build/build.gradle` apply `dev.nx.gradle.project-graph`
- `nx.json` registers `@nx/gradle` with default options

## Steps

```bash
# 1. Put only the included-build task into the Nx cache
./nx run :lib-build:lib:compileJava

# 2. Run a root-build task that depends on it
./nx run :app:jar
```

Step 2 restores `:lib-build:lib:compileJava` from the cache and passes it to Gradle as `--exclude-task`.
Gradle then runs none of the requested tasks and still reports `BUILD SUCCESSFUL`, so Nx ends with
"Tasks not run because their dependencies failed, --nx-bail=true, or their batch ended before reaching them".

The workflow in `.github/workflows/run-reproducer.yml` runs these steps and fails when `app.jar` is missing.

## Workaround

```json
"targetDefaults": {
  "*": [{ "filter": { "executor": "@nx/gradle:gradle" }, "options": { "excludeDependsOn": false } }]
}
```

## Note for Windows

`@nx/gradle` writes input patterns with backslashes on Windows, so source changes in `app` do not invalidate
the cache. Run `./nx reset --only-cache` before step 1 when you repeat the steps locally.
