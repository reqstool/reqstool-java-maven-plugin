# reqstool-java-maven-plugin

[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-java-maven-plugin?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-java-maven-plugin/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-java-maven-plugin?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-java-maven-plugin/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-java-maven-plugin?style=for-the-badge&logo=opensourceinitiative)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-java-maven-plugin/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-java-maven-plugin/actions/workflows/build.yml)

Requirements traceability for developers and AI agents, from requirement to code to passing test.

reqstool-java-maven-plugin packages the annotations, dataset and test results of a Maven project into a ZIP artifact that [reqstool](https://reqstool.github.io/reqstool-client/) analyzes.

## Install

Requires JDK 25 or later and Maven 3.9 or later.

Set up the [Java annotations and annotation processor](https://reqstool.github.io/reqstool-java-annotations/installation.html), then add the plugin to your `pom.xml`:

```xml
<plugin>
    <groupId>io.github.reqstool</groupId>
    <artifactId>reqstool-maven-plugin</artifactId>
    <version>VERSION</version>
    <executions>
        <execution>
            <goals>
                <goal>assemble-and-attach-zip-artifact</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <datasetPath>${project.basedir}/docs/reqstool</datasetPath>
        <testResults>
            <testResult>target/surefire-reports/*.xml</testResult>
            <testResult>target/failsafe-reports/*.xml</testResult>
        </testResults>
    </configuration>
</plugin>
```

Replace `VERSION` with the latest release: [![Maven Central](https://img.shields.io/maven-central/v/io.github.reqstool/reqstool-maven-plugin)](https://central.sonatype.com/artifact/io.github.reqstool/reqstool-maven-plugin)

## Example

Put your `requirements.yml` in `docs/reqstool`, then build and check the artifact:

```bash
mvn verify
unzip -q target/reqstool/my-project-1.0.0-reqstool.zip -d target/reqstool/unpacked
reqstool status local -p target/reqstool/unpacked/my-project-1.0.0-reqstool
```

## Documentation

The [reqstool-java-maven-plugin documentation](https://reqstool.github.io/reqstool-java-maven-plugin/) covers installation, usage and every configuration parameter.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
