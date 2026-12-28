# Book Catalog

Spring Boot project using Maven build profiles.

- dev profile: H2 in-memory database, default
- prod profile: MySQL database

Run dev: `mvn spring-boot:run`

Run prod: `mvn spring-boot:run -Pprod "-Ddb.password=YOUR_PASSWORD"`
