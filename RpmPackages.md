The current release of the following Linux Distributions already have all the packages you need to author and publish [DocBook](DocBook) XML documents using XSL. Current releases of other Linux distributions may also provide off-the-shelf [DocBook](DocBook) support.
* [Red Hat Linux](http://www.redhat.com/software/linux/)
* [Mandriva Linux](http://www.mandriva.com)
On KDE and Conectiva systems, you should be able to get a working [DocBook](DocBook) authoring and publishing environment set
up just by installing the
[task-docbook-xml](http://rpmfind.net/linux/rpm2html/search.php?query=task-docbook-xml)
metapackage; Conectiva also provides a
[task-docbook-sgml](http://rpmfind.net/linux/rpm2html/search.php?query=task-docbook-sgml) metapackage.

If your current system doesn't contain any of the packages, at a minimum, you probably need to install:

* [docbook-dtds](http://rpmfind.net/linux/rpm2html/search.php?query=docbook-dtds)
* [sgml-common](http://rpmfind.net/linux/rpm2html/search.php?query=sgml-common)
* [psgml](http://rpmfind.net/linux/rpm2html/search.php?query=psgml)

For authoring XML documents and processing them using XSLT, you'll want to get:

* [docbook-style-xsl](http://rpmfind.net/linux/rpm2html/search.php?query=docbook-style-xsl)
* [libxslt](http://rpmfind.net/linux/rpm2html/search.php?query=libxslt)
* [libxml](http://rpmfind.net/linux/rpm2html/search.php?query=libxml)
* [saxon](http://rpmfind.net/linux/rpm2html/search.php?query=saxon)
* [xmltex](http://rpmfind.net/linux/rpm2html/search.php?query=xmltex)
* [passivetex](http://rpmfind.net/linux/rpm2html/search.php?query=passivetex)

For authoring SGML documents and processing them using DSSSL, you'll want to get:

* [docbook-style-dsssl](http://rpmfind.net/linux/rpm2html/search.php?query=docbook-style-dsssl)
* [openjade](http://rpmfind.net/linux/rpm2html/search.php?query=openjade)
* [jadetex](http://rpmfind.net/linux/rpm2html/search.php?query=jadetex)

You may also want to get one more of the following packages, which provide more convenient, easier-to-use front ends for using Openjade and Jadetex:

* [docbook-utils](http://rpmfind.net/linux/rpm2html/search.php?query=docbook-utils)
* [docbook-utils-pdf](http://rpmfind.net/linux/rpm2html/search.php?query=docbook-utils-pdf)
* [sgml-tools](http://rpmfind.net/linux/rpm2html/search.php?query=sgml-tools&submit=Search+...&system=&arch=)

The '''xmlto''' package provides a front-end for using XSLT processors:

* [xmlto](http://rpmfind.net/linux/rpm2html/search.php?query=xmlto)

