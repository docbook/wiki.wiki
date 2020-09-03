# Overview, how-to, examples, and resources #

XML catalogs are used to make an XML parser or an XSLT engine "catalog aware", so that it will always use local copies of DTDs or XSLT stylesheets -- without you needing to hard-code local paths in all your documents and stylesheets.

As part of his book [DocBook XSL: The Complete Guide](http://www.sagehill.net/docbookxsl/index.html), [BobStayton](BobStayton) has written some [detailed how-to information](http://www.sagehill.net/docbookxsl/Catalogs.html) on using XML catalogs with DocBook. That should be your first stop.

[DanielVeillard](DanielVeillard) (creator of `libxml2` and the [xsltproc](xsltproc) XSLT
engine) has written an excellent [XML Catalog introduction](http://xmlsoft.org/catalog.html).

The [XML Catalogs specification](http://www.oasis-open.org/committees/download.php/14809/xml-catalogs.html) is an [OASIS](http://www.oasis-open.org) standard.

The OASIS Entity Resolution Technical Committee maintains a [FAQ](http://www.oasis-open.org/committees/entity/faq.php#resolveentity).

# XML Catalog software #

## libxml2 ##
XML Catalogs are fully supported in libxml2. The distribution includes a command-line utility,
`xmlcatalog`, for creating, parsing, and manipulating XML Catalog files (as well as SGML Open/OASIS catalog files). There is also a specific [shell script](http://xmlsoft.org/buildDocBookCatalog)
for generating XML Catalogs for [DocBook](DocBook) 4.1.2, as well as a [tar file](ftp://xmlsoft.org/test/dbk412catalog.tar.gz) with some ready-made XML Catalogs for DocBook.

## Java resolver ##
[NormanWalsh](NormanWalsh) developed Java Resolver classes at Sun Microsystems and later contributed them to the [xml-commons](http://xml.apache.org/commons/) area of the Apache XML project. The Resolver classes enable you to use XML catalogs with XML applications (such as XSLT engines) written in Java.

A few things to note:

* You can grab the latest Resolver distribution from the xml-commons [downloads](http://www.apache.org/dist/xml/commons/) directory (or from a [mirror](http://xml.apache.org/mirrors.cgi)). The latest version is 1.2, from November 2006 ([Release notes](http://xml.apache.org/commons/components/resolver/resolver-release-notes.html)).

* The resolver.jar file in the Resolver distribution is actually the only thing you need (you can safely ignore the rest of the stuff).

* The original Sun package names were different from the ones used in the Apache Commons version. This only concerns users who want to move from the Sun version to the Apache version.

If you want to get started using XML Catalogs with [Saxon](Saxon) or another XSLT engine, then read Norm's [XML Entity and URI Resolvers](http://xml.apache.org/commons/components/resolver/resolver-article.html) article. It includes:

* [Understanding Catalog Files](http://xml.apache.org/commons/components/resolver/resolver-article.html#N10131): outlines the XML Catalogs file format
* [Controlling the Catalog Resolver](http://xml.apache.org/commons/components/resolver/resolver-article.html#ctrlresolver): explains how to set configuration properties for the Resolver classes
* [Using Catalogs with Popular Applications](http://xml.apache.org/commons/components/resolver/resolver-article.html#N103D4): explains how to use the Resolver classes with Saxon, Xalan, XP, and XT

[This chapter](http://ant.apache.org/manual/CoreTypes/xmlcatalog.html) in the Ant manual explains how to use XML catalogs in Ant build files.

