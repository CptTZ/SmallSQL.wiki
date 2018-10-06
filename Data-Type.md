<table>
<thead>
<tr class="header">
<th><strong>data type</strong></th>
<th><strong>aliases for compatibility<br />
with other databases</strong></th>
<th><strong>description</strong></th>
<th><strong>value range</strong></th>
<th><strong>save size<br />
in bytes</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>BOOLEAN</td>
<td></td>
<td>boolean</td>
<td>false and true</td>
<td>1</td>
</tr>
<tr class="even">
<td>BIT</td>
<td></td>
<td>integer number</td>
<td>0 and 1</td>
<td>1</td>
</tr>
<tr class="odd">
<td>TINYINT</td>
<td>BYTE</td>
<td>integer number</td>
<td>0 to 255</td>
<td>1</td>
</tr>
<tr class="even">
<td>SMALLINT</td>
<td></td>
<td>integer number</td>
<td>-32768 to 32767</td>
<td>2</td>
</tr>
<tr class="odd">
<td>INT</td>
<td>COUNTER <br />
(INT IDENTITY)<br />
SERIAL<br />
(INT IDENTITY)</td>
<td>integer number</td>
<td>-2147483648 to 2147483647</td>
<td>4</td>
</tr>
<tr class="even">
<td>BIGINT</td>
<td></td>
<td>integer number</td>
<td>-9223372036854775808 to <br />
9223372036854775807</td>
<td>8</td>
</tr>
<tr class="odd">
<td>REAL</td>
<td></td>
<td>floating point number</td>
<td>-3.40E+38 to 3.40E+38</td>
<td>4</td>
</tr>
<tr class="even">
<td>DOUBLE</td>
<td></td>
<td>floating point number</td>
<td>- 1.79E+308 to 1.79E+308</td>
<td>8</td>
</tr>
<tr class="odd">
<td>FLOAT</td>
<td></td>
<td>like DOUBLE</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>MONEY</td>
<td></td>
<td>fixed point number with a scale 4</td>
<td>-922,337,203,685,477.5808 to +922,337,203,685,477.5807</td>
<td>8</td>
</tr>
<tr class="odd">
<td>SMALLMONEY</td>
<td></td>
<td>fixed point number with a scale 4</td>
<td>-214,748.3648 to 214,748.3647</td>
<td>4</td>
</tr>
<tr class="even">
<td>NUMERIC[(p[,s])]</td>
<td><p>NUMBER[(p[,s])]</p>
<p>VARNUM[(p[,s])]</p></td>
<td><p>fixed point number with a variable precision and scale.</p>
<p>p - precision; the count of digits before and after the decimal point</p>
<p>s - scale ; the count of digits after the decimal point.</p></td>
<td><p>depends on the precision and scale</p>
<p>precision 1 - 9<br />
precision 10 - 19<br />
precision 20 - 29<br />
precision 30 - 39</p></td>
<td>6<br />
10<br />
14<br />
18</td>
</tr>
<tr class="odd">
<td>DECIMAL[(p[,s])]</td>
<td></td>
<td>like NUMERIC</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>CHAR[(n)]</td>
<td>CHARACTER[(n)]</td>
<td><p>fixed length character data, all data are saved as unicode</p>
<p>n - length</p></td>
<td>length from 1 to 65535</td>
<td>2 + 2*n</td>
</tr>
<tr class="odd">
<td>NCHAR[(n)]</td>
<td></td>
<td><p>fixed length character data, all data are saved as unicode</p>
<p>n - length</p></td>
<td>length from 1 to 65535</td>
<td>2 + 2*n</td>
</tr>
<tr class="even">
<td>VARCHAR[(n)]</td>
<td>VARCHAR2[(n)]</td>
<td><p>variable length character data, all data are saved as unicode</p>
<p>n - length</p></td>
<td>length from 0 to 65535</td>
<td><p>variable</p>
<p>2 to</p>
<p>2 + 2*n</p></td>
</tr>
<tr class="odd">
<td>NVARCHAR[(n)]</td>
<td>NVARCHAR2[(n)]</td>
<td><p>variable length character data, all data are saved as unicode</p>
<p>n - length</p></td>
<td>length from 0 to 65535</td>
<td><p>variable</p>
<p>2 to</p>
<p>2 + 2*n</p></td>
</tr>
<tr class="even">
<td>LONGVARCHAR</td>
<td><p>TEXT</p>
<p>LONG</p></td>
<td>variable length large character data, all data are saved as unicode</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+2*n</td>
</tr>
<tr class="odd">
<td>LONGNVARCHAR</td>
<td>NTEXT</td>
<td>variable length large character data, all data are saved as unicode</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+2*n</td>
</tr>
<tr class="even">
<td>CLOB</td>
<td></td>
<td>large character data with handle, all data are saved as unicode</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+2*n</td>
</tr>
<tr class="odd">
<td>NCLOB</td>
<td></td>
<td>large character data with handle, all data are saved as unicode</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+2*n</td>
</tr>
<tr class="even">
<td>BINARY[(n)]</td>
<td></td>
<td>fixed length binary data</td>
<td>length from 1 to 65535</td>
<td>2+n</td>
</tr>
<tr class="odd">
<td>VARBINARY[(n)]</td>
<td>RAW</td>
<td>variable length binary data</td>
<td>length from 1 to 65535</td>
<td>variable <br />
2 to 2+n</td>
</tr>
<tr class="even">
<td>LONGVARBINARY</td>
<td><p>IMAGE</p>
<p>LONG RAW</p></td>
<td>variable length large binary data</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+n</td>
</tr>
<tr class="odd">
<td>BLOB</td>
<td></td>
<td>large binary data with handle</td>
<td>length from 0 to 2,147,483,647</td>
<td>12+n</td>
</tr>
<tr class="even">
<td>DATE</td>
<td></td>
<td>date</td>
<td></td>
<td>4</td>
</tr>
<tr class="odd">
<td>TIME</td>
<td></td>
<td>time</td>
<td></td>
<td>4</td>
</tr>
<tr class="even">
<td>TIMESTAMP</td>
<td>DATETIME</td>
<td>timestamp</td>
<td></td>
<td>8</td>
</tr>
<tr class="odd">
<td>SMALLDATETIME</td>
<td></td>
<td>date and time with a precision of a minute</td>
<td></td>
<td>4</td>
</tr>
<tr class="even">
<td>UNIQUEIDENTIFIER</td>
<td></td>
<td>16 byte unique identifier</td>
<td></td>
<td>16</td>
</tr>
<tr class="odd">
<td>JAVA_OBJECT</td>
<td>SQL_VARIANT</td>
<td>any Java object</td>
<td>size from 0 to 2,147,483,647</td>
<td>variable</td>
</tr>
</tbody>
</table>
