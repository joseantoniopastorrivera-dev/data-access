<p align="center">
  <img src="docs/assets/header.svg" alt="Data Access: AD, 2nd year of DAM, Java, Maven and JDBC" width="100%">
</p>

<p align="center"><b>Coursework for Data Access (AD): files, data exchange formats and relational databases with JDBC.</b></p>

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

## Units

| Folder | Contents |
| --- | --- |
| `ut01-ut1-ficheros-y-formatos-de-intercambio-de-datos/` | Unit notes (`apuntes-acceso-a-datos-ut1-ficheros.pdf`), the `RandomAccessFile` appendix and one folder per section: `1-1-ficheros/` (NIO, File, RandomAccessFile and bytes, with examples in `ejemplos/`), `1-2-serializacion-deserializacion-objetos/`, `1-3-intercambio-de-datos/`, `1-4-analizadores/` and `1-5-consultas-xpath/` |
| `ut02-conexion-a-bases-de-datos-relacionales-jdbc/` | JDBC documentation: basics, DML and DDL statements, result processing, transactions and the unit guide |

---

## DataStock, the integrating practical

| Folder | Unit | What it adds |
| --- | --- | --- |
| `practica-integradora-datastock-v1-0/` | UT1 | Source code (version 1.0), the brief, the submission archives and the test log template |
| `practica-integradora-datastock-v2-0/` | UT2 | Database access with JDBC in a Maven project (`pom.xml`, `src/`, `config/`, `datos/`, `docs/`), the brief (`practica-datastock-ut2.pdf`), the submission archive and the test log in PDF |
| `practica-integradora-datastock-v3-0/` | UT3 | Two reusable components extracted from v2.0: `LectorProductosJson` (menu option 2) and `ConsultaProductoJdbc` (option 7.5.2), with JUnit 5 tests, the test log with evidence and the brief (`practica-datastock-ut3.pdf`) |

Each version is an independent project; its own `README.md` explains how to build and run it.

---

## Stack

| Area | Tools |
| --- | --- |
| Language | Java, with Maven and JUnit 5 in the practicals |
| Persistence | Text and binary files, data exchange formats |
| Databases | JDBC, SQL (DDL and DML), transactions |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Development and documentation |
