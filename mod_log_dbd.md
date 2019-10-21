<h1 id="introduction">mod_log_dbd</h1>
<p><strong>mod_log_dbd</strong> has one directive: </p>
<h3 id="dbdlog-filename-sql-usenulls">DBDLog FILENAME SQL <code>[</code>USENULLS<code>]</code></h3>
<p><strong>DBDLog</strong> is always paired with a <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> directive using the same file name. </p>
<p>The <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> format must be a comma-separated list of <a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html" rel="nofollow">mod_log_config</a> "<a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#formats" rel="nofollow">%" directives</a>. </p>
<div class="codehilite"><pre><span></span>CustomLog   logs/access.sql     "%h, %l, %u, %{%Y-%m-%d %H:%M:%S}t, %r, %&gt;s, %b"
DBDLog      logs/access.sql    "INSERT INTO log_table (Host, Rname, User, Tstmp, Request, Status, Bytes) VALUES (%s, %s, %s, %s, %s, %s, %s)"
</pre></div>


<p>Only "<a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#formats" rel="nofollow">%" directives</a>, commas, and spaces can appear in the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> format. </p>
<p>The <strong>SQL</strong> parameter markers must correspond to the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> "<a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#formats" rel="nofollow">%" directives</a>. </p>
<p>Notice how in the example above: there are seven comma-separated fields in the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> directive ( <code>%{%Y-%m-%d %H:%M:%S}t</code> <em>is a single field</em>) which match the seven comma-separated <code>%s</code> parameter markers in the <strong>DBDLog</strong> directive. </p>
<p>Access log records are inserted into the database. Access log records are only written to the file <code>logs/access.sql</code> <em>(as SQL statements)</em> if the database is inaccessible. </p>
<p>DBDLog can be used at the Server or the Virtual Host level. </p>
<h1 id="details">Details</h1>
<p><strong>FILENAME</strong> must match the filename used in the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> directive. </p>
<p><strong>SQL</strong> is an SQL statement whose parameter markers correspond exactly to the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> "<a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#formats" rel="nofollow">%" directives</a>. </p>
<p><strong>USENULLS</strong> causes any parameters which are a single hyphen to be inserted into the database as NULL values. Make sure both your DBD driver and your database can handle NULL values. The <a class="" href="http://odbc-dbd.googlecode.com/" rel="nofollow">odbc-dbd driver</a> v1.0.6 or higher and the PostgreSQL DBD driver can process NULL values. </p>
<ul>
<li>Apache requests will be logged to the database using the SQL statement. If the database cannot be accessed, the SQL statement (with the data inserted) is written to the file, and the error is written to the error log. </li>
<li>
<p>Do not put any characters between the format codes in the log format except a comma and (optionally) spaces. Characters inside the curly braces of <code>%{...}</code> are OK, so the date <code>%{Year:%Y Month:%m Day:%d}t</code> is acceptable. </p>
</li>
<li>
<p>If you have literal strings in your SQL statement, always enclose them in single-quotes; even if your database allows other forms, like enclosing literals in double-quotes. Your server may be vulnerable to SQL-injection attacks if you do not use single-quotes for string literals. </p>
</li>
<li>You must have an Apache <a class="" href="http://people.apache.org/~niq/dbd.html" rel="nofollow">DBD driver</a> and <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html" rel="nofollow">mod_dbd</a> loaded and configured to use mod_log_dbd. </li>
<li>
<p>You must have <a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html" rel="nofollow">mod_log_config</a> loaded and configured to use mod_log_dbd. </p>
</li>
<li>
<p>The <a class="" href="http://httpd.apache.org/docs/current/mod/mod_so.html#loadmodule" rel="nofollow">LoadModule</a> directives for both <a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html" rel="nofollow">mod_log_config</a> and <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html" rel="nofollow">mod_dbd</a> must occur <em><strong>before</strong></em> the <a class="" href="http://httpd.apache.org/docs/current/mod/mod_so.html#loadmodule" rel="nofollow">LoadModule</a> directive for mod_log_dbd in the configuration file. </p>
</li>
<li>
<p>Use <a class="" href="http://httpd.apache.org/docs/current/mod/mod_so.html#loadmodule" rel="nofollow">LoadModule</a> to enable mod_log_dbd, like this: </p>
<div class="codehilite"><pre><span></span>LoadModule log_dbd_module modules/mod_log_dbd.so
</pre></div>


</li>
<li>
<p><strong>SQL</strong> should return no rows. It is typically a DML (data manipulation language) SQL statement: either an INSERT, UPDATE statement, or a call to a stored procedure. </p>
</li>
<li>Do not put a semicolon at the end of your SQL statement. </li>
<li>Do not use DBDLog with a <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#cookielog" rel="nofollow">CookieLog</a></strong> directive. Use a <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_log_config.html#customlog" rel="nofollow">CustomLog</a></strong> directive with a <code>%{Cookie}n</code> format instead. </li>
<li>
<p><strong>DBDLog</strong> can use the name of a statement as its <strong>SQL</strong> parameter. This name must have been previously defined by a <strong><a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a></strong> directive. For example: </p>
<div class="codehilite"><pre><span></span>LogFormat      "%V, %r"  dbFormat
DBDPrepareSQL  "INSERT INTO log_table (Server, Url) VALUES (%s, %s)"  dbLog
...
CustomLog logs/access.sql  dbFormat
DBDLog    logs/access.sql  dbLog  UseNULLs
</pre></div>


</li>
<li>
<p>Unfortunately, using a statement prepared with <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a> precludes using <strong>FILENAME</strong> directly for database recovery because the original SQL statement text is no longer available to <strong>DBDLog</strong> when writing to <strong>FILENAME</strong>. The prepared statement label is used as if it were a SQL function when writing to <strong>FILENAME</strong>. You will need to edit <strong>FILENAME</strong> before it can be used for database recovery. Some databases (for example: <a class="" href="http://firebirdsql.org" rel="nofollow">Firebird</a>) may report errors when statements for <strong>DBDLog</strong> are prepared with <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a>. In this case, <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a> cannot be used for log statements. </p>
</li>
<li>For Apache 2.2 prior to version 2.2.9, use parameter markers appropriate to your database. For example: Use <strong>?</strong> for <a class="" href="http://odbc-dbd.googlecode.com/" rel="nofollow">ODBC</a> or SQLite. Use <strong>%s</strong> for MySQL, etc. </li>
<li>For Apache 2.2.9+ always use <strong>%s</strong> as a parameter marker in your SQL statement. </li>
<li>If you do not want log entries to be saved to a file when the database is inaccessable, set <strong>FILENAME</strong> to <strong>NUL</strong> <em>(on Windows)</em> or to <strong>/dev/null</strong> <em>(on Unix)</em>. </li>
<li>Setting <strong><a class="" href="http://httpd.apache.org/docs/current/mod/core.html#loglevel" rel="nofollow">LogLevel</a> debug</strong> will print additional information in the Apache error log which can help to diagnose SQL query problems. </li>
</ul>
<h1 id="database-considerations">Database Considerations</h1>
<h2 id="suitable-databases-for-logging">Suitable Databases for Logging</h2>
<p>Databases which do not support concurrent updates by multiple threads, or which lock the entire database on update <em>(like <a class="" href="http://www.sqlite.org" rel="nofollow">SQLite</a>)</em> generally cannot be used successfully for logging. </p>
<p>If you <em>must</em> try to use such a database, set <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdmax" rel="nofollow">DBDMax</a>, <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdmin" rel="nofollow">DBDMin</a>, and <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdkeep" rel="nofollow">DBDKeep</a> to 1 to prevent concurrent update attempts from the same Apache process. </p>
<p><a class="" href="http://www.oracle.com/database/index.html" rel="nofollow">Oracle</a>, <a class="" href="http://www.mysql.com/" rel="nofollow">MySQL</a> <em>(especially with a MyISAM table)</em>, <a class="" href="http://www.postgresql.org" rel="nofollow">PostgreSQL</a>, <a class="" href="http://db.apache.org/derby/" rel="nofollow">Apache Derby</a> <em>(as a Network Server)</em>, <a class="" href="http://www.microsoft.com/sql" rel="nofollow">SQL Server</a>, <a class="" href="http://www.sybase.com/products/databasemanagement" rel="nofollow">Sybase</a>, <a class="" href="http://firebirdsql.org" rel="nofollow">Firebird</a>, etc. all work well for logging. </p>
<p><a class="" href="http://office.microsoft.com/en-us/access" rel="nofollow">Microsoft Access</a> works surprisingly well for modest-volume Apache servers on Windows using the ODBC driver. </p>
<h2 id="indexes">Indexes</h2>
<p>Database performance can be an issue when you use database logging. </p>
<p>It is often best to create a table with no primary key or indexes for capturing log entries. </p>
<p>You can move all the log records from this table into another indexed table periodically via an external process. </p>
<p>This will allow Apache to insert new log records quickly without the overhead of updating an index for every entry. </p>
<h2 id="dates-and-times-in-databases">Dates and Times in Databases</h2>
<p>The default format for TIMESTAMP columns varies between databases. The log format code <code>%{%Y-%m-%d %H:%M:%S}t</code> produces a string like '2007-10-29 14:22:13', which is acceptable as a TIMESTAMP or DATETIME field to most databases except Oracle. </p>
<p>The log format code <code>%{%Y-%m-%d}t</code> can likewise be used with most DATE columns and the format code <code>%{%H:%M:%S}t</code> with most TIME columns. </p>
<p>Use <code>%{%d-%b-%y %I.%M.%S %p}t</code> for Oracle TIMESTAMP columns, which look like '08-NOV-07 11.15.13.000000 AM'. </p>
<p>The time formats for <code>%{...}t</code> vary by platform. The specific codes available are documented </p>
<p>for Linux at<br/>
<a href="http://www.gnu.org/software/libc/manual/html_node/Formatting-Calendar-Time.html#index-strftime-2660" rel="nofollow">http://www.gnu.org/software/libc/manual/html_node/Formatting-Calendar-Time.html#index-strftime-2660</a></p>
<p>for Windows at<br/>
<a href="http://msdn2.microsoft.com/en-us/library/fe06s4ak(VS.80).aspx" rel="nofollow">http://msdn2.microsoft.com/en-us/library/fe06s4ak(VS.80).aspx</a></p>
<p>for Solaris at<br/>
<a href="http://docs.oracle.com/cd/E19253-01/816-5168/strftime-3c/index.html" rel="nofollow">http://docs.oracle.com/cd/E19253-01/816-5168/strftime-3c/index.html</a></p>
<p>for Netware at<br/>
<a href="http://developer.novell.com/documentation/libc/libc_vol2/data/sdk1810.html#sdk1810" rel="nofollow">http://developer.novell.com/documentation/libc/libc_vol2/data/sdk1810.html#sdk1810</a></p>
<h2 id="recovery">Recovery</h2>
<p>If the database is not accessible, SQL statements are be written to <strong>FILENAME</strong> in a format suitable for re-entering the data when the database becomes available again. </p>