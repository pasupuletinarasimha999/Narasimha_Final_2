# Apache Maven Quick Reference

Java build automation and dependency management tool driven by `pom.xml` (Project Object Model).

---

## 1. Essential CLI Commands

```bash
mvn -v                                       # check Maven & JDK version
mvn archetype:generate                       # scaffold new project from template
mvn clean compile                            # clean target/ and compile source
mvn clean test                               # run unit tests
mvn test -Dtest=MyTestClass#myMethod         # run a single test method
mvn clean package -DskipTests                # build JAR/WAR without running tests
mvn clean install -Dmaven.test.skip=true     # skip compiling & running tests, install to ~/.m2
mvn clean deploy                             # publish artifact to remote repo
mvn dependency:tree                          # inspect dependency hierarchy & conflicts
mvn help:effective-pom                       # view merged final POM (with parent/super POM)
mvn versions:set -DnewVersion=2.0.0          # bump project version
./mvnw clean package                         # use Maven Wrapper (no global Maven needed)
```

---

## 2. Core Concepts & GAV Coordinates

- **POM (`pom.xml`)**: XML configuration defining coordinates, dependencies, plugins, and build settings.
- **GAV**: Uniquely identifies an artifact via `groupId`, `artifactId`, `version`, and `packaging` (`jar`, `war`, `pom`).
- **Repositories**:
  - **Local**: `~/.m2/repository` on the developer/runner machine.
  - **Central**: `https://repo.maven.apache.org/maven2`.
  - **Remote / Private**: Internal Nexus/Artifactory/CodeArtifact configured in `pom.xml` or `settings.xml`.

---

## 3. Build Lifecycles

- **`clean`**: Cleans previous build outputs (`pre-clean`, `clean`, `post-clean`).
- **`site`**: Generates project documentation (`site`, `site-deploy`).
- **`default` (build) phases in order**:
  1. `validate` — check project structure
  2. `compile` — compile source code into `target/classes`
  3. `test` — run unit tests
  4. `package` — create JAR/WAR in `target/`
  5. `verify` — run integration checks
  6. `install` — copy artifact into local `~/.m2/repository`
  7. `deploy` — upload artifact to remote repository

---

## 4. Dependency Scopes & Exclusions

| Scope | Compile Classpath | Runtime Classpath | Test Classpath | Typical Use |
| :--- | :---: | :---: | :---: | :--- |
| `compile` (default) | Yes | Yes | Yes | Core libraries |
| `provided` | Yes | No | Yes | Container-provided APIs (e.g., Servlet API) |
| `runtime` | No | Yes | Yes | JDBC drivers (e.g., MySQL connector) |
| `test` | No | No | Yes | Test frameworks (JUnit, Mockito) |
| `system` | Yes | Yes | Yes | Local JAR via `<systemPath>` (avoid if possible) |

### Dependencies & Excluding Transitive Dependencies

```xml
<dependencies>
  <dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.14.0</version>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.2.5</version>
    <exclusions>
      <exclusion>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-logging</artifactId>
      </exclusion>
    </exclusions>
  </dependency>
</dependencies>
```

---

## 5. Multi-Module Projects, Parent POM & BOM

- **`<parent>`**: Inherits plugins, properties, and dependencies from a parent POM.
- **`<dependencyManagement>` / BOM**: Centralizes dependency versions across modules without forcing every module to include them (`<packaging>pom</packaging>`).

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.2.5</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

---

## 6. Compiler Java Version, Profiles & Plugins

```xml
<properties>
  <maven.compiler.source>17</maven.compiler.source>
  <maven.compiler.target>17</maven.compiler.target>
</properties>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.13.0</version>
    </plugin>
  </plugins>
</build>

<profiles>
  <profile>
    <id>prod</id>
    <properties>
      <env>production</env>
    </properties>
  </profile>
</profiles>
```

Activate a profile: `mvn clean package -Pprod`. Install a local JAR manually:

```bash
mvn install:install-file -Dfile=/path/to/lib.jar \
  -DgroupId=org.example -DartifactId=my-lib -Dversion=1.0 -Dpackaging=jar
```

> Use `maven-gpg-plugin` to sign released artifacts with GPG keys before publishing to Maven Central.
---

## 7. Private Repository Auth, Password Encryption & Proxies

1. Declare the repository in `pom.xml`:
   ```xml
   <repositories>
     <repository>
       <id>my-private-repo</id>
       <url>https://repo.mycompany.com/maven2</url>
     </repository>
   </repositories>
   ```
2. Encrypt passwords so plaintext secrets aren't stored in `~/.m2/settings.xml`:
   ```bash
   mvn --encrypt-master-password           # put output in ~/.m2/settings-security.xml
   mvn --encrypt-password my-secret-pass   # put output in ~/.m2/settings.xml
   ```
3. `~/.m2/settings-security.xml` & `~/.m2/settings.xml`:
   ```xml
   <!-- settings-security.xml -->
   <settingsSecurity>
     <master>{encrypted-master-password}</master>
   </settingsSecurity>
   ```
   ```xml
   <!-- settings.xml -->
   <settings>
     <servers>
       <server>
         <id>my-private-repo</id>
         <username>ci-user</username>
         <password>{encrypted-password}</password>
       </server>
     </servers>
     <proxies>
       <proxy>
         <id>corp-proxy</id>
         <active>true</active>
         <protocol>http</protocol>
         <host>proxy.example.com</host>
         <port>8080</port>
       </proxy>
     </proxies>
   </settings>
   ```

> Configure specific JDKs via `JAVA_HOME` or `~/.m2/toolchains.xml`.

---

## 8. Custom Lifecycle Plugin (Overview)

1. Generate plugin: `mvn archetype:generate -DgroupId=com.example -DartifactId=custom-lifecycle-plugin -DarchetypeArtifactId=maven-archetype-plugin`.
2. Define lifecycle phases in `META-INF/plexus/components.xml` (`LifecycleMapping`).
3. Implement a Mojo class extending `AbstractMojo` annotated with `@Mojo(name = "custom-goal")`.
4. Build with `mvn clean install` and reference it with `<extensions>true</extensions>` in the consumer `pom.xml`.
