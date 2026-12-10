# reqstool-java-maven-plugin

A Maven plugin with one goal, `assemble-and-attach-zip-artifact` (default phase `verify`), implemented by
`src/main/java/io/github/reqstool/plugins/maven/RequirementsToolMojo.java`. It:

1. Combines the annotation files that the reqstool annotation processors write for main code
   (`requirements_annotations.yml`, the `implementations`) and test code (`svcs_annotations.yml`, the `tests`)
   into one `annotations.yml` in `${project.build.directory}/reqstool`.
2. Zips that with the dataset (`requirements.yml` is mandatory, `software_verification_cases.yml` and
   `manual_verification_results.yml` optional), the test results and a generated `reqstool_config.yml`
   into `<finalName>-reqstool.zip`.
3. Attaches the zip to the project with classifier `reqstool`.

Parameters (`reqstool.skip`, `reqstool.skipAssembleZipArtifact`, `reqstool.skipAttachZipArtifact`,
`reqstool.datasetPath`, `reqstool.testResults`, ...) are `@Parameter` fields on the Mojo.

## Tests

```bash
mvn verify          # unit tests, then the plugin's own reqstool run
mvn test            # unit tests only
```

Needs Java 25+ and Maven 3.9+ (see `CONTRIBUTING.md`). `RequirementsToolMojoTests` is the only test class. It
reaches private Mojo fields and methods by reflection (`setField`, `getDeclaredMethod`), so renaming a field or
method breaks it at runtime, not at compile time.

| Test | SVC | What it checks |
|---|---|---|
| `testCombine` | `SVC_MAVEN_PLUGIN_001` | `combineOutput` over `yml/requirements_annotations.yml` + `yml/svcs_annotations.yml` serialises to exactly `yml/combined_annotations.yml`. |
| `testAssembleZipArtifact` | `SVC_MAVEN_PLUGIN_002` | `assembleZipArtifact` produces `test-project-reqstool.zip` from the `zip/` resources. It only checks that the file exists, not its contents. |
| `testAttachArtifactPassesAssembledZipUnderReqstoolClassifier` | `SVC_MAVEN_PLUGIN_003` | `execute()` calls `attachArtifact(project, "zip", "reqstool", <zip>)`. |
| `testSkip*` (three tests) | `SVC_MAVEN_PLUGIN_004` | `skip`, `skipAssembleZipArtifact` and `skipAttachZipArtifact` each bypass their step. |

## Fixtures

- `src/test/resources/yml/`: inputs and the expected output of `testCombine`.
- `src/test/resources/zip/`: a dataset (`requirements.yml`, `software_verification_cases.yml`,
  `manual_verification_results.yml`, `annotations.yml`) plus surefire and failsafe reports, used by
  `testAssembleZipArtifact`. The test writes `requirements.yml` and the zip into this directory, so
  check `git status` after a run.
- `tests/fixtures/test_project/`: a separate Maven project for manual end-to-end validation. Its `README.md`
  has the steps (`mvn verify`, inspect the zip, `reqstool status local`). Nothing in CI runs it.
- `docs/reqstool/`: this repo's own requirements and SVCs, which the `@SVCs` annotations refer to.

## Regenerating `combined_annotations.yml`

There is no generator. When the merge logic in `combineOutput` changes on purpose, run `testCombine`, take the
actual value from the assertion failure, check it by eye, and paste it into
`src/test/resources/yml/combined_annotations.yml`. The comparison is a byte-for-byte string match, so
trailing newlines and key order matter.

## Conventions

- Tabs for indentation in Java.
- Behaviour changes go through OpenSpec (`openspec/specs/`); see `CONTRIBUTING.md` for setup.
