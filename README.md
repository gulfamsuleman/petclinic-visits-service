# PetClinic Visits Service

REST service for veterinary visit records in the [Spring PetClinic](https://github.com/spring-petclinic/spring-petclinic-microservices) demo.

## Run locally

Requirements: Java 17+.

```bash
./mvnw spring-boot:run
```

The service listens on **port 8082** (HSQLDB in-memory). Health: `http://localhost:8082/actuator/health`.

## Tests

```bash
./mvnw -q -B test
```

## Origin and license

Extracted from [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) (Apache License 2.0). See [LICENSE](LICENSE).