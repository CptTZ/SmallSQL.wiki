##  

## Introduction

This documentation descript the implemented SQL Syntax of the SmallSQL
database. The SQL Syntax of the SmallSQL database is a subset from ANSI
SQL-92 and ANSI SQL-99. This reference is not a book to learning the SQL
language.

  - [SQL Constant Expressions](#ConstantExpressions)
  - [SQL Data types](datatypes.html)
  - [SQL Operators](operators.html)
  - [SQL Functions](sql-functions/index.html)
  - [CREATE DATABASE](#CREATEDATABASE)
  - [DROP DATABASE](#DROPDATABASE)
  - [USE](#USE)
  - [CREATE TABLE](#CREATETABLE)
  - [DROP TABLE](#DROPTABLE)
  - [SELECT statement](#SELECT)
  - [INSERT statement](#INSERT)
  - [DELETE statement](#DELETE)

##  

## <span id="ConstantExpressions">Constant Expressions</span>

Constant expressions can be used on any place where values allowed. You
can use the follow syntax:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><h4 id="data-type">data type</h4></td>
<td><h4 id="samples">samples</h4></td>
<td><h4 id="description">description</h4></td>
</tr>
<tr class="even">
<td>String</td>
<td>'any string value'<br />
'O'' Brien'</td>
<td>Strings a quoted with a single quote. If string include a quote then you need to duplicate the quote</td>
</tr>
<tr class="odd">
<td>Binary</td>
<td>0xAB<br />
0x12ad<br />
0x  (empty binary)</td>
<td>Binaries have the prefix 0x. Every byte is displayed with 2 hexadecimal digit. You can use lower and upper letter.</td>
</tr>
<tr class="even">
<td>Bit</td>
<td>true<br />
false</td>
<td> </td>
</tr>
<tr class="odd">
<td>Timestamp</td>
<td>{ts '2003-07-16 12:30:15.000'}</td>
<td>The format is yyyy-mm-dd hh:mm:ss.nnn.</td>
</tr>
<tr class="even">
<td>Time</td>
<td>{t '12:30:15'}</td>
<td>The format is hh:mm:ss.</td>
</tr>
<tr class="odd">
<td>Date</td>
<td>{d '2003-07-16'}</td>
<td>The format is yyyy-mm-dd.</td>
</tr>
<tr class="even">
<td>Integer</td>
<td>1234<br />
67</td>
<td>Integer are numbers with digits only without dicimal point.</td>
</tr>
<tr class="odd">
<td>Decimal</td>
<td>12.34</td>
<td>Decimal are numbers with a decimal point.</td>
</tr>
<tr class="even">
<td>Double</td>
<td>1.234E1</td>
<td>Double are numbers with a exponent.</td>
</tr>
<tr class="odd">
<td>Money</td>
<td>$12<br />
$12.34</td>
<td>Money have the currency symol as the prefix.</td>
</tr>
<tr class="even">
<td>uniqueidentifier</td>
<td><code>'618859EE-7B89-C122-2ED3-12AA54B6FF22'       0xee598861897b22c12ed312aa54b6ff22</code></td>
<td>A guid can write as quoted String or as binary with 16 byte.</td>
</tr>
<tr class="odd">
<td>any</td>
<td>NULL</td>
<td>A NULL value.</td>
</tr>
</tbody>
</table>

##  

## <span id="CREATEDATABASE">CREATE DATABASE</span>

Create a new database. A database in SmallSQL is saving as a directory
with a master control file. If you want create the first database then
you can connect to no database to execute this command.

### Syntax

`CREATE DATABASE database_name`

### Parameters

database\_name

> The name of the database. The name is identical to the name of the
> directory. The directory is created as sub directory to the current
> working directory. You can also specify a absolute or relative path.
> If the directory name include spaces then you need to quote the
> identifier.

### Samples

> 
> 
>     CREATE DATABASE c:\MyDatabase
>     CREATE DATABASE ../MyDatabase
>     CREATE DATABASE '../My Database'

##  

## <span id="DROPDATABASE">DROP DATABASE</span>

Delete a database.

### Syntax

`DELETE DATABASE` <span class="param">database\_name</span>

### Parameters

database\_name

> The name of the database. SmallSQL is verify if the directory and the
> master file exists. Then it delete the directory with all files in it.
> The directory is search relative to the current directory. You can
> also specify a absolute path.

##  

## <span id="USE">USE</span>

Change the current database context. This is equals to the JDBC API
method connection.setCatalog(x).

### Syntax

USE <span class="param">database\_name</span>

### Parameters

<span class="param">database\_name</span>

> The name of the new database. The name is identical to the name of
> CREATE DATABASE.

 

## <span id="CREATETABLE">CREATE TABLE</span>

Create a new Table.

### Syntax

`CREATE TABLE table_name (   <column_def> [,...n] )`

`<column_def> ::= { column_name data type } [ DEFAULT
constant_expression ] [ IDENTITY ] [ NULL | NOT NULL ]`

### Parameters

table\_name

> The name of the new table.

##  

## <span id="DROPTABLE">DROP TABLE</span>

Delete a table definition and all data.

### Syntax

`DROP`` TABLE table_name  `

### Parameters

<span class="param">table\_name</span>

> The name of the table.

 

## <span id="SELECT">SELECT</span>

This clause request data from the database. The selection can include
one or more columns or rows.

### Syntax

`SELECT <column_def> [,...n] FROM <from list> [WHERE <where expression>]
[[GROUP BY <group list> [HAVING <having expression>]] [ORDER BY <order
list>]`

### Parameters

 

 

## <span id="INSERT">INSERT</span>

Add a row to a table or view.

### Syntax

`INSERT INTO <tablename> [(col1,coll2[,...n])] VALUES(val1,val2[,...n])
`
