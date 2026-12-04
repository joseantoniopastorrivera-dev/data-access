<!-- markdownlint-disable-file MD025 MD036 -->
# ⚡ Resumen exprés · Acceso a Datos · UT1 + UT2

> Lectura de 10-15 min. Lo **negrita** es lo que más cae. Las cajas ▶ se despliegan si quieres ver el código; puedes saltártelas.
> Ve marcando tu avance:

- [ ] [UT1.1 Ficheros, flujos y excepciones](#ut11--ficheros-flujos-y-excepciones)
- [ ] [UT1.2 Serialización](#ut12--serialización-de-objetos)
- [ ] [UT1.3 JSON y XML](#ut13--formatos-de-intercambio-json-y-xml)
- [ ] [UT1.4 Parsers: DOM, SAX, JAXB](#ut14--analizadores-dom-sax-y-jaxb)
- [ ] [UT1.5 XPath](#ut15--xpath)
- [ ] [UT1.6 Conversión XML ↔ JSON](#ut16--conversión-xml--json)
- [ ] [UT2.1 Fundamentos JDBC](#ut21--fundamentos-de-jdbc)
- [ ] [UT2.2 Statement / Prepared / Callable](#ut22--sentencias)
- [ ] [UT2.3 ResultSet y metadatos](#ut23--resultset-y-metadatos)
- [ ] [UT2.4 Transacciones](#ut24--transacciones)
- [ ] [Chuleta final](#-chuleta-final-los-números-y-trampas)

---

# UT1 · Ficheros y formatos de intercambio

## UT1.1 · Ficheros, flujos y excepciones

### `File` (java.io)

- Es una **abstracción de la ruta**, **no** el fichero en sí.
- Métodos: `exists()`, `createNewFile()`, `delete()`, `mkdir()`, `listFiles()`, `getAbsolutePath()`.

### Acceso secuencial vs aleatorio

| | Secuencial | Aleatorio |
| --- | --- | --- |
| Cómo | De principio a fin, en orden | Salta a una posición (`seek`) |
| Clases | Reader/Writer, InputStream/OutputStream | **`RandomAccessFile`** |
| Cuándo | Lo más común y sencillo | Modificar registros concretos de binarios grandes |

### `RandomAccessFile`

- Modos: **`"r"`** (solo lectura) y **`"rw"`** (lectura/escritura; **crea el fichero si no existe**). No hay modo `"w"`.
- Puntero: `seek(pos)` (en **bytes**), `getFilePointer()`, `length()`, `setLength(n)` (trunca o amplía; `setLength(0)` vacía).
- Escribe en **binario**: `writeInt` 4 B · `writeDouble` 8 B · `writeBoolean` 1 B · `writeChar` 2 B · **`writeUTF` = 2 B de longitud + caracteres**.
- Hay que leer **en el mismo orden y tipo** en que se escribió.
- Saltar al registro *n*: `seek((n-1) * tamRegistro)` → **solo funciona si todos los registros miden lo mismo** (por eso nombres de longitud fija con `writeChars`).

| Tipo | byte | short | char | int | long | float | double | boolean (RAF) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bytes | 1 | 2 | 2 | **4** | 8 | 4 | **8** | 1 |

> `writeInt(123)` → `00 00 00 7B` (4 B) · `writeUTF("123")` → `00 03 31 32 33` (5 B) · `FileWriter.write("123")` → `31 32 33` (3 B, legible).

### Flujos de bytes vs de caracteres

| | **Bytes** | **Caracteres** |
| --- | --- | --- |
| Clase base | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| Unidad | 1 byte (8 bits) | 1 carácter (16 bits, Unicode) |
| Para | **Binarios**: imagen, audio, PDF, ejecutables | **Texto**: .txt, .csv, .xml, .json |
| Básicas | `FileInputStream`, `FileOutputStream` | `FileReader`, `FileWriter` |
| Con buffer | `BufferedInputStream/OutputStream` | `BufferedReader/Writer` |
| Especiales | `DataInput/OutputStream` (primitivos), `ByteArray...` (memoria), `ObjectInput/OutputStream` (objetos) | `PrintWriter` (`print/println/printf`), `CharArray...`, `StringReader/Writer` |
| Conversión | Ninguna, bytes "en crudo" | Convierte bytes ↔ Unicode |

- **Nunca** Reader/Writer con binarios: la conversión a caracteres corrompe un PNG/PDF.
- `read()` devuelve **-1** al final. `BufferedReader.readLine()` devuelve **`null`** al final (y la línea **sin** salto).
- **Append**: `new FileWriter(f, true)` / `new FileOutputStream(f, true)`. Sin `true` → **sobrescribe**.
- Los `Buffered...` son **decoradores**: envuelven otro flujo, reducen accesos a disco. `flush()` vacía el buffer.
- `DataOutputStream`: guarda primitivos en binario portable; se leen con `DataInputStream` en el mismo orden.
- `ByteArrayOutputStream.toByteArray()` devuelve todo lo escrito (no toca disco).

### NIO.2 (`java.nio.file`, **desde Java 7**)

- **`Path`** sustituye a `File` (se obtiene con `Paths.get(...)` / `Path.of(...)`).
- **`Files`**: métodos estáticos → `createFile`, `createDirectory`, `delete`, `copy`, `move`, `exists/notExists`, `isDirectory`, `readAllLines`, `write`, `lines` (stream).
- **`DirectoryStream`**: recorre un directorio **sin cargarlo todo en memoria**.
- **`Files.walkFileTree()` + `SimpleFileVisitor`**: recorrido **recursivo** del árbol.

### Excepciones

- Son **checked** (comprobadas). Jerarquía: **`IOException`** → `FileNotFoundException`, `EOFException`, `UnsupportedEncodingException`.
- Tres formas: **try-catch(-finally)** (finally se ejecuta siempre), **try-with-resources** (Java 7, recomendado; el recurso debe implementar **`AutoCloseable`**; varios separados por `;`), y **propagar con `throws`**.
- Buenas prácticas: try-with-resources, mensajes claros, no capturar `Exception` genérica, registrar (log).

---

## UT1.2 · Serialización de objetos

- **Serializar** = objeto → bytes. **Deserializar** = bytes → objeto.
- `ObjectOutputStream.writeObject(obj)` / `ObjectInputStream.readObject()` → devuelve `Object`, **hay que hacer cast**. Lanza `IOException` **y `ClassNotFoundException`**.
- La clase debe implementar **`Serializable`** (interfaz **marcador**, sin métodos). Todos sus atributos deben ser serializables.
- **`transient`**: el atributo **no se guarda**; al deserializar queda a su valor por defecto (`null`, `0`, `false`). Ej.: password, Socket.

### Varios objetos

| | Opción A: sueltos | Opción B: colección |
| --- | --- | --- |
| Escribir | Un `writeObject` por objeto | Un solo `writeObject(lista)` |
| Leer | `while(true)` hasta **`EOFException`** | Un `readObject()` + cast a `List` |
| Bueno para | Logs, streaming, grandes volúmenes | Persistir listas completas, código más limpio |

### La cabecera `AC ED 00 05`

- Cada `ObjectOutputStream` **nuevo** escribe una cabecera (`STREAM_MAGIC` + `STREAM_VERSION`).
- Reabrir en append con otro `ObjectOutputStream` mete una 2.ª cabecera a mitad → al leer: **`StreamCorruptedException`**.
- Soluciones: **Patrón A** (un único flujo abierto durante toda la escritura) o **Patrón B** (subclase que sobrescribe **`writeStreamHeader()`** con `reset()` para las siguientes escrituras).

### `serialVersionUID`

- "DNI" de la clase. Si **no** se declara, Java lo calcula de la estructura → cualquier cambio en la clase rompe la lectura con **`InvalidClassException`**.
- Si se declara (`private static final long serialVersionUID = 1L;`), los cambios **compatibles** (añadir campos) siguen leyéndose; los campos nuevos quedan por defecto.
- Para interoperar con otros lenguajes → mejor JSON/XML.

---

## UT1.3 · Formatos de intercambio: JSON y XML

Formatos de intercambio = **legibles**, **independientes del lenguaje** y **multiplataforma** (frente a la serialización binaria, propietaria).

### JSON

- Pares **clave-valor**. Tipos: cadena, número, booleano, `null`, array `[]`, objeto `{}`.
- Ligero; el formato de las **APIs REST**. **No admite comentarios ni atributos**.
- **Java no lo soporta de forma nativa** → librerías externas (dependencia Maven):

| Librería | Clases clave | Para |
| --- | --- | --- |
| **org.json** | `JSONObject` (`put`, `getString`, **`optString` no lanza excepción**, `toString`), `JSONArray` (`put`, `length`, `getJSONObject(i)`), **`JSONTokener`** (`nextValue()`) | Didáctico, proyectos pequeños; todo a mano |
| **Gson** (Google) | `Gson` (**`toJson`**, **`fromJson(json, Clase.class)`**), `GsonBuilder` (`setPrettyPrinting`, `registerTypeAdapter`) | Pequeños/medianos; conversión automática |
| **Jackson** (FasterXML) | **`ObjectMapper`** (`writeValue`, `readValue`), `ObjectWriter` (`writerWithDefaultPrettyPrinter`), **`TypeReference<T>`** (colecciones genéricas) | Empresarial; **integrado en Spring Boot**; JSON, XML, YAML; más rápido |

- Gson **no** entiende `LocalDate` → **adaptador** (`JsonSerializer<T>` + `JsonDeserializer<T>`) registrado con `registerTypeAdapter`.
- Jackson con fechas → **`registerModule(new JavaTimeModule())`** (módulo `jackson-datatype-jsr310`).
- Colecciones genéricas: Gson `TypeToken<List<X>>(){}` · Jackson `new TypeReference<List<X>>(){}`.

**Python**: módulo `json` estándar (sin instalar). `dumps`/`loads` → **s = string**; `dump`/`load` → **fichero**. `indent=4` = pretty print.

### XML

- Lenguaje de **marcado jerárquico** con etiquetas y atributos. Más verboso que JSON, pero con **validación formal** y **namespaces**. Todo su contenido es texto.

| **Bien formado** | **Válido** |
| --- | --- |
| Cumple la **sintaxis**: una sola raíz, etiquetas bien cerradas y anidadas, atributos entre comillas | Bien formado **+** cumple un esquema (**DTD** o **XSD**) |

- **DTD**: más antigua, **no tipa** datos (`#PCDATA` = texto, `CDATA` en atributos, `+` = 1..n, `#REQUIRED` = obligatorio).
- **XSD** (XML Schema): moderna, **con tipos**, namespaces, patrones y rangos.
- Todo XML válido está bien formado; no al revés.

---

## UT1.4 · Analizadores: DOM, SAX y JAXB

Un **parser** lee el XML, **comprueba que está bien formado** y da acceso estructurado. **DOM y SAX vienen en el JDK**; JAXB no (desde Java 11).

| | **DOM** | **SAX** | **JAXB (binding)** |
| --- | --- | --- | --- |
| Modelo | **Árbol** completo en memoria | **Eventos**, secuencial | **Objetos** Java anotados |
| Memoria | Alta | **Baja** | Media |
| Acceso | Aleatorio, se puede volver atrás | **Solo hacia delante** | Por objetos |
| Modifica XML | **Sí** (lectura y escritura) | **No** (solo lectura) | Indirecto (editas objetos y reescribes) |
| Ideal | XML pequeños/medianos que se editan; XPath | **XML enormes**, logs, lectura rápida | Modelo de dominio estable, importar/exportar |

### DOM (`org.w3c.dom`)

`DocumentBuilderFactory` → `DocumentBuilder` → **`Document`** (`builder.parse(file)`) → `doc.getDocumentElement().normalize()`.

- `Document.getDocumentElement()` (raíz), `getElementsByTagName()` → **`NodeList`** (`getLength()`, `item(i)`).
- `Element`: `getAttribute`, `setAttribute`, `getTextContent`, `setTextContent`, `getTagName`.
- `Node`: `getNodeName`, `getNodeType`, `getParentNode`, `getChildNodes`.
- Tipos de nodo: `ELEMENT_NODE` = **1**, `ATTRIBUTE_NODE` = 2, `TEXT_NODE` = **3**, `COMMENT_NODE` = 8, `DOCUMENT_NODE` = **9**.
- `normalize()` une textos adyacentes y quita nodos vacíos.
- **Escribir a disco**: **`TransformerFactory` → `Transformer.transform(Source, Result)`**.

### SAX (`org.xml.sax`)

`SAXParserFactory` → `SAXParser` → `parse(fichero, handler)`; el **handler hereda de `DefaultHandler`** y sobrescribe:
**`startDocument` → `startElement` → `characters` → `endElement` → `endDocument`**. Los atributos llegan en `Attributes`.

### JAXB / Jakarta XML Binding

- **Unmarshalling** = XML → objetos · **Marshalling** = objetos → XML.
- Flujo: `JAXBContext.newInstance(Clase.class)` → `createUnmarshaller().unmarshal(f)` / `createMarshaller()` + `JAXB_FORMATTED_OUTPUT` + `marshal(obj, f)`.
- Requisito: **constructor sin argumentos obligatorio** (+ getters/setters salvo `XmlAccessType.FIELD`).
- Estaba en el JDK hasta Java 8 (`javax.xml.bind`, JAXB 2.x); **desde Java 11 se quitó** → dependencia externa; hoy **`jakarta.xml.bind`** (JAXB 4.x). **No mezclar** javax y jakarta.

| Anotación | Qué hace |
| --- | --- |
| `@XmlRootElement` | La clase es la **raíz** |
| `@XmlElement` | Campo → **subelemento** |
| `@XmlAttribute` | Campo → **atributo** |
| `@XmlElementWrapper` | Envuelve una lista en una etiqueta contenedora |
| `@XmlAccessorType(FIELD)` | Accede por campos, sin anotar getters |
| `@XmlType(propOrder=…)` | Orden de las etiquetas |
| `@XmlTransient` | **Excluye** el campo |
| `@XmlValue` | El valor es el texto de la etiqueta |
| `@XmlEnum` / `@XmlEnumValue` | Cómo se escribe un enum |
| `@XmlSeeAlso` | Considera subclases |

> Anotaciones = **metadatos** desde **Java 5**; **no son de Jakarta**, son del lenguaje. Por sí solas no ejecutan nada.

---

## UT1.5 · XPath

Lenguaje para **seleccionar** nodos de un XML. **No modifica nada.** Java SE solo soporta **XPath 1.0**.

| Símbolo | Significado |
| --- | --- |
| `/` al inicio | Ruta **absoluta** desde la raíz |
| sin `/` | Ruta **relativa** al nodo actual |
| `//` | **Descendientes** a cualquier nivel |
| `@` | **Atributo** (`@id` ≡ `attribute::id`) |
| `*` / `@*` | Cualquier elemento / atributo |
| `.` / `..` | Nodo actual / padre |
| `[ ]` | **Predicado** (filtro por posición o condición) |

- **Posiciones empiezan en 1**. `last()` = último.
- ⚠️ **`(//producto)[1]`** = el primero **de todo el documento** · **`//producto[1]`** = el primero **de cada grupo de hermanos**.
- Predicados: por posición `[1]`, por hijo `[precio > 100]`, por atributo `[@id='P02']`, combinados `and` / `or` / `not()`, y encadenados `[...][...]`.
- **Ejes**: `child::` (por defecto), `parent::`, `ancestor::`, `descendant::`, `following-sibling::`, `preceding-sibling::`, `attribute::`.
- Funciones 1.0: `count`, `sum`, `floor`, `ceiling`, `round`, `string`, `concat`, `contains`, `starts-with`, `string-length`, `normalize-space`, `position`, `last`, `name`, `local-name`, `boolean`, `not`. División con **`div`**.
- **Solo XPath 2.0**: `ends-with`, `upper-case`, `lower-case`, `max`, `min`, `avg`.
- Comparaciones **sensibles a mayúsculas**. Comillas simples o dobles valen.

### XPath en Java (`javax.xml.xpath`)

DOM cargado (`Document`) → `XPathFactory.newInstance().newXPath()` → **`xpath.evaluate(expr, item, XPathConstants.TIPO)`** → cast.

| Constante | Tipo Java |
| --- | --- |
| `STRING` | `String` |
| `NUMBER` | **`Double`** (count da `3.0`) |
| `BOOLEAN` | `Boolean` |
| `NODESET` | **`NodeList`** |
| `NODE` | `Node` |

- `item` = contexto: el `Document` (desde la raíz) o un `Element` (relativo a él).
- Si se repite la consulta → **`xpath.compile()` → `XPathExpression`** (más eficiente).
- Errores: `XPathExpressionException` (sintaxis), `ClassCastException` (tipo de retorno mal), `NullPointerException` (documento sin cargar).

---

## UT1.6 · Conversión XML ↔ JSON

| | XML | JSON |
| --- | --- | --- |
| Estructura | Etiquetas + atributos | Objetos, arrays, clave-valor |
| Tamaño | Mayor | Menor |
| Tipos | Todo texto | Números, booleanos, null nativos |
| Metadatos | Atributos y comentarios | Ninguno |
| Validación/transformación | DTD/XSD, XSLT | — |
| En Java | DOM, SAX, StAX | Gson, Jackson |

- **Manual**: leer con DOM/SAX/XPath → estructura intermedia (`List<Map<…>>` u objetos) → Gson/Jackson. **Control total**, más código.
- **Automática**: `org.json` **`XML.toJSONObject(xml)`**, Jackson **`XmlMapper`**, o **JAXB + Gson**. Rápida, **menos control**.
- Riesgo: **pérdida de información** (atributos, comentarios, nodos vacíos, contenido mixto, arrays de un solo elemento).

---

# UT2 · Conexión a BD relacionales (JDBC)

## UT2.1 · Fundamentos de JDBC

**JDBC** = API estándar de Java (`java.sql`, `javax.sql`) para conectar con BD relacionales. El **driver** traduce las llamadas JDBC al SGBD → código **portable**.

```mermaid
flowchart LR
  A[Aplicación Java] --> B[API JDBC<br/>Connection, Statement, ResultSet]
  B --> C[Driver JDBC<br/>com.mysql.cj.jdbc.Driver]
  C --> D[(SGBD<br/>MySQL, PostgreSQL, SQLite)]
```

### Embebidos vs independientes

| **Embebido** (SQLite) | **Independiente** (MySQL, PostgreSQL) |
| --- | --- |
| Dentro de la aplicación, **sin servidor** | Servidor accesible por red (localhost/IP) |
| Un único archivo `.db`, sin instalación | Datos gestionados por el servidor |
| Apps pequeñas o portátiles | Cliente-servidor, web, concurrencia |
| **Sin usuario ni contraseña** | Con usuario y contraseña |

Ambos se conectan con **driver tipo 4**; solo cambian la URL y el driver.

### Tipos de driver

| Tipo | Nombre | Camino | Estado |
| --- | --- | --- | --- |
| 1 | JDBC-ODBC Bridge | JDBC → ODBC → SGBD | Obsoleto, **eliminado en Java 8** |
| 2 | Native API | JDBC → librería nativa | Depende del SO |
| 3 | Network Protocol | JDBC → middleware → SGBD | Necesita servidor intermedio |
| **4** | **Pure Java** | JDBC → SGBD directo | **100 % Java, multiplataforma, el estándar** |

| SGBD | Driver | URL |
| --- | --- | --- |
| MySQL | `com.mysql.cj.jdbc.Driver` | `jdbc:mysql://localhost:3306/empresa` |
| PostgreSQL | `org.postgresql.Driver` | `jdbc:postgresql://localhost:5432/empresa` |
| SQLite | `org.sqlite.JDBC` | `jdbc:sqlite:ruta/empresa.db` |

- Por encima de JDBC (no lo sustituyen): **JPA/Hibernate** (ORM, la siguiente unidad), Spring Data JPA, MyBatis.

### Flujo de una operación

1. Registrar driver (`Class.forName(...)`, **implícito** con tipo 4 + Maven)
2. **`DriverManager.getConnection(url, user, pass)`** → `Connection`
3. Crear sentencia
4. Ejecutar: **`executeQuery`** (SELECT) / **`executeUpdate`** (INSERT, UPDATE, DELETE, DDL)
5. Procesar: `while (rs.next())`
6. Cerrar (**try-with-resources**)
7. (Opcional) transacción

Buenas prácticas: try-with-resources, **contraseñas fuera del código** (`db.properties`), driver en el **classpath**.

---

## UT2.2 · Sentencias

```text
Statement
 └── PreparedStatement
      └── CallableStatement
```

| | Creación | Uso |
| --- | --- | --- |
| **Statement** | `con.createStatement()` | SQL **fijo** sin parámetros (DDL, operaciones puntuales). **Concatenar datos = inyección SQL** |
| **PreparedStatement** | `con.prepareStatement(sql)` | SQL **precompilado** con **`?`**. **Evita la inyección SQL** (separa estructura y datos), más rápido si se repite |
| **CallableStatement** | `con.prepareCall("{CALL p(?,?)}")` | **Procedimientos y funciones almacenadas**. Parámetros IN / OUT / INOUT |

| Método | Para | Devuelve |
| --- | --- | --- |
| `execute()` | Cualquier SQL | **`boolean`**: `true` si hay `ResultSet` |
| `executeQuery()` | SELECT | **`ResultSet`** |
| `executeUpdate()` | INSERT/UPDATE/DELETE (y DDL) | **`int`**: nº de filas afectadas |

- `PreparedStatement`: `setInt/setString/setDouble/setDate(pos, valor)`; `clearParameters()` para reutilizar.
- **Los índices empiezan en 1** (los `?`, las columnas y los metadatos).

### CallableStatement

- Procedimiento: `"{CALL nombre(?, ?)}"` · Función: **`"{? = CALL nombre(?)}"`**.
- **IN**: `setXxx(i, v)` · **OUT**: **`registerOutParameter(i, Types.X)` antes de `execute()`**, luego `getXxx(i)` · **INOUT**: `set` + `registerOutParameter` en el **mismo índice**.
- En **funciones** la **posición 1 es el RETURN**; las entradas empiezan en la 2.

<details><summary>▶ Ver ejemplo de los cuatro casos</summary>

```java
// IN
cs = con.prepareCall("{CALL aumentarSalario(?, ?)}");
cs.setInt(1, 30); cs.setDouble(2, 10.0); cs.execute();

// OUT
cs = con.prepareCall("{CALL contarEmpleados(?)}");
cs.registerOutParameter(1, Types.INTEGER); cs.execute(); cs.getInt(1);

// INOUT
cs = con.prepareCall("{CALL doblarNumero(?)}");
cs.setInt(1, 5); cs.registerOutParameter(1, Types.INTEGER); cs.execute(); // 10

// Función: el 1 es el retorno
cs = con.prepareCall("{? = CALL calcularSalarioAnual(?)}");
cs.registerOutParameter(1, Types.DECIMAL); cs.setDouble(2, 1500); cs.execute();
```

</details>

---

## UT2.3 · ResultSet y metadatos

- **`ResultSet`** = **tabla virtual en memoria** con un **cursor**. Empieza **antes de la primera fila** → hay que llamar a `next()` (devuelve `false` al acabar).
- Columnas por **nombre** (`getString("nombre")`) o por **posición desde 1** (`getString(1)`).
- **Por defecto: `TYPE_FORWARD_ONLY` + `CONCUR_READ_ONLY`** (solo avanza, solo lectura).
- Se cambia al crear el Statement: `con.createStatement(tipo, concurrencia)`.

| Desplazamiento | | Concurrencia | |
| --- | --- | --- | --- |
| `TYPE_FORWARD_ONLY` | Solo avanza (defecto) | `CONCUR_READ_ONLY` | Solo lectura (defecto) |
| `TYPE_SCROLL_INSENSITIVE` | Cualquier dirección, **no ve** cambios externos | `CONCUR_UPDATABLE` | Modificar desde el ResultSet |
| `TYPE_SCROLL_SENSITIVE` | Cualquier dirección, **sí ve** cambios | | |

- Movimientos (desplazable): `first()`, `last()`, `absolute(n)`, `beforeFirst()`, `afterLast()`, `getRow()`.
- **Actualizable** exige: **una sola tabla** (sin JOIN/GROUP BY/agregados) + **clave primaria** + `CONCUR_UPDATABLE`.
  - Modificar: `updateXxx(col, v)` + **`updateRow()`**
  - Insertar: **`moveToInsertRow()`** + `updateXxx` + **`insertRow()`** (+ `moveToCurrentRow()`)
  - Borrar: **`deleteRow()`**
- **`ResultSetMetaData`** (`rs.getMetaData()`): estructura del resultado en ejecución, útil en **consultas dinámicas**. `getColumnCount()`, `getColumnName(i)`, `getColumnTypeName(i)`, `getColumnDisplaySize(i)`, `isNullable(i)`, `isAutoIncrement(i)`, `getTableName(i)`.

---

## UT2.4 · Transacciones

**Transacción** = unidad lógica de trabajo **atómica**: **todo o nada** (ej.: transferencia bancaria).

| ACID | |
| --- | --- |
| **A**tomicidad | Se hace todo o nada |
| **C**onsistencia | De un estado válido a otro, respetando restricciones |
| **I**solation (aislamiento) | Las concurrentes no interfieren |
| **D**urabilidad | Lo confirmado es permanente aunque falle el sistema |

### En JDBC (se controla con la `Connection`)

- **`autoCommit = true` por defecto** (cada sentencia se confirma sola).
- Patrón: `setAutoCommit(false)` → operaciones → **`commit()`** · si error → **`rollback()`** en el catch → **restaurar `setAutoCommit(true)`** en el finally (crucial con pools).
- **`Savepoint`**: `sp = con.setSavepoint("X")` → `con.rollback(sp)` deshace **solo lo posterior** a la marca. Para pasos deseables pero no imprescindibles; **no** en operaciones indivisibles.
- Actualización atómica: meter la regla en el UPDATE (`... AND saldo >= ?`); si `executeUpdate()` devuelve **0** → rollback. Evita la carrera de SELECT + UPDATE.
- **Reintentos** solo para errores de concurrencia (**`SQLTransactionRollbackException`**: deadlock, serialización), máx. **2-3** con espera incremental. **Nunca** para errores lógicos (FK, formato).

### Aislamiento: `con.setTransactionIsolation(Connection.TRANSACTION_…)`

| Anomalía | Qué pasa |
| --- | --- |
| **Lectura sucia** | Leo datos **no confirmados** de otra transacción |
| **No repetible** | Una **misma fila** cambia entre dos lecturas mías |
| **Fantasma** | **Aparecen/desaparecen filas** que cumplen mi condición |

| Nivel | Sucia | No repetible | Fantasma | Nota |
| --- | :-: | :-: | :-: | --- |
| `READ_UNCOMMITTED` | ✔ | ✔ | ✔ | Casi nunca en producción |
| `READ_COMMITTED` | ✘ | ✔ | ✔ | **Defecto en PostgreSQL**; el razonable para CRUD |
| `REPEATABLE_READ` | ✘ | ✘ | ✔ | **Defecto en MySQL/InnoDB** |
| `SERIALIZABLE` | ✘ | ✘ | ✘ | Máxima integridad, mínima concurrencia |

(✔ = puede ocurrir · ✘ = evitado). Cada nivel evita **una anomalía más** que el anterior.

---

# 🧠 Chuleta final: los números y trampas

| Dato | Valor |
| --- | --- |
| Fin de `read()` | **-1** |
| Fin de `readLine()` | **`null`** |
| Fin de `readObject()` en bucle | **`EOFException`** |
| `int` / `double` / `writeUTF` | **4** B / **8** B / **2 + n** B |
| Modos RAF | `"r"`, `"rw"` (crea el fichero) |
| Cabecera de serialización | **`AC ED 00 05`** |
| NIO.2 y try-with-resources | **Java 7** |
| Anotaciones | **Java 5** |
| JAXB fuera del JDK | **Java 11** |
| Driver JDBC-ODBC eliminado | **Java 8** |
| Índices en JDBC y XPath | Empiezan en **1** |
| Retorno de función en Callable | Posición **1** |
| `executeUpdate()` | `int` (filas) |
| `execute()` | `boolean` |
| XPath `NUMBER` | `Double` |
| ResultSet por defecto | `FORWARD_ONLY` + `READ_ONLY` |
| autoCommit por defecto | **`true`** |
| Puertos | MySQL **3306** · PostgreSQL **5432** |

**Parejas que se confunden**

- `File` (ruta, java.io) ↔ `Path` + `Files` (NIO.2)
- Bytes (binario) ↔ caracteres (texto)
- `transient` (Java, no se serializa) ↔ `@XmlTransient` (JAXB, no va al XML)
- Bien formado (sintaxis) ↔ válido (esquema DTD/XSD)
- DTD (sin tipos) ↔ XSD (con tipos)
- DOM (árbol, edita) ↔ SAX (eventos, solo lee) ↔ JAXB (objetos)
- Marshalling (objeto → XML) ↔ Unmarshalling (XML → objeto)
- `dumps/loads` (cadena) ↔ `dump/load` (fichero)
- `(//x)[1]` (primero del documento) ↔ `//x[1]` (primero de cada padre)
- Embebido (SQLite, archivo) ↔ independiente (MySQL, servidor)
- Statement (fijo, inyectable) ↔ PreparedStatement (`?`, seguro) ↔ CallableStatement (rutinas)
- `SCROLL_INSENSITIVE` (no ve cambios) ↔ `SCROLL_SENSITIVE` (sí los ve)
- `rollback()` (todo) ↔ `rollback(savepoint)` (parcial)

> ✅ Si has llegado aquí, marca todo arriba y repasa solo la chuleta antes de entrar. ¡Suerte!
