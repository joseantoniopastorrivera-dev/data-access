<p align="center">
  <img src="docs/assets/header.svg" alt="Data Access: AD, 2nd year of DAM, Java, Maven and JDBC" width="100%">
</p>

<p align="center"><b>Coursework for Data Access (AD): files, data exchange formats, JDBC, reusable data access components and ORM.</b></p>

2nd year of DAM (Multiplatform Application Development). The repository holds the theory notes, manuals and practicals of the course, organised by work unit (UT) and by integrating practical.

```text
   UT1             UT2             UT3
 +---------+     +---------+     +------------+
 | files   | --> | JDBC    | --> | reusable   |
 | v1.0    |     | v2.0    |     | components |
 +---------+     +---------+     | v3.0       |
                                 +------------+
       DataStock grows with each unit
```

---

## Getting started

```powershell
gh repo clone joseantoniopastorrivera-dev/data-access
cd data-access/practica-integradora-datastock-v3-0/datastock-ut3-joseantonio-pastorrivera-v3-0
mvn package
mvn test
```

Each DataStock version needs JDK 21 and Maven. Versions 2.0 and 3.0 also need a MySQL database and its connection settings, in environment variables or in a `config/db.properties` copied from `config/db.properties.example`; the version's own `README.md` gives every step. `mvn test` skips the MySQL tests when no server is available.

---

## Units

| Folder | Contents | Key idea |
| --- | --- | --- |
| `ut01-ut1-ficheros-y-formatos-de-intercambio-de-datos/` | Unit notes, the `RandomAccessFile` appendix and one folder per section: `1-1-ficheros/` (NIO, File, RandomAccessFile and bytes, with examples in `ejemplos/`), `1-2-serializacion-deserializacion-objetos/`, `1-3-intercambio-de-datos/`, `1-4-analizadores/` and `1-5-consultas-xpath/` | Files and exchange formats (XML, JSON) persist data without a database |
| `ut02-conexion-a-bases-de-datos-relacionales-jdbc/` | JDBC notes: basics, DML and DDL statements, result processing, transactions, final notes and the unit guide | JDBC connects Java to any relational database through one API |
| `ut03-diseno-y-desarrollo-de-componentes-de-acceso-a-datos/` | Unit notes on data access components | A component hides data access behind a reusable interface |
| `ut04-persistencia-con-orm-hibernate/` | Unit notes and the unit guide for ORM with Hibernate | An ORM maps objects to tables so code stops writing SQL by hand |

---

## DataStock, the integrating practical

| Folder | Unit | What it adds |
| --- | --- | --- |
| `practica-integradora-datastock-v1-0/` | UT1 | A Maven console project (version 1.0) with Gson for JSON, the brief, the submission archive and the test log template |
| `practica-integradora-datastock-v2-0/` | UT2 | Database access with JDBC and MySQL, plus an SQLite demo (`pom.xml`, `src/`, `config/`, `datos/`, `docs/`), the brief, the submission archive and the test log in PDF |
| `practica-integradora-datastock-v3-0/` | UT3 | Two reusable components extracted from v2.0: `LectorProductosJson` (menu option 2) and `ConsultaProductoJdbc` (option 7.5.2), with JUnit 5 tests, the test log and the brief |

Each version is an independent project; its own `README.md` explains how to build and run it.

<details>
<summary><b>Other files</b></summary>

| Path | Contents |
| --- | --- |
| `resumen-teoria-examen-ut1-ut2.md` | Exam summary of UT1 and UT2 theory, in Spanish |
| `recursos/` | Apache Maven appendix for Java projects |
| `docs/assets/header.svg` | README header image |
| `.github/workflows/markdown-lint.yml` | Markdown lint on every pull request and push to `main` |
| `.github/pull_request_template.md` | Pull request template |

</details>

---

## Stack

| Area | Tools |
| --- | --- |
| Language | Java 21, with Maven and JUnit 5 in the practicals |
| Persistence | Text and binary files, serialisation, XML, JSON with Gson, XPath |
| Databases | JDBC with MySQL Connector/J and SQLite, SQL (DDL and DML), transactions |
| ORM | Hibernate (UT4 notes) |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |
