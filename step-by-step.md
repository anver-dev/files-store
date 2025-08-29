# API Migration — Narrative Step-by-Step

> Goal: prepare the repo, document the API, wire deployment for **Carbon V3**, and validate in a lower environment.

---

## Prerequisites (once)

* You have repo access and can push branches / open MRs.
* Java/Spring Boot project builds locally.
* Carbon V3 credentials and target environment(s) are available.
* SonarQube project key is created (or you have permissions to create it).

---

## Step 1 — Create the base folders

**Action**

1. In the project root, add the folders:

   ```
   docs/
   docs/postman/
   docs/launcher/
   docs/backend/
   shp/
   src/main/resources/   (if not present)
   src/main/api/         (IADP lives here)
   ```

**Why**
This establishes a predictable layout for local runs, documentation, and deployment.

**Quick check**
`tree -L 2` shows the folders above.

---

## Step 2 — Add the Postman collection

**Action**

1. Export or create a **Postman** collection that covers your API endpoints and environments.
2. Save it as `docs/postman/<api-name>-postman-collection.json`.
3. Document the structure and intended usage in a short `README.md` inside `docs/postman`, and include your org reference:

   * Reference: *\[insert link to your standard Postman structure]*.

**Why**
Gives QA and developers a repeatable way to test.

**Quick check**
Open the collection in Postman and run the smoke folder without edits.

---

## Step 3 — Add the local launcher

**Action**

1. Create `docs/launcher/launcher.xml` with the properties needed to run locally (ports, profiles, secrets via env vars).
2. Keep secrets out of source; reference them via `${ENV_VAR}`.

**Example (simplified)**

```xml
<!-- docs/launcher/launcher.xml -->
<launcher>
  <profile>local</profile>
  <javaOpts>-Xms256m -Xmx512m</javaOpts>
  <env>
    <var name="SPRING_PROFILES_ACTIVE" value="local"/>
    <var name="BE_BASE_URL" value="http://localhost:8081"/>
  </env>
</launcher>
```

**Quick check**
`mvn spring-boot:run -Dspring-boot.run.profiles=local` starts and `/actuator/health` returns UP.

---

## Step 4 — Document the Backend (BE) integration

**Action**

1. In `docs/backend/README.md`, describe:

   * BE base URL(s) per environment
   * Auth mechanism(s)
   * Timeouts / retries
   * Any service contracts
2. If applicable, add example config:

   ```properties
   # application-local.properties
   be.base-url=http://localhost:8081
   be.connect-timeout=3000
   be.read-timeout=5000
   ```

**Why**
Future maintainers can run locally and understand dependencies fast.

---

## Step 5 — Prepare the `shp/app.yaml` (Carbon V3)

**Action**

1. Create `shp/app.yaml` with the required Carbon V3 fields.

**Example**

```yaml
# shp/app.yaml
app:
  name: example-api
  version: v1
  runtime: carbonV3
  replicas: 2
  environment: dev
  resources:
    cpu: "500m"
    memory: "512Mi"
  ingress:
    enabled: true
    path: /example-api
  env:
    - name: SPRING_PROFILES_ACTIVE
      value: dev
    - name: BE_BASE_URL
      valueFrom: secret: be-base-url
```

**Quick check**
YAML validates (`yamllint shp/app.yaml`) and matches your platform’s schema.

---

## Step 6 — Define operations in `shp/DeployConfigStructure.yaml`

**Action**

1. List **operation files** your API requires.
2. Ensure those operation files exist in your **operations** organization/repo.
3. Add direct links so reviewers can verify quickly.

   * GitHub reference: *\[insert operations org/repo link]*.

**Example**

```yaml
# shp/DeployConfigStructure.yaml
operations:
  - name: listCustomers
    file: ops/customer/listCustomers.yaml
    source: https://github.com/<org-ops>/ops/customer/listCustomers.yaml
  - name: createCustomer
    file: ops/customer/createCustomer.yaml
    source: https://github.com/<org-ops>/ops/customer/createCustomer.yaml
```

**For SAPIs (mandatory)**

* [Operation A](insert_link)
* [Operation B](insert_link)
* [Operation C](insert_link)

**Quick check**
Every `source` link opens and the file exists; names match exactly.

---

## Step 7 — Add logging: `src/main/resources/logback-customize.xml`

**Action**

1. Create `logback-customize.xml` with sensible defaults for local/dev and rollovers for prod.

**Example (compact)**

```xml
<configuration>
  <property name="LOG_PATH" value="${LOG_PATH:-logs}"/>

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_PATH}/app.log</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <fileNamePattern>${LOG_PATH}/app.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
      <maxHistory>7</maxHistory>
    </rollingPolicy>
    <encoder>
      <pattern>%d %-5level %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="FILE"/>
  </root>
</configuration>
```

**Quick check**
Run locally and verify `logs/app.log` gets entries; prod rotates daily.

---

## Step 8 — Configure SonarQube: `sonar_project.properties` (root)

**Action**

1. Add the file with your project key and common settings.

**Minimal example**

```properties
sonar.projectKey=example-api
sonar.projectName=Example API
sonar.sources=src
sonar.tests=src/test
sonar.java.binaries=target/classes
sonar.sourceEncoding=UTF-8
```

**Optional (useful filters)**

```properties
sonar.exclusions=**/generated/**,**/*TestUtils.java
sonar.coverage.exclusions=**/*Application.java,**/*Config.java
```

**Quick check**
`sonar-scanner` (or CI job) completes and the project appears in Sonar with a quality gate.

---

## Step 9 — Place IADP files under `src/main/api`

**Action**

1. Put all **IADP** definition files (API contracts/specs) under `src/main/api`.
2. If you have an internal standard, link it here:

   * IADP reference: *\[insert link to IADP standard]*.

**Quick check**
`src/main/api` contains your spec files; CI packaging includes them.

---

## Step 10 — Local smoke test

**Action**

1. Start BE stubs or point to a dev BE.
2. Run the API locally:

   ```bash
   mvn clean package
   java -jar target/*.jar --spring.profiles.active=local
   ```
3. Import the Postman collection from `docs/postman` and run the **Smoke** folder.

**Quick check**
All smoke tests pass; logs show expected traffic to BE.

---

## Step 11 — Commit and open a Merge Request

**Action**

```bash
git checkout -b chore/api-migration-foundation
git add docs/ shp/ src/main/resources/logback-customize.xml sonar_project.properties src/main/api/
git commit -m "chore: add migration folders, Carbon V3 configs, logging, Sonar, IADP"
git push -u origin chore/api-migration-foundation
```

Open an MR; in the description, link:

* Postman reference
* Operations repo
* IADP standard

**Quick check**
Reviewers can click through every link and reproduce local run.

---

## Step 12 — Deploy to a lower environment (Carbon V3)

**Action**

1. Ensure your pipeline picks up `shp/app.yaml` and `shp/DeployConfigStructure.yaml`.
2. Trigger the deployment (push to main or manual, depending on your pipeline).

**Quick check**
Deployment completes; the ingress route responds to `/actuator/health`.

---

## Step 13 — Post-deploy validation

**Action**

1. Hit the API health endpoint and one functional endpoint using Postman.
2. Check logs in the platform (and in your pod/file) to confirm expected behavior.
3. If applicable, verify operation files were applied (look for the platform’s success events).

**Done when**
Health is **UP**, core flows pass, and logs are clean (no repeated WARN/ERROR).

---

## Appendix — Snippets you can reuse

**`shp/app.yaml`** (template)

```yaml
app:
  name: <your-api-name>
  version: v1
  runtime: carbonV3
  replicas: 2
  environment: <dev|qa|prod>
  resources:
    cpu: "500m"
    memory: "512Mi"
  ingress:
    enabled: true
    path: /<your-path>
  env:
    - name: SPRING_PROFILES_ACTIVE
      value: <dev|qa|prod>
```

**`shp/DeployConfigStructure.yaml`** (template)

```yaml
operations:
  - name: <operation-name-1>
    file: <path-in-ops-repo>
    source: https://github.com/<org-ops>/<repo>/<path>
  - name: <operation-name-2>
    file: <path-in-ops-repo>
    source: https://github.com/<org-ops>/<repo>/<path>
```

**`src/main/resources/logback-customize.xml`** (from Step 7)

**`sonar_project.properties`** (from Step 8)
