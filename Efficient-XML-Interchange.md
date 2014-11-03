Efficient XML Interchange (EXI) uses information in the XML Schema for an XML document to optimize compression of XML documents. Systems using EXI may program against a SAX interface, and character information items will not be decompressed until needed, which can greatly speed processing of XML document. Together, EXI can be very effective at speeding up XML transmission and processing.

The EXI specification is defined by W3C's [[Efficient XML Interchange Working Group|http://www.w3.org/XML/EXI/]]. The [[EXI specification (<q>Efficient XML Interchange (EXI) Format 1.0 (Second Edition)</q>)|http://www.w3.org/TR/exi/]] is a W3C recommendation. 

# Implementations

W3C maintains a [[list of implementations of EXI|http://www.w3.org/XML/EXI/#implementations]], which includes:

* [[EXIficient|http://exificient.sourceforge.net/]], an open source Java implementation. This is provided under the GPL v2 license.
* [[AgileDelta's Efficient XML&#8482;|http://www.agiledelta.com/product_efx.html]], a commercial implementation.