# eTap Job Portal Backend

A Spring Boot backend for a job portal. It includes user and company registration and login, company updates, and vacancy creation and listing. The application persists user, company, and vacancy entities through Spring Data JPA and PostgreSQL.

## Architecture

`AuthController` exposes the HTTP endpoints. Service classes handle authentication and entity operations, MapStruct maps vacancy DTOs to entities, and repositories handle persistence. Spring Security uses a JWT filter that reads the `Authorization: Bearer …` header. The active security configuration permits the registration and login routes and requires authentication for other requests.

The repository also contains an AWS S3 upload service. The vacancy upload call is currently commented out, so the active vacancy creation endpoint accepts JSON. Company-scoped vacancy ownership, job applications, and vacancy filters are outside the verified API documented here.

## Local setup

Use Java 17 and a local PostgreSQL database. The repository includes the Maven Wrapper. From the repository root, set the Spring Boot datasource and JWT configuration using local values:

```bash
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/etap'
export SPRING_DATASOURCE_USERNAME='etap_local'
export SPRING_DATASOURCE_PASSWORD='<local-database-password>'
export JWT_SECRET='<local-development-signing-secret>'
bash ./mvnw spring-boot:run
```

Create the database and user before starting the application. The S3 service references `aws.accessKeyId`, `aws.secretKey`, `aws.region`, and `aws.s3.bucket`. Supply configuration through a local override as needed. Keep credentials outside version control.

## HTTP API

The controller’s class-level prefix is `/auth`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/user/register` | Register a user |
| POST | `/auth/user/login` | Sign in as a user |
| POST | `/auth/company/register` | Register a company |
| POST | `/auth/company/login` | Sign in as a company |
| PATCH | `/auth/company/update` | Update a company |
| POST | `/auth/company/addVacancy` | Create a vacancy from a JSON body |
| GET | `/auth/auth/vacancies` | List vacancies under the current controller mapping |

The user login method accepts form parameters:

```bash
curl --request POST http://localhost:8080/auth/user/login \
  --data-urlencode 'userEmail=developer@example.com' \
  --data-urlencode 'userPassword=<local-test-password>'
```

Set `ETAP_TOKEN` to the JWT from a successful local login before requesting the vacancy list:

```bash
curl http://localhost:8080/auth/auth/vacancies \
  --header "Authorization: Bearer $ETAP_TOKEN"
```

## Tests

Run `bash ./mvnw test` with the applicable local test configuration. Test sources live under `src/test/`.
