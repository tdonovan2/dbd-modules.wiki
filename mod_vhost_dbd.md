<h1 id="introduction">mod_vhost_dbd</h1>
<p>mod_vhost_dbd has one directive: </p>
<h4 id="dbdocroot-sql-param">DBDocRoot SQL <code>[</code> PARAM ... <code>]</code></h4>
<p>mod_vhost_dbd overrides the <a class="" href="http://httpd.apache.org/docs/current/mod/core.html#documentroot" rel="nofollow">DocumentRoot</a> directory using an SQL query. </p>
<p>The query returns the new root directory as the first column of a single result row. If no rows are returned by the query, the original <a class="" href="http://httpd.apache.org/docs/current/mod/core.html#documentroot" rel="nofollow">DocumentRoot</a> directory is not replaced. </p>
<div class="codehilite"><pre><span></span>DBDocRoot "SELECT WebDir FROM WebTable WHERE WebName = %s"  HOSTNAME
</pre></div>


<p>DBDocRoot can be used at the Server or the Virtual Host level. </p>
<h1 id="details">Details</h1>
<p><strong>SQL</strong> is an SQL statement which returns no more than one row, with the directory in the first column. This directory is used instead of the existing document root set by the <a class="" href="http://httpd.apache.org/docs/current/mod/core.html#documentroot" rel="nofollow">DocumentRoot</a> directive. </p>
<p><strong>PARAM ...</strong> arguments are inserted into the SQL statement at request time. Use one <strong>PARAM</strong> for each parameter marker in your SQL statement. In the examples, <strong>%s</strong> is the parameter marker. <strong>PARAM</strong> may be any of these words (space separated, not case sensitive): </p>
<p><strong>HOSTNAME</strong><br/>
requested hostname<br/>
<em>may be NULL if there is no Host header. e.g. HTTP 1.0 or FTP requests</em></p>
<p><strong>IP</strong><br/>
server IP address<br/>
<em>as a string, never NULL</em></p>
<p><strong>PORT</strong><br/>
server port number<br/>
<em>as string, never NULL</em></p>
<p><strong>URI</strong><br/>
The request URI<br/>
<em>never NULL</em></p>
<p><strong>URI<code>n</code></strong> <em>where</em> <strong><code>n</code></strong> <em>is 1-9</em><br/>
Pass only the first <code>n</code> segments of the URI to the query<br/>
<em>never NULL</em></p>
<ul>
<li>You must have an Apache <a class="" href="http://people.apache.org/~niq/dbd.html" rel="nofollow">DBD driver</a> and <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html" rel="nofollow">mod_dbd</a> loaded and configured to use mod_vhost_dbd. </li>
<li>
<p>Use <a class="" href="http://httpd.apache.org/docs/current/mod/mod_so.html#loadmodule" rel="nofollow">LoadModule</a> to enable mod_vhost_dbd. </p>
<div class="codehilite"><pre><span></span>LoadModule vhost_dbd_module modules/mod_vhost_dbd.so
</pre></div>


</li>
<li>
<p>If your query returns no rows, the existing document root is used. If your query returns more than one row, the request is rejected with a <em>500 Internal Server Error</em>. </p>
</li>
<li>Do not put a semicolon at the end of your SQL statement. </li>
<li>
<p><strong>PARAM</strong> names can be repeated as necessary. For example: to only look up hosts containing ".acme." for port 80 requests: </p>
<div class="codehilite"><pre><span></span>        DBDocRoot "SELECT DocRoot FROM myTable WHERE %s LIKE '%%.acme.%%' AND Host = %s AND %s = 80" HOSTNAME HOSTNAME PORT
</pre></div>


</li>
<li>
<p><strong>DBDocRoot</strong> can use the name of a statement previously defined with the <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a> directive as the <strong>SQL</strong> parameter. For example: </p>
<div class="codehilite"><pre><span></span>DBDPrepareSQL "SELECT WebDir FROM WebTable WHERE WebName = %s"  HostLookup
...
DBDocRoot HostLookup  HOSTNAME
</pre></div>


</li>
<li>
<p>Some databases (for example: Firebird) may report errors when statements for <strong>DBDocRoot</strong> are prepared with <a class="" href="http://httpd.apache.org/docs/2.3/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a>. In this case, <a class="" href="http://httpd.apache.org/docs/current/mod/mod_dbd.html#dbdpreparesql" rel="nofollow">DBDPrepareSQL</a> cannot be used for virtual host statements. </p>
</li>
<li>For Apache 2.2 prior to version 2.2.9, use parameter markers appropriate to your database. For example: Use <strong>?</strong> for <a class="" href="http://odbc-dbd.googlecode.com/" rel="nofollow">ODBC</a> or SQLite. Use <strong>%s</strong> for MySQL, etc. </li>
<li>For Apache 2.2.9+ always use <strong>%s</strong> as a parameter marker in your SQL statement. If your SQL statement contains other <strong>%</strong> characters (for example, in a LIKE clause), use <strong>%%</strong> to prevent them from being misinterpreted as parameter markers. </li>
<li>For Apache 2.2.9+, any additional columns which are returned will set an <a class="" href="http://httpd.apache.org/docs/current/env.html" rel="nofollow">environment variable</a> with the same name as the column name. If the column value is NULL, any existing <a class="" href="http://httpd.apache.org/docs/current/env.html" rel="nofollow">environment variable</a> which matches the column name will be unset. </li>
<li>Using a URI <strong>PARAM</strong> increases the number of database queries required because each request requires a new query. Using only the leading portion of the URI can reduce the number of database queries required. When multiple requests are made on the same keep-alive connection which have the same URI<code>n</code> value, only one query is performed. </li>
<li>
<p>If the URI is /alpha/beta/gamma/delta/index.html: </p>
<div class="codehilite"><pre><span></span>   URI1 is /alpha
   URI2 is /alpha/beta
   URI3 is /alpha/beta/gamma
   ...
   URI5 is /alpha/beta/gamma/delta/index.html
   URI6 is /alpha/beta/gamma/delta/index.html
   ...
   URI9 is /alpha/beta/gamma/delta/index.html
   URI  is /alpha/beta/gamma/delta/index.html
</pre></div>


</li>
<li>
<p>If <a class="" href="http://httpd.apache.org/mod_ftp/" rel="nofollow">mod_ftp</a> is used, an additional <strong>PARAM</strong> name is available. <strong>FTPUSER</strong> can be specified to pass the logged-in FTP user name. This parameter is not available for HTTP requests. </p>
</li>
<li>Setting <strong><a class="" href="http://httpd.apache.org/docs/current/mod/core.html#loglevel" rel="nofollow">LogLevel</a> debug</strong> will print additional information in the Apache error log which can help to diagnose SQL query problems. </li>
<li>The httpd server variable: <strong>document_root</strong> is not changed by mod_vhost_dbd. It remains as the value set by the <strong><a class="" href="http://httpd.apache.org/docs/current/mod/core.html#documentroot" rel="nofollow">DocumentRoot </a></strong> directive in the httpd configuration file. For example, these variables will contain the directory path set in the httpd configuration file - not the directory path set by <strong>DBDocRoot</strong>: </li>
</ul>
<p>PHP <br/>
<code>$_SERVER['DOCUMENT_ROOT']</code></p>
<p>CGI <br/>
environment variable: <code>DOCUMENT_ROOT</code></p>
<p>J2EE <br/>
<code>GetServletContext().GetRealPath("/")</code></p>