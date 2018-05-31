While the stock DocBook XSL stylesheets can manage indexes for most European languages, other languages such as Chinese, Japanese, and Korean are more complicated in their sorting and collation rules. Eliot Kimber created an open-source toolkit to help create back-of-book indexes in any language.  The toolkit is designed to be integrated with XSL stylesheets.

Here is a link to download the toolkit: [i18n_support.zip](files/i18n_support.zip "Download i18n support zip file").

The toolkit is Java-based, so it only works with Java-based XSLT processors such as Saxon and Xalan.

## Using the toolkit with DocBook XSL ##
The DocBook XSL stylesheets already have templates for working the Eliot Kimber's toolkit.  The general steps for using the toolkit are:

1.  Set the stylesheet parameter _index.method_ to "kimber".

2.  Add the _i18n_support.jar_ file to the CLASSPATH for your Java process.

3.  Import the optional indexing stylesheet module _autoidx-kimber.xsl_ to your DocBook XSL customization layer.

More detailed instructions are included in Bob Stayton's book [DocBook XSL: The Complete Guide](http://www.sagehill.net/docbookxsl/IndexIntl.html "Internationalized Indexes").

Complete documentation for the toolkit itself is included with the toolkit zip file under the _docs_ directory.

