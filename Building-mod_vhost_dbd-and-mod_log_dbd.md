<div class="active-md" data-markdownlink="" ><div class="markdown_content"><h1 id="building-mod_vhost_dbd-and-mod_log_dbd">Building mod_vhost_dbd and mod_log_dbd</h1>
<h2 id="windows">Windows</h2>
<h4 id="use-the-visual-c-nmake-utility-to-compile-link-and-install-the-modules">Use the Visual C++ NMAKE utility to compile, link, and install the modules</h4>
<div class="codehilite"><pre><span></span>NMAKE -f Makefile.win APACHE=apachedir
NMAKE -f Makefile.win APACHE=apachedir install
</pre></div>


<p>where <code>apachedir</code> is a top level Apache 2.2+ directory. For example: </p>
<div class="codehilite"><pre><span></span>NMAKE -f Makefile.win APACHE=C:\Apache2
NMAKE -f Makefile.win APACHE=C:\Apache2 install
</pre></div>


<blockquote>
<h5 id="note-for-apache-version-226-or-earlier">Note for Apache version 2.2.6 or earlier</h5>
<p>Apache 2.2 prior to version 2.2.7 is missing several header files in the /include directory on Windows. See <a class="" href="http://issues.apache.org/bugzilla/show_bug.cgi?id=43715" rel="nofollow">Apache Bug 43715</a>. If you are using Apache 2.2.0 through 2.2.6, copy these two header files from the Apache source directory (or the <a class="" href="http://svn.apache.org/viewvc/httpd/httpd/tags/" rel="nofollow">Apache SVN repository</a>) to the Apache \include directory: </p>
<ul>
<li>modules\database\mod_dbd.h </li>
<li>modules\loggers\mod_log_config.h </li>
</ul>
</blockquote>
<h2 id="unix">Unix</h2>
<h4 id="user-the-apache-apxs-utility-to-compile-link-and-install-the-modules">User the Apache apxs utility to compile, link, and install the modules</h4>
<div class="codehilite"><pre><span></span>apxs -c mod_vhost_dbd.c
apxs -i mod_vhost_dbd.la
apxs -c mod_log_dbd.c
apxs -i mod_log_dbd.la
</pre></div>

</div></div>
