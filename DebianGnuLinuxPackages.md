![Debian Logo](http://gnuart.onshore.com/images/debian/logos/open/openHorColor.png)

# Base packages #

On Sarge and Etch, at a mininum, you probably need to install:

* [docbook](http://packages.debian.org/docbook)
* [docbook-xml](http://packages.debian.org/docbook-xml)
* [sgml-base](http://packages.debian.org/sgml-base)
* [opensp](http://packages.debian.org/opensp)

# Document authoring #

For authoring documents, you'll need an XML-aware editing application:

* [psgml](http://packages.debian.org/psgml), a generic SGML/XML authoring environment for GNU emacs
(already included in Xemacs)
* [qemacs](http://packages.debian.org/qemacs), a lightweight emacs clone with CSS rendering of
XML documents, including a CSS for [DocBook](DocBook) (waiting for the rubberstamp to appear in unstable)

# [DocBook](DocBook) XML processing #

For publishing XML documents using XSLT, you'll want to get:

* [docbook-xsl](http://packages.debian.org/docbook-xsl)
* [xsltproc](http://packages.debian.org/xsltproc)
* [libsaxon-java](http://packages.debian.org/libsaxon-java) (contrib before Etch): a Java XSLT processor (the Debian version is rather old)
* [libxalan2-java](http://packages.debian.org/libxalan2-java) (contrib before Etch): another supported Java-based XSLT processor
* [fop](http://packages.debian.org/fop) (contrib): for PDF and related conversions; openjade/jadetex (below) will probably produce better results
* [passivetex](http://packages.debian.org/passivetex): processes XML FOs as TeX

# [DocBook](DocBook) SGML processing #

For authoring SGML (or XML) documents and processing them using DSSSL, you'll want to get:

* [docbook-dsssl](http://packages.debian.org/docbook-dsssl)
* [openjade1.3](http://packages.debian.org/openjade1.3) or [openjade](http://packages.debian.org/openjade) or [jade](http://packages.debian.org/jade)
* [jadetex](http://packages.debian.org/jadetex)
* [sgml-data](http://packages.debian.org/sgml-data)

You may also want to get one more of the following packages, which provide more
convenient, easier-to-use front ends for using OpenJade and Jadetex:

* [sgml2x](http://packages.debian.org/sgml2x)
* [sgmltools-lite](http://packages.debian.org/sgmltools-lite)
* [docbook-utils](http://packages.debian.org/docbook-utils) (includes stylesheet to convert to man and texinfo)

# Generating other output [formats](formats) #

* [docbook-website](http://packages.debian.org/docbook-website):
for generating websites from [DocBook](DocBook) documents
* [docbook-slides](http://packages.debian.org/docbook-slides): for generating slide
presentations from [DocBook](DocBook) documents
* [docbook-to-man](http://packages.debian.org/docbook-to-man): for generating roff man pages from [DocBook](DocBook) documents

# Other add-ons #

* [docbook-simple](http://packages.debian.org/docbook-simple): the [SimplifiedDocbook](SimplifiedDocbook) DTD
* [docbook-jrefentry](http://packages.debian.org/docbook-jrefentry): the [JrefEntry](JrefEntry) DTD
* [docbook-html-forms](http://packages.debian.org/docbook-html-forms): enables you to embed HTML forms in XML [DocBook](DocBook) documents
* [docbook-mathml](http://packages.debian.org/docbook-mathml): enables you to embed
MathML in XML [DocBook](DocBook) documents
* [docbook-ebnf](http://packages.debian.org/docbook-ebnf): enables you to embed
EBNF grammar rules in XML [DocBook](DocBook) documents
* [alcovebook-sgml](http://packages.debian.org/alcovebook-sgml): some customisations of the DSSSL stylesheets,
and a strict subset of the SGML DTD
* [ldp-docbook-xsl](http://packages.debian.org/ldp-docbook-xsl): the XSL stylesheets used by the [Linux Documentation Project](http://tldp.org/authors/index.html#resources)
* [ldp-docbook-dsssl](http://packages.debian.org/ldp-docbook-dsssl): the DSSSL stylesheets used by the [Linux Documentation Project](http://tldp.org/authors/index.html#resources)

