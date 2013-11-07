mirage 1.2.0 - 8 Sep 2013
--------
- Added enum property type support which contains some internal interface changes.
- Apply Bootstrap theme to the generated Maven site.
- Added ```H2Dialect```.

mirage 1.1.6 and mirage-scala 0.0.5 - 15 Nov 2012
--------
- Small bug fix and improvements about extendabillity.

mirage-scala 0.0.4 - 15 Apr 2012
--------
- SqlManager interface is modified to use generics type parameter to specify the entity class instead of classOf.
- Added ```Pk[T]```, ```Id[T]``` and ```Auto``` to wrap the primary key.
- Default constructor is no longer required in entity case the class.

mirage 1.1.5 - 15 Apr 2012
--------
- Improve: ```DefaultResultEntityCreator``` can find @Column annotation if ```ResultSetMetaData#columnName``` and ```Column#name```'s letter case does not match.
- Fixed: Invalid dependency of ```TransactionInterceptor``` in ```MirageModule```.

mirage-scala 0.0.3 - 29 Jan 2012
--------
- Case class (immutable model) is available as entity.
- ```Option[T]``` is available as property type.

mirage 1.1.4 - 27 Jan 2012
--------
- Added ```RailsLikeNameConverter``` as an optional ```NameConverter```.
- Added ```FieldPropertyExtractor``` as an optional implementation of ```PropertyExtractor```.
- BugFix: Avoid depending on JDBC 4.0 (Java6) API in ```DefaultValueType```
- Chopping semicolon from the end of the SQL file.
- Improve: Avoid using type ```Exception```/```RuntimeException``` to make interfaces intension revealing
- Added ```SqlManagerImpl#setValueTypes``` to make it easier to configure valueTypes using Spring framework
- BugFix: ```PropertyExtractor``` extracts static or final field
- Improvement: ```DefaultResultEntityCreator``` just reqires no-argument constructor.  It really doesn't matter if the constructor is public.
- Improvement: Make ```ValueType``` parametrized.  If you implement custom ValueTypes, these is not compatible in this version.
- Added ```BreakIterationException``` to discontinue iteration search.
- BugFix: ```@Column``` is available for the select query.

mirage-scala 0.0.2 - 20 Sep 2011
--------
- Improves interface of ```SqlManager```.
- Added methods for batch updating to ```SqlManager```.
- Moved to sbt 0.10 from 0.7.

mirage 1.1.3 / mirage-scala 0.0.1 - 6 Aug 2011
--------
- Added ```SchemaUpdater``` and ```SchemaUpdateListener``` to update database schema automatically.
- Added ```Session#setRollbackOnly()``` and ```Session#isRollbackOnly()``` to rollback transaction without exception.
- SQL parsing result caching for performance improvement. You can control cache mode via ```SqlManagerImpl#setCacheMode()```.
- Oracle hint support in 2-way SQL
- Added ```ResultEntityCreator``` interface to extends ```SqlManager```.
- Added ```PropertyExtractor``` interface to extends ```BeanDesc```.
- Scala wrapper named __mirage-scala__ is available.

mirage 1.1.2 - 1 May 2011
--------
- Added ```DBCPSessionImpl``` to provide connection pooling as standalone usage.
- Added ```TransactionInterceptor``` and ```@Transactional``` for __Guice Integration__.
- ```MockSqlManager``` came to support stored procedure / function.

mirage 1.1.1 - 19 Jan 2011
--------
- Automatic dialect configuration by the connection URL in ```JDBCSessionImpl```.
- ```jdbc.driver``` in jdbc.properties became omitable for JDBC 4.0 driver.

mirage 1.1.0 - 15 Jan 2011
--------
- Primary key generation support
    - ```@PrimaryKey``` annotation has new attributes ```generationType``` and ```generator```.
    - The ```generationType``` attribute supports ```GenerationType.APPLICATION```, ```GenerationType.IDENTIY``` and ```GenerationType.SEQAUENCE```.
    - The ```persistent``` attribute of ```@PrimaryKey``` annotation has been removed.
- Improvement of unit testing support
    - Verification methods of ```MirageTestContext``` have been enhanced.
- New ```ConnectionProvider``` and ```Dialect```
    - Added ```JNDIDataSourceConnectionProvider``` and ```JNDIXADataSourceConnectionProvider``` to obtain datasource from JNDI.
    - Added ```MySQLDialect``` for MySQL support.

mirage 1.0.6 - 2 Jan 2011
--------
- Unit Testing support
    - Added ```MockSqlManager``` which is used in unit testing instead of ```SqlManager```. See details about Unit Testing support at the __UnitTest__ section.
- Ant Task
    - Added ```EntityGenTask``` for entity generation.

mirage 1.0.5 - 5 Oct 2010
--------
- Added new methods to ```SqlManager``` for batch insert/update/delete entities:
    - ```SqlManager#insertBatch()```
    - ```SqlManager#updateBatch()```
    - ```SqlManager#deleteBatch()```
- BugFix: ```NullPointerException``` which is caused in conversion from NULL column value to ```java.util.Date```.
- Possible to specify ```@In```, ```@Out```, ```@InOut```, ```@ResultSet``` for setter / getter method.
- Added new annotations ```@Table```, ```@Column```. These annotation are used to specify table and column name.
- Entity Generation Tool (Experimental). See the ```EntityGen``` Javadoc}} to know how to use it.

mirage 1.0.4 - 1 Sep 2010
--------
- JavaSE 5 support (Mirage 1.0.3 and before work with only JavaSE6)
- BugFix: ```Map``` which contains null properties causes ```NullPointerException``` in ```SqlManager#executeUpdate()```
- BugFix: When the column value is NULL then Mirage sets the default value of primitive types to entity wrapper type properties.
- Added new methods to ```SqlManager``` for direct sql execution:
    - ```SqlManager#getResultListBySql()```
    - ```SqlManager#getSingleResultBySql()```
    - ```SqlManager#iterateBySql()```
    - ```SqlManager#executeUpdateBySql()```

mirage 1.0.3 - 15 Jun 2010
--------
- Iteration search per a record using cursor. See __IterationCallback__ and ```SqlManager#iterate()```.
- Stored procedure / function support.
- BugFix about ```SqlManager#insertEntity()```.

mirage 1.0.2 - 8 May 2010
--------
- Dependency to Spring Framework and Guice became optional.
- Dependency to the patched OGNL changed to OGNL 2.7.3.
- BugFix about BLOB support.

mirage 1.0.1 - 2 May 2010
--------
- Use java.util.logging instead of slf4j / logback to remove them from dependency.
- Simple example and documentation for Google Guice integration.
- It's possible to specify a transient property by transient modifier instead of ```@Transient``` annotation.
- Added new method ```SqlManager#findEntity(Class clazz, Object... id)```
- Added new method ```SqlManager#getCount(String sqlPath[, Object param])```
- ```ValueType``` interface to add custom value type support
- BLOB support

mirage 1.0.0 - 20 Apr 2010
--------
- Initial Release.