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

## Ant task

The generation tool is also available as Ant task.

```xml
<project name="Mirage EntityGen" basedir="." default="gen_entity">

 <target name="gen_entity">

   <path id="class.path">
     <fileset dir="lib">
       <include name="*.jar" />
     </fileset>
   </path>

   <taskdef name="entityGen"
     classname="jp.sf.amateras.mirage.tool.EntityGenTask"
     classpathref="class.path" />

   <entityGen
       driver="org.hsqldb.jdbc.JDBCDriver"
       url="jdbc:hsqldb:mem:mirage_test"
       user="sa"
       password="" />

 </target>

</project>
```