# Publishing to Maven Central

`thinreports-java` (the core module) is published to
**Maven Central** via the [Central Portal](https://central.sonatype.com/):

```
io.github.naofum:thinreports-java:2.0.0
```

The `examples` module is not published — it only demonstrates usage.

> Up to 1.0.5 the artifact was distributed via JitPack as
> `com.github.naofum:thinreports-java` (package `com.github.naofum.thinreports`).
> From 2.0.0 both the groupId and the Java package are `io.github.naofum`
> (the namespace verified on Maven Central).

## Automatic publish (recommended)

Publishing is wired to `.github/workflows/publish.yml`:

- Push a version tag → the workflow runs the tests, then deploys the artifact.
- Or trigger it manually from the Actions tab (workflow_dispatch).

```bash
git tag v2.0.0
git push origin v2.0.0
```

### Required repository secrets

| Secret                   | Value                                                      |
|--------------------------|------------------------------------------------------------|
| `CENTRAL_TOKEN_USERNAME` | Central Portal user token — username part                  |
| `CENTRAL_TOKEN_PASSWORD` | Central Portal user token — password part                  |
| `GPG_PRIVATE_KEY`        | ASCII-armored private key (`gpg --armor --export-secret-keys KEYID`) |
| `GPG_PASSPHRASE`         | Passphrase of the GPG key                                  |

Generate the user token at Central Portal → *View Account* → *Generate User Token*.
The public GPG key must be published to a keyserver (e.g. `keys.openpgp.org`).

## Manual publish from a local machine

### 1. Configure `~/.m2/settings.xml`

The `<id>` must match `publishingServerId` in `pom.xml` (`central`):

```xml
<settings>
  <servers>
    <server>
      <id>central</id>
      <username>TOKEN_USERNAME</username>
      <password>TOKEN_PASSWORD</password>
    </server>
  </servers>
</settings>
```

> Do not commit your token. Keep it only in `~/.m2/settings.xml` or a secret store.

### 2. Deploy

```bash
mvn -Prelease -DskipTests deploy
```

The `release` profile attaches `-sources.jar` and `-javadoc.jar`, signs every
artifact with GPG and uploads the bundle to the Central Portal
(`autoPublish=true`, so it is released once validation passes).

## Consuming the published artifact

No extra repository configuration is needed:

```xml
<dependency>
  <groupId>io.github.naofum</groupId>
  <artifactId>thinreports-java</artifactId>
  <version>2.0.0</version>
</dependency>
```

## Notes

- Maven Central does not allow overwriting or deleting a released version.
  Bump the `<version>` in `pom.xml` before re-deploying.
- SNAPSHOT versions are not published by this setup.
