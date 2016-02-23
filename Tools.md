## Entity class generation tool

You can generate entity class from database schema using `jp.sf.amateras.mirage.tool.EntityGen`.

```java
// setup
EntityGen gen = new EntityGen();
gen.setPackageName("jp.sf.amateras.mirage.entity");
gen.setNameConverter(new DefaultNameConverter());
gen.setDialect(new StandardDialect());

// generate
String source = gen.getEntitySource(conn, "BOOK", null, null);
```