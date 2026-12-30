# jvm-memcached-tool
[![Maven Central](https://img.shields.io/maven-central/v/io.github.yuokada/jvm-memcached-tool.svg)](https://central.sonatype.com/artifact/io.github.yuokada/jvm-memcached-tool)
[![Maven Central Last Update](https://img.shields.io/maven-central/last-update/io.github.yuokada/jvm-memcached-tool)](https://central.sonatype.com/artifact/io.github.yuokada/jvm-memcached-tool)
[![javadoc](https://javadoc.io/badge2/io.github.yuokada/jvm-memcached-tool/javadoc.svg)](https://javadoc.io/doc/io.github.yuokada/jvm-memcached-tool)

<!--
![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yuokada/jvm-memcached-tool?link=https%3A%2F%2Fcentral.sonatype.com%2Fartifact%2Fio.github.yuokada%2Fjvm-memcached-tool)
-->
This is a practice project to learn how to use Quarkus, the Supersonic Subatomic Java Framework, with Picocli.

- [Command Mode with Picocli \- Quarkus](https://quarkus.io/guides/picocli)
  - [Command Mode Applications \- Quarkus](https://quarkus.io/guides/command-mode-reference)
- [picocli \- a mighty tiny command line interface](https://picocli.info/)

original: [scripts/memcached-tool](https://github.com/memcached/memcached/blob/1b3b8555734f9b7b8d979924c7f8d6cf82194ba8/scripts/memcached-tool)

## Prerequisite

- JDK 17

## Build

```shell
$ ./mvnw clean package

# the below jar is an executable jar. Please rename it if necessary.
$ ls target/memcached-tool.jar
target/memcached-tool.jar
```

## Run

```shell
$ java -jar target/memcached-tool.jar
Usage: memcached-tool [-hvV] [--host=<configEndpoint>] [-p=<clusterPort>]
                      [COMMAND]
Simple tool to handle memcached
  -h, --help
      --host=<configEndpoint>
                             Cluster hostname.
                               Default: localhost
  -p, --port=<clusterPort>   Cluster port number.
                               Default: 11211
  -v, --verbose              Enable verbose mode.
  -V, --version              print version information and exit
Commands:
  display        Display slab statistics
  generate, gen  Generate items on memcached!
  dump
  keys
  stats          Perform stats command. Pass an optional extra argument
                   (items/settings/sizes)
  sizes          Display item size histogram
  flush          Flush items on memcached
```

### Subcommands

| Command | Description | Options |
|---------|-------------|---------|
| `display` | Display slab class statistics | `-j, --json` — output as JSON |
| `generate`, `gen` | Write random items to memcached | `-s, --size` — item size in bytes (0 = random); `-j, --json` — output as JSON |
| `dump` | Dump all item key-value pairs | `-l, --limit` — max keys to dump (0 = no limit) |
| `keys` | Dump all keys | `-l, --limit` — max keys to dump (0 = no limit) |
| `stats [extra]` | Run `stats` command; optional scope: `items`, `settings`, `sizes` | `-j, --json` — output as JSON |
| `sizes` | Display item size histogram | `-j, --json` — output as JSON |
| `flush` | Flush (delete) all items on the server | — |

## Development

### Run Memcached with Docker

To spin up a local Memcached instance quickly, start the official Docker image:

```shell
$ docker run -d --rm --name memcached \
    -p 11211:11211 \
    memcached:1.6.32-alpine

# Verify the instance via the stats command
$ java -jar target/memcached-tool.jar stats --host localhost --port 11211
```

### 📦 Releasing jvm-memcached-tool to Maven Central

The [Publish to Maven Central workflow](.github/workflows/central-publish.yml) publishes signed releases when a numeric release tag such as `0.5.0` is pushed. The tag must match the version in `pom.xml` at that commit.

Configure the repository's GitHub Actions secrets `CENTRAL_USERNAME` and `CENTRAL_PASSWORD` with a [Sonatype Central Portal](https://central.sonatype.com/) user token for the project namespace. Configure `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE` for artifact signing. The workflow generates `settings.xml` with the `central-portal` server ID. Your local `~/.m2/settings.xml` needs no publishing credentials for release preparation.

From an up-to-date `master` checkout, choose the release version and prepare its commit and tag.

```sh
release_version=0.5.0
./mvnw -B -DreleaseVersion="$release_version" release:prepare
git push --atomic origin master "refs/tags/$release_version"
```

GitHub Actions handles `deploy` and waits for Maven Central to report the release as published. Running `release:perform` locally would submit the same version again. If a workflow fails after uploading its bundle, check the deployment status in Central Portal before retrying.

## References

- [memcached - Official Image | Docker Hub](https://hub.docker.com/_/memcached)
- [Testcontainers for Java](https://java.testcontainers.org/)
  - [Jupiter / JUnit 5 - Testcontainers for Java](https://java.testcontainers.org/test_framework_integration/junit_5/)
