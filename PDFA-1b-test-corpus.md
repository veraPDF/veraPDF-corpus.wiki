# 6.1 File structure

## 6.1.2 File header

[veraPDF test suite 6-1-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-a.pdf): File header not compliant with PDF/A: the file does not start with % character

[veraPDF test suite 6-1-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-b.pdf): File header not compliant with PDF/A: the file header is incorrect

[veraPDF test suite 6-1-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-pass-a.pdf): File is a valid PDF/A-1b document: PDF/A-1 document, which has PDF-2.0 version

[veraPDF test suite 6-1-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-a.pdf): File header not compliant with PDF/A: the comment following the file header has less than 4 characters

[veraPDF test suite 6-1-2-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-b.pdf): File header not compliant with PDF/A: the line following the file header is not a comment

[veraPDF test suite 6-1-2-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-c.pdf): File header not compliant with PDF/A: the comment following the file header contains ANSI characters in the first four bytes

[veraPDF test suite 6-1-2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-pass-a.pdf): File is a valid PDF/A-1b document: the comment following the file header contains ANSI characters after the first four binary bytes

## 6.1.3 File trailer

[veraPDF test suite 6-1-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-fail-a.pdf): ID is missing in the last trailer

[veraPDF test suite 6-1-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-pass-a.pdf): File is a valid PDF/A-1b document: ID is missing in all trailers except for the last one

[veraPDF test suite 6-1-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t02-fail-a.pdf): Linearized file: ID is missing in the first page trailer

[veraPDF test suite 6-1-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t02-pass-a.pdf): File is a valid PDF/A-1b document: Linearized file: ID  is missing in the last trailer dictionary, but is present in the first page trailer
ISO 19005-1:2005/Cor.2:2011: In a linearized PDF, if the ID keyword is present in both the first page trailer dictionary and the last trailer dictionary, the value to both instances of the ID keyword shall be identical

## 6.1.4 Cross reference table

[veraPDF test suite 6-1-4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t01-fail-a.pdf): Cross reference subsection is incorrectly formatted: the first subsection has extra spaces between the starting object number and the range

[veraPDF test suite 6-1-4-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t01-fail-b.pdf): Cross reference subsection is incorrectly formatted: the last subsection has extra spaces between the starting object number and the range

[veraPDF test suite 6-1-4-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t02-fail-a.pdf): Cross reference subsection is incorrectly formatted: the xref keyword and the following cross reference subsection header are separated by the SPACE and the EOL marker

[veraPDF test suite 6-1-4-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t02-fail-b.pdf): Cross reference subsection is incorrectly formatted: the xref keyword and the following cross reference subsection header are separated by two LF characters

[veraPDF test suite 6-1-4-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t03-fail-a.pdf): Cross reference table contains the xref stream

[veraPDF test suite 6-1-4-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t03-pass-a.pdf): File is a valid PDF/A-1b document: Object, whose offset is not referenced in the cross reference table, contains Length entry with wrong value. 

[veraPDF test suite 6-1-4-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t03-pass-b.pdf): File is a valid PDF/A-1b document: Object, whose offset is not referenced in the cross reference table, contains invalid hexadecimal string. 

## 6.1.5 Document information dictionary

[veraPDF test suite 6-1-5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-a.pdf): Document information dictionary is not consistent with the document XMP metadata: Title mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-b.pdf): Document information dictionary is not consistent with the document XMP metadata: Author mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-c.pdf): Document information dictionary is not consistent with the document XMP metadata: Subject mismatch between Info dictionary and XMP metadata. 
ISO 19005-1:2005/Cor.1:2007: Subject =\> dc:description["x-default"]

[veraPDF test suite 6-1-5-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-d.pdf): Document information dictionary is not consistent with the document XMP metadata: Keywords mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-e.pdf): Document information dictionary is not consistent with the document XMP metadata: Creator mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-f.pdf): Document information dictionary is not consistent with the document XMP metadata: Producer mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-g.pdf): Document information dictionary is not consistent with the document XMP metadata: CreationDate mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-h.pdf): Document information dictionary is not consistent with the document XMP metadata: ModDate mismatch between Info dictionary and XMP metadata. 

[veraPDF test suite 6-1-5-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-i.pdf): Document information dictionary is not consistent with the document XMP metadata: value of the Title entry in the document information dictionary is an indirect object with a string value different from dc:title in XMP metadata

[veraPDF test suite 6-1-5-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-fail-j.pdf): Document information dictionary is not consistent with the document XMP metadata: value of Title entry in the document information dictionary is an indirect object with non-string value

[veraPDF test suite 6-1-5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t02-pass-a.pdf): File is a valid PDF/A-1b document: the document information dictionary contains a Description entry, which does not have analogs in predefined XMP schemas

[veraPDF test suite 6-1-5-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t02-pass-b.pdf): File is a valid PDF/A-1b document: the document information dictionary contains a the Title entry with value in hexadecimal format, which matches the value of dc:title property in the document XMP metadata

[veraPDF test suite 6-1-5-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t02-pass-c.pdf): File is a valid PDF/A-1b document: value of the /Title key in the document information dictionary is an indirect object with a string value equivalent to dc:title property in the document XMP metadata

[veraPDF test suite 6-1-5-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t02-pass-d.pdf): File is a valid PDF/A-1b document: /Title entity in the document information dictionary is an indirect object with null as value; equivalent to the absence of this entity

## 6.1.6 String objects

[veraPDF test suite 6-1-6-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t01-fail-a.pdf): One of the string objects in hexadecimal format contain odd number of non-white-space characters

[veraPDF test suite 6-1-6-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t01-fail-b.pdf): One string objects in hexadecimal format contain non-white-space symbols outside the range 0 to 9, A to F or a to f

[veraPDF test suite 6-1-6-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t01-pass-a.pdf): File is a valid PDF/A-1b document: All String objects in hexadecimal format have even number of non-white-space characters in the range 0 to 9, A to F or a to f

## 6.1.8 Indirect objects

[veraPDF test suite 6-1-8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.8%20Indirect%20objects/veraPDF%20test%20suite%206-1-8-t01-fail-a.pdf): 'endobj' not preceded by EOF marker in object. The object is referenced only from cross reference table and is not accessible from the document root

## 6.1.10 Filters

[veraPDF test suite 6-1-10-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.10%20Filters/veraPDF%20test%20suite%206-1-10-t01-fail-a.pdf): LZW compression used in content stream

[veraPDF test suite 6-1-10-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.10%20Filters/veraPDF%20test%20suite%206-1-10-t01-fail-b.pdf): LZW compression used in ICC profile

[veraPDF test suite 6-1-10-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.10%20Filters/veraPDF%20test%20suite%206-1-10-t01-fail-c.pdf): A named XObject, which uses LZW decode, is present in a resources dictionary, but is not referenced from the associated content stream
TWG: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005 except for clauses 6.1.2 to 6.1.11.

[veraPDF test suite 6-1-10-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.10%20Filters/veraPDF%20test%20suite%206-1-10-t01-fail-d.pdf): LZW compression used for private data. A stream reffered from Catalog dictionary by /XXData key
TWG: A conforming PDF/A may contain any custom data not specified by PDF Reference. However, this data shall not be used for rendering by a conforming reader and shall still comply to the requirements of clauses 6.1.2-6.1.11

## 6.1.12 Implementation limits

[veraPDF test suite 6-1-12-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t01-fail-a.pdf): Integer value out of range. Contains -2157483648 value in /Widths entry

[veraPDF test suite 6-1-12-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-fail-c.pdf): Number value out of range. Contains 60000.1 Tz in page content stream

[veraPDF test suite 6-1-12-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-fail-d.pdf): Number value out of range. Contains /Font [13 0 R 60000.1] in ExtGState dictionary

[veraPDF test suite 6-1-12-t02-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-fail-e.pdf): Number value out of range. Contains 60000.0 Tz in page content stream

[veraPDF test suite 6-1-12-t02-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-fail-f.pdf): Number value out of range. Contains /Font [13 0 R 60000.0] in ExtGState dictionary 

[veraPDF test suite 6-1-12-t02-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-fail-l.pdf): Number value out of range. Contains -32676.9 50 Td in content stream

[veraPDF test suite 6-1-12-t02-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-g.pdf): Contains 30000 Tz in page content stream

[veraPDF test suite 6-1-12-t02-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-h.pdf): Contains /Font [13 0 R 30000] in ExtGState dictionary

[veraPDF test suite 6-1-12-t02-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-i.pdf): Contains 30000.1 Tz in page content stream

[veraPDF test suite 6-1-12-t02-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-j.pdf): Contains /Font [13 0 R 30000.1] in ExtGState dictionary

[veraPDF test suite 6-1-12-t02-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-k.pdf): Td operator contains 65568 digits in fractional part.

[veraPDF test suite 6-1-12-t02-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t02-pass-l.pdf): Contains /Font [13 0 R 60000] in ExtGState dictionary

[veraPDF test suite 6-1-12-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-fail-a.pdf): Maximum length of a string is more than 65535. The last bookmark contains 65827 bytes

[veraPDF test suite 6-1-12-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-fail-b.pdf): Maximum length of a string is more than 65535. Info and XMP dictionaries contain 65550 bytes in Keywords entry

[veraPDF test suite 6-1-12-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-fail-c.pdf): Maximum length of the string (65535) is exceeded. Content stream contains a string with 65538 bytes

[veraPDF test suite 6-1-12-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-fail-d.pdf): Maximum length of a string is more than 65535. Catalog contains a custom entry with the string value of length 65540

[veraPDF test suite 6-1-12-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-pass-a.pdf): File is a valid PDF/A-1b document: Bookmark contains more than 65535 bytes in octal representation, but has less than maximum allowed length (65535) after decoding from octal format

[veraPDF test suite 6-1-12-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t03-pass-b.pdf): File is a valid PDF/A-1b document: Bookmark contains more than 65535 bytes in hexadecimal representation, but has less than maximum allowed length (65535) after decoding from hexadecimal format

[veraPDF test suite 6-1-12-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t04-fail-a.pdf): A named XObject, which has name more than 127 bytes, is present in a resources dictionary, but is not referenced from the associated content stream

[veraPDF test suite 6-1-12-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t04-pass-a.pdf): File is a valid PDF/A-1b document: Name object contains more than maximum allowed length (127) bytes in unescaped form, but has less than 127 characters after all escape sequences are decoded

[veraPDF test suite 6-1-12-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t06-fail-a.pdf): Dictionary with more than 4095 entries. Resources entry in Page dictionary contains more than 4095 external graphic states

[veraPDF test suite 6-1-12-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t08-fail-a.pdf): Max.number of nested graphic states. Nesting level of q/Q operators is 29 in page content stream

[veraPDF test suite 6-1-12-t08-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t08-pass-a.pdf): File is a valid PDF/A-1b document: Max.number of nested graphic states. Nesting level of q/Q operators is 28 in page content stream

[veraPDF test suite 6-1-12-t08-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t08-pass-b.pdf): A named Form XObject, which violates maximum depth of graphics state nesting, is present in a resources dictionary, but is not referenced from the associated content stream
ISO 19005-1/Cor.2:2011: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005.

[veraPDF test suite 6-1-12-t08-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t08-pass-c.pdf): Maximal number of nested graphic states (28) is not exceeded. Nesting level of q/Q operators is more than 28 in a sequence of embedded XObject streams

[veraPDF test suite 6-1-12-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t09-fail-a.pdf): Maximum number of colorants for DeviceN exceeded. DeviceN colorspace contains 9 colorants 

[veraPDF test suite 6-1-12-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t10-fail-a.pdf): Character identifier greater than 65535

[veraPDF test suite 6-1-12-t10-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.1%20File%20structure/6.1.12%20Implementation%20limits/veraPDF%20test%20suite%206-1-12-t10-fail-b.pdf): Maximum value of a CID (65535) is exceeded, but CID is not referenced
ISO WG Resolution: The implementation limit for CID values is applied to a CMap syntax to guarantee that the CMap stream can be parsed.

# 6.2 Graphics

## 6.2.2 Output intent

[veraPDF test suite 6-2-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.2%20Output%20intent/veraPDF%20test%20suite%206-2-2-t01-pass-a.pdf): File is a valid PDF/A-1b document: Document contains Output Intent with valid ICC profile

[veraPDF test suite 6-2-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.2%20Output%20intent/veraPDF%20test%20suite%206-2-2-t02-fail-a.pdf): OutputConditionIdentifier does not specify a standard production condition, and DestOutputProfile entry is not present in the OutputIntent dictionary

[veraPDF test suite 6-2-2-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.2%20Output%20intent/veraPDF%20test%20suite%206-2-2-t03-fail-a.pdf): Embedded ICC profile contains incorrect value for deviceClass entry 

[veraPDF test suite 6-2-2-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.2%20Output%20intent/veraPDF%20test%20suite%206-2-2-t03-fail-b.pdf): Embedded ICC profile contains incorrect value for colorSpace entry 

## 6.2.3.2 ICCBased colour spaces

[veraPDF test suite 6-2-3-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-3-2-t01-pass-a.pdf): File is a valid PDF/A-1b document: ICCBased colour spaces contain valid embedded ICC profile streams

## 6.2.3.3 Uncalibrated color space

[veraPDF test suite 6-2-3-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-a.pdf): DeviceRGB colour space is used for inline image; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-b.pdf): DeviceRGB colour space is used in a Form XObject; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-c.pdf): DeviceRGB colour space is used in a Form XObject, but the file does not define the OutputIntent

[veraPDF test suite 6-2-3-3-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-d.pdf): DeviceRGB colour space is used for text fill with text rendering mode 0; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-e.pdf): DeviceRGB colour space is used for text fill with text rendering mode 1; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-f.pdf): DeviceRGB colour space is used for text fill and stroke with text rendering mode 2; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-h.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via b operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-i.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via B operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-j.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via b* operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-k.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via B* operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-l.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via f operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-m.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via F operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-n.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via f* operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-o.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via s operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-p.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via S operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-t.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via " operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-u.pdf): DeviceRGB colour space is used for text stroke with text rendering mode 0; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-fail-v.pdf): DeviceRGB colour space is used for text fill with text rendering mode 1; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-pass-a.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-3-3-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-pass-b.pdf): DeviceCMYK colour space is used in image; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-3-3-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t01-pass-c.pdf): DeviceRGB colour space is used for text; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t02-fail-a.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via ' operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t02-fail-b.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via TJ operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t02-fail-c.pdf): DeviceCMYK colour space is used inside the content stream of a colored tilling pattern; This pattern is used for path drawing on the page via Tj operator; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t02-pass-a.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-3-3-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t02-pass-b.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-3-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-fail-a.pdf): Both the first and the second page have the identical page content, which uses the DeviceRGB color space. In addition, the first page has DefaultRGB key defined pointing to an ICCBased color space. The output intent is not defined. It is expected that the document fails, but all errors are located only on the second page.

[veraPDF test suite 6-2-3-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-fail-b.pdf): A Type3 font glyph uses the DeviceCMYK color space. The document's output intent is RGB-based

[veraPDF test suite 6-2-3-3-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-a.pdf): A named Form XObject, which set CMYK color via K and k operators, is present in a resources dictionary, but is not referenced from the associated content stream. Output intent contains RGB ICC profile 
ISO 19005-1/Cor.2:2011: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005.

[veraPDF test suite 6-2-3-3-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-b.pdf): DeviceRGB colour space is used for path drawing on the page; DefaultRGB uses CalRGB colorspace

[veraPDF test suite 6-2-3-3-t03-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-c.pdf): DeviceCMYK colour space is used for path drawing on the page; DefaultCMYK uses CMYK-ICCbased colorspace

[veraPDF test suite 6-2-3-3-t03-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-d.pdf): DeviceGray colour space is used for path drawing on the page; DefaultGray uses CalGray colorspace

[veraPDF test suite 6-2-3-3-t03-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-e.pdf): An inline image uses the DeviceRGB color space. The output intent is CMYK-based, but the page defines the DefaultRGB entry pointing to an ICCBased color space

[veraPDF test suite 6-2-3-3-t03-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-f.pdf): An image XObject uses the DeviceCMYK color space. The output intent is RGB-based, but the page defines the DefaultCMYK entry pointing to an ICCBased color space

[veraPDF test suite 6-2-3-3-t03-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-g.pdf): DeviceCMYK color space is used in the colored tiling pattern; DefaultCMYK is defined in the pattern resource dictionary and refers to an CMYK-based color space

[veraPDF test suite 6-2-3-3-t03-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-i.pdf): The document uses the DeviceRGB color space. In addition, the page has DefaultRGB key defined pointing to an ICCBased color space. The document's output intent is not defined.

[veraPDF test suite 6-2-3-3-t03-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-j.pdf): The document uses the DeviceRGB color space. In addition, the page has DefaultRGB key defined pointing to an ICCBased color space. The document's output intent is CMYK-based.

[veraPDF test suite 6-2-3-3-t03-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.3%20Uncalibrated%20color%20space/veraPDF%20test%20suite%206-2-3-3-t03-pass-k.pdf): A uncolored tiling pattern is unsed for page description in combination with the DeviceRGB color space. The document does not contain output intent. Both the page content stream and the pattern dictionary define DefaultRGB entry pointing to an ICC-based color space

## 6.2.3.4 Separation and DeviceN colour spaces

[veraPDF test suite 6-2-3-4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-3-4-t01-pass-a.pdf): File is a valid PDF/A-1b document: DeviceN color space with DeviceCMYK alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-3-4-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.3.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-3-4-t01-pass-b.pdf): File is a valid PDF/A-1b document: Separation color space with DeviceCMYK alternate is used in presence of CMYK-based output ICC profile

## 6.2.4 Images

[veraPDF test suite 6-2-4-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.4%20Images/veraPDF%20test%20suite%206-2-4-t03-fail-a.pdf): Inline image contains the Interpolate key, which has value true

[veraPDF test suite 6-2-4-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.4%20Images/veraPDF%20test%20suite%206-2-4-t03-pass-a.pdf): File is a valid PDF/A-1b document: Image dictionary contains the Interpolate key, which has false as value

## 6.2.5 Form XObjects

[veraPDF test suite 6-2-5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.5%20Form%20XObjects/veraPDF%20test%20suite%206-2-5-t02-fail-a.pdf): Document contains a form XObject with Subtype2 key, which has value PS

[veraPDF test suite 6-2-5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.5%20Form%20XObjects/veraPDF%20test%20suite%206-2-5-t02-pass-a.pdf): File is a valid PDF/A-1b document: A named XObject is present in a resources dictionary, but is not referenced from the associated content stream; Document contains XObject with Subtype2 key, which have PS as value 

[veraPDF test suite 6-2-5-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.5%20Form%20XObjects/veraPDF%20test%20suite%206-2-5-t03-fail-a.pdf): Document contains PS key in a form XObject dictionary 

[veraPDF test suite 6-2-5-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.5%20Form%20XObjects/veraPDF%20test%20suite%206-2-5-t03-pass-a.pdf): File is a valid PDF/A-1b document: A named XObject is present in a resources dictionary, but is not referenced from the associated content stream; the XObject dictionary contains the PS key

## 6.2.8 Extended graphics state

[veraPDF test suite 6-2-8-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.8%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-8-t02-pass-a.pdf): File is a valid PDF/A-1b document: A ExtGState dictionary contains the TR2 key with value Default

[veraPDF test suite 6-2-8-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.8%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-8-t03-fail-a.pdf): An ExtGState dictionary contains the RI key with "Custom" values

[veraPDF test suite 6-2-8-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.8%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-8-t03-pass-a.pdf): File is a valid PDF/A-1b document: A ExtGState dictionarys contains the RI key with a RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation Default values

## 6.2.9 Rendering intents

[veraPDF test suite 6-2-9-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.9%20Rendering%20intents/veraPDF%20test%20suite%206-2-9-t01-fail-a.pdf): Inline image contains Intent entry with "Custom" value

[veraPDF test suite 6-2-9-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.9%20Rendering%20intents/veraPDF%20test%20suite%206-2-9-t01-pass-a.pdf): File is a valid PDF/A-1b document: Content stream contains ri operator with RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation values

[veraPDF test suite 6-2-9-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.9%20Rendering%20intents/veraPDF%20test%20suite%206-2-9-t01-pass-b.pdf): File is a valid PDF/A-1b document: Inline images are contains Intent entries with RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation values

## 6.2.10 Content streams

[veraPDF test suite 6-2-10-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.2%20Graphics/6.2.10%20Content%20streams/veraPDF%20test%20suite%206-2-10-t02-pass-a.pdf): File is a valid PDF/A-1b document: Named XObject present in a resources dictionary, but is not referenced from the associated content stream; this XObject contains unknow operators in the content stream
ISO 19005-1:2005/Cor 2:2011: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005

# 6.3 Fonts

## 6.3.3.1 General

[veraPDF test suite 6-3-3-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.3.1%20General/veraPDF%20test%20suite%206-3-3-1-t01-fail-a.pdf): Ordering entries in CIDSystemInfo and CMap dictionaries are not compatible

[veraPDF test suite 6-3-3-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.3.1%20General/veraPDF%20test%20suite%206-3-3-1-t01-fail-b.pdf): Registry entries in CIDSystemInfo and CMap dictionaries are not compatible

[veraPDF test suite 6-3-3-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.3.1%20General/veraPDF%20test%20suite%206-3-3-1-t01-pass-a.pdf): File is a valid PDF/A-1b document: Document contains compatible CIDSystemInfo entries

## 6.3.3.2 CIDFonts

[veraPDF test suite 6-3-3-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.3.2%20CIDFonts/veraPDF%20test%20suite%206-3-3-2-t01-pass-a.pdf): File is a valid PDF/A-1b document: Embedded Type 2 CIDFont which is used with text rendering mode 3, does not contain a CIDToGIDMap entry

[veraPDF test suite 6-3-3-2-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.3.2%20CIDFonts/veraPDF%20test%20suite%206-3-3-2-t01-pass-b.pdf): File is a valid PDF/A-1b document: Embedded Type 2 CIDFont contain a CIDToGIDMap entry. The value of CIDToGIDMap is a name Identity

## 6.3.5 Font subsets

[veraPDF test suite 6-3-5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t02-fail-a.pdf): The FontDescriptor of Type 1 font does not contain a CharSet

[veraPDF test suite 6-3-5-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t02-fail-b.pdf): The FontDescriptor of Type 1 font contains a CharSet which value is an empty string

[veraPDF test suite 6-3-5-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t02-fail-c.pdf): The FontDescriptor of Type 1 font contains a CharSet string listing not all character names defined in the font subset

[veraPDF test suite 6-3-5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t02-pass-a.pdf): The FontDescriptor of Type 1 font contains CharSet string listing the character names defined in the font subset and some extra names

[veraPDF test suite 6-3-5-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t02-pass-b.pdf): The FontDescriptor of Type 1 font contains a CharSet string listing those character names which are used for rendering and defined in the font subset

[veraPDF test suite 6-3-5-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t03-fail-a.pdf): The FontDescriptor of CIDFont does not contain a CIDSet stream

[veraPDF test suite 6-3-5-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t03-fail-b.pdf): The FontDescriptor of CIDFont contains a CIDSet stream which does not list all character names of glyphs present in the embedded font file

[veraPDF test suite 6-3-5-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.5%20Font%20subsets/veraPDF%20test%20suite%206-3-5-t03-fail-c.pdf): The FontDescriptor of CIDFont contains an empty CIDSet stream

## 6.3.6 Font metrics

[veraPDF test suite 6-3-6-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.6%20Font%20metrics/veraPDF%20test%20suite%206-3-6-t01-fail-a.pdf): Width information for rendered glyphs is incosistent in Type3 font

[veraPDF test suite 6-3-6-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.3%20Fonts/6.3.6%20Font%20metrics/veraPDF%20test%20suite%206-3-6-t01-pass-a.pdf): File is a valid PDF/A-1b document: In embedded font, which not used for rendering, the glyphs width information are not consistent in the font dictionary and in the embedded font program 

# 6.4 Transparency

[veraPDF test suite 6-4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.4%20Transparency/veraPDF%20test%20suite%206-4-t01-pass-a.pdf): SMask key is present in an ExtGState dictionary with value None

[veraPDF test suite 6-4-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.4%20Transparency/veraPDF%20test%20suite%206-4-t02-fail-b.pdf): A Group object with an S key with a value of Transparency is included in a page dictionary
ISO 19005-1:2005/Cor 2:2011:  A Group object with an S key with a value of Transparency shall not be included in a page dictionary

[veraPDF test suite 6-4-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.4%20Transparency/veraPDF%20test%20suite%206-4-t03-pass-a.pdf): The BM, CA, ca keys are present in an ExtGState object with allowed values

[veraPDF test suite 6-4-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.4%20Transparency/veraPDF%20test%20suite%206-4-t03-pass-b.pdf): The CA and ca keys are present in an ExtGState objects with 1.0000001 and 0.9999999 values

[veraPDF test suite 6-4-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.4%20Transparency/veraPDF%20test%20suite%206-4-t04-fail-a.pdf)
# 6.5 Annotations

## 6.5.3 Annotation dictionaries

[veraPDF test suite 6-5-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.5%20Annotations/6.5.3%20Annotation%20dictionaries/veraPDF%20test%20suite%206-5-3-t01-fail-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is appearance stream
ISO 19005-1:2005/Cor.2:2011 - If an annotation dictionary's Subtype key has a value of Widget and its FT key has a value of Btn, the value of the N key shall be an appearance subdictionary; otherwise the value of the N key shall be an appearance stream.

[veraPDF test suite 6-5-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.5%20Annotations/6.5.3%20Annotation%20dictionaries/veraPDF%20test%20suite%206-5-3-t01-pass-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is appearance subdictionary
ISO 19005-1:2005/Cor.2:2011 - If an annotation dictionary's Subtype key has a value of Widget and its FT key has a value of Btn, the value of the N key shall be an appearance subdictionary; otherwise the value of the N key shall be an appearance stream.

# 6.6 Actions

## 6.6.1 General

[veraPDF test suite 6-6-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.6%20Actions/6.6.1%20General/veraPDF%20test%20suite%206-6-1-t01-fail-a.pdf): Hide action not allowed in annotation

[veraPDF test suite 6-6-1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.6%20Actions/6.6.1%20General/veraPDF%20test%20suite%206-6-1-t02-pass-a.pdf): Bookmarks contains allowed Named actions 

## 6.6.2 Trigger events

[veraPDF test suite 6-6-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.6%20Actions/6.6.2%20Trigger%20events/veraPDF%20test%20suite%206-6-2-t01-fail-a.pdf): A Widget annotation dictionary shall not include an AA entry for an additional-actions dictionary

# 6.7 Metadata

## 6.7.2 Properties

[veraPDF test suite 6-7-2-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-a.pdf): The property "Author" is not permitted in XMP Basic schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-b.pdf): The property "Description" is not permitted in XMP Basic schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-c.pdf): The property "Label" is not permitted in XMP Basic schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-d.pdf): The property "Rating" is not permitted in XMP Basic schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-e.pdf): The property "Title" is not permitted in XMP Basic schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-f.pdf): The property "Copyright" is not permitted in XMP Rights Management schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-g.pdf): The property "Manifest" is not permitted in XMP Media Management schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-h.pdf): The property "Colorants" is not permitted in XMP Paged-Text schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-i.pdf): The property "Fonts" is not permitted in XMP Paged-Text schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-j.pdf): The property "PlateNames" is not permitted in XMP Paged-Text schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-k.pdf): The property "Author" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-l.pdf): The property "BaseURL" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-m.pdf): The property "CreationDate" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-n.pdf): The property "Creator" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-o.pdf): The property "ModDate" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-p.pdf): The property "Subject" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-q.pdf): The property "Title" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-r.pdf): The property "Trapped" is not permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-s.pdf): The property "Author" is not permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-t.pdf): The property "Copyright" is not permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-u.pdf): The property "History" is not permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t03-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t03-fail-v.pdf): The property "Title" is not permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t04-fail-a.pdf): The Camera Raw Schema is not defined in XMP 2004

[veraPDF test suite 6-7-2-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t04-fail-b.pdf): The EXIF Schema for Additional EXIF Properties is not defined in XMP 2004

[veraPDF test suite 6-7-2-t04-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t04-fail-c.pdf): The XMP Dynamic Media Schema is not defined in XMP 2004

[veraPDF test suite 6-7-2-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t05-pass-a.pdf): Page metadata is compressed

[veraPDF test suite 6-7-2-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-a.pdf): The property "contributor", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-b.pdf): The property "coverage", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-c.pdf): The property "creator", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-d.pdf): The property "date", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-e.pdf): The property "description", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-f.pdf): The property "format", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-g.pdf): The property "identifier", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-i.pdf): The property "publisher", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-j.pdf): The property "relation", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-k.pdf): The property "rights", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-l.pdf): The property "source", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-m.pdf): The property "subject", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-n.pdf): The property "title", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-o.pdf): The property "type", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-fail-p.pdf): The property "creator", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t06-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-a.pdf): The property "contributor" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-b.pdf): The property "coverage" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-c.pdf): The property "creator" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-d.pdf): The property "date" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-e.pdf): The property "description" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-f.pdf): The property "format" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-g.pdf): The property "identifier" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-h.pdf): The property "language" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-i.pdf): The property "publisher" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-j.pdf): The property "relation" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-k.pdf): The property "rights" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-l.pdf): The property "source" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-m.pdf): The property "subject" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-n.pdf): The property "title" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-o.pdf): The property "type" is permitted in Dublin Core Schema in XMP 2004

[veraPDF test suite 6-7-2-t06-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t06-pass-p.pdf): The property "language", which is permitted in Dublin Core Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-a.pdf): The property "Advisory", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-b.pdf): The property "BaseURL", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-c.pdf): The property "CreateDate", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-d.pdf): The property "CreatorTool", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-e.pdf): The property "Identifier", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-f.pdf): The property "MetadataDate", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-g.pdf): The property "ModifyDate", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-h.pdf): The property "Nickname", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-i.pdf): The property "Thumbnails", which  is permitted in XMP Basic Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t07-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-fail-j.pdf): The property "Identifier" with "xmpidq:Scheme" qualifier, which  is permitted in XMP Basic Schema in XMP 2004; This predefined property is not used in accordance with definition	

[veraPDF test suite 6-7-2-t07-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-a.pdf): The property "Advisory" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-b.pdf): The property "BaseURL" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-c.pdf): The property "CreateDate" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-d.pdf): The property "CreatorTool" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-e.pdf): The property "Identifier" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-f.pdf): The property "MetadataDate" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-g.pdf): The property "ModifyDate" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-h.pdf): The property "Nickname" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-i.pdf): The property "Thumbnails" is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t07-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t07-pass-j.pdf): The property "Identifier", which is qualified with xmpodq:Scheme, is permitted in XMP Basic Schema in XMP 2004

[veraPDF test suite 6-7-2-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-fail-a.pdf): The property "Certificate", which is permitted  in XMP Rights Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t08-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-fail-b.pdf): The property "Marked", which is permitted  in XMP Rights Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t08-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-fail-c.pdf): The property "Owner", which is permitted  in XMP Rights Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t08-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-fail-d.pdf): The property "UsageTerms", which is permitted  in XMP Rights Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t08-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-fail-e.pdf): The property "WebStatement", which is permitted in XMP Rights Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t08-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-pass-a.pdf): The property "Certificate" is permitted in XMP Rights Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t08-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-pass-b.pdf): The property "Marked" is permitted in XMP Rights Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t08-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-pass-c.pdf): The property "Owner" is permitted in XMP Rights Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t08-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-pass-d.pdf): The property "UsageTerms" is permitted in XMP Rights Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t08-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t08-pass-e.pdf): The property "WebStatement" is permitted in XMP Rights Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-a.pdf): The property "DerivedFrom", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-b.pdf): The property "DocumentID", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-c.pdf): The property "History", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-d.pdf): The property "ManagedFrom", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-e.pdf): The property "Manager", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-f.pdf): The property "ManageTo", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-g.pdf): The property "ManageUI", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-h.pdf): The property "ManagerVariant", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-i.pdf): The property "RenditionClass", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-k.pdf): The property "RenditionParams", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-l.pdf): The property "VersionID", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-m.pdf): The property "Versions", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-n.pdf): The property "LastURL", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-o.pdf): The property "RenditionOf", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-p.pdf): The property "SaveID", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-fail-q.pdf): The property "InstanceID", which is permitted in XMP Media Management Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t09-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-a.pdf): The property "DerivedFrom" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-b.pdf): The property "DocumentID" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-c.pdf): The property "History" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-d.pdf): The property "ManagedFrom" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-e.pdf): The property "Manager" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-f.pdf): The property "ManageTo" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-g.pdf): The property "ManageUI" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-h.pdf): The property "ManagerVariant" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-i.pdf): The property "RenditionClass" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-k.pdf): The property "RenditionParams" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-l.pdf): The property "VersionID" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-m.pdf): The property "Versions" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-n.pdf): The property "LastURL" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-o.pdf): The property "RenditionOf" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-p.pdf): The property "SaveID" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t09-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t09-pass-q.pdf): The property "InstanceID" is permitted in XMP Media Management Schema in XMP 2004

[veraPDF test suite 6-7-2-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t10-fail-a.pdf): The property "JobRef", which is permitted in XMP Basic Job Ticket Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t10-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t10-pass-a.pdf): The property "JobRef" is permitted in XMP Basic Job Ticket Schema in XMP 2004

[veraPDF test suite 6-7-2-t11-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t11-fail-a.pdf): The property "MaxPageSize", which is permitted in XMP Paged-Text Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t11-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t11-fail-b.pdf): The property "NPages", which is permitted in XMP Paged-Text Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t11-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t11-pass-a.pdf): The property "MaxPageSize" is permitted in XMP Paged-Text Schema in XMP 2004

[veraPDF test suite 6-7-2-t11-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t11-pass-b.pdf): The property "NPages" is permitted in XMP Paged-Text Schema in XMP 2004

[veraPDF test suite 6-7-2-t12-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-fail-a.pdf): The property "Keywords", which is permitted in Adobe PDF Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t12-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-fail-b.pdf): The property "PDFVersion", which is permitted in Adobe PDF Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t12-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-fail-c.pdf): The property "Producer", which is permitted in Adobe PDF Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t12-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-pass-a.pdf): The property "Keywords" is permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t12-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-pass-b.pdf): The property "PDFVersion" is permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t12-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t12-pass-c.pdf): The property "Producer" is permitted in Adobe PDF Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-a.pdf): The property "AuthorsPosition", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-b.pdf): The property "CaptionWriter", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-c.pdf): The property "Category", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-d.pdf): The property "City", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-e.pdf): The property "Country", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-f.pdf): The property "Credit", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-g.pdf): The property "DateCreated", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-h.pdf): The property "Headline", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-i.pdf): The property "Instructions", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-j.pdf): The property "Source", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-k.pdf): The property "State", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-l.pdf): The property "SupplementalCategories", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-m.pdf): The property "TransmissionReference", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-fail-n.pdf): The property "Urgency", which is permitted in Photoshop Schema in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t13-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-a.pdf): The property "AuthorsPosition" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-b.pdf): The property "CaptionWriter" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-c.pdf): The property "Category" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-d.pdf): The property "City" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-e.pdf): The property "Country" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-f.pdf): The property "Credit" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-g.pdf): The property "DateCreated" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-h.pdf): The property "Headline" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-i.pdf): The property "Instructions" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-j.pdf): The property "Source" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-k.pdf): The property "State" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-l.pdf): The property "SupplementalCategories" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-m.pdf): The property "TransmissionReference" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t13-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t13-pass-n.pdf): The property "Urgency" is permitted in Photoshop Schema in XMP 2004

[veraPDF test suite 6-7-2-t14-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-a.pdf): The property "ImageWidth", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-b.pdf): The property "ImageLength", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-c.pdf): The property "BitsPerSample", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-d.pdf): The property "Compression", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-e.pdf): The property "PhotometricInterpretation", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-f.pdf): The property "Orientation", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-g.pdf): The property "SamplesPerPixel", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-h.pdf): The property "PlanarConfiguration", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-i.pdf): The property "YCbCrSubSampling", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-j.pdf): The property "YCbCrPositioning", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-k.pdf): The property "XResolution", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-l.pdf): The property "YResolution", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-m.pdf): The property "ResolutionUnit", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-n.pdf): The property "TransferFunction", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-o.pdf): The property "WhitePoint", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-p.pdf): The property "PrimaryChromaticities", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-q.pdf): The property "YCbCrCoefficients", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-r.pdf): The property "ReferenceBlackWhite", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-s.pdf): The property "DateTime", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-t.pdf): The property "ImageDescription", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-u.pdf): The property "Make", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-v.pdf): The property "Model", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-w.pdf): The property "Software", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-x.pdf): The property "Artist", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-fail-y.pdf): The property "Copyright", which is permitted in EXIF Schema for TIFF Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t14-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-a.pdf): The property "ImageWidth" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-b.pdf): The property "ImageLength" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-c.pdf): The property "BitsPerSample" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-d.pdf): The property "Compression" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-e.pdf): The property "PhotometricInterpretation" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-f.pdf): The property "Orientation" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-g.pdf): The property "SamplesPerPixel" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-h.pdf): The property "PlanarConfiguration" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-i.pdf): The property "YCbCrSubSampling" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-j.pdf): The property "YCbCrPositioning" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-k.pdf): The property "XResolution" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-l.pdf): The property "YResolution" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-m.pdf): The property "ResolutionUnit" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-n.pdf): The property "TransferFunction" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-o.pdf): The property "WhitePoint" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-p.pdf): The property "PrimaryChromaticities" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-q.pdf): The property "YCbCrCoefficients" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-r.pdf): The property "ReferenceBlackWhite" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-s.pdf): The property "DateTime" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-t.pdf): The property "ImageDescription" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-u.pdf): The property "Make" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-v.pdf): The property "Model" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-w.pdf): The property "Software" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-x.pdf): The property "Artist" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t14-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t14-pass-y.pdf): The property "Copyright" is permitted in EXIF Schema for TIFF Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-a.pdf): The property "ExifVersion", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-b.pdf): The property "FlashpixVersion", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-c.pdf): The property "ColorSpace", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-d.pdf): The property "ComponentsConfiguration", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-e.pdf): The property "CompressedBitsPerPixel", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-f.pdf): The property "PixelXDimension", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-g.pdf): The property "PixelYDimension", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-h.pdf): The property "MakerNote", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-i.pdf): The property "UserComment", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-j.pdf): The property "RelatedSoundFile", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-k.pdf): The property "DateTimeOriginal", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-l.pdf): The property "DateTimeDigitized", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-m.pdf): The property "MeteringMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-n.pdf): The property "ExposureTime", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-o.pdf): The property "FNumber", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-p.pdf): The property "ExposureProgram", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-q.pdf): The property "SpectralSensitivity", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-r.pdf): The property "ISOSpeedRatings", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-s.pdf): The property "OECF", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-t.pdf): The property "ShutterSpeedValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-u.pdf): The property "ApertureValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-v.pdf): The property "BrightnessValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-w.pdf): The property "ExposureBiasValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-x.pdf): The property "MaxApertureValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-fail-y.pdf): The property "SubjectDistance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t15-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-a.pdf): The property "ExifVersion" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-b.pdf): The property "FlashpixVersion" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-c.pdf): The property "ColorSpace" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-d.pdf): The property "ComponentsConfiguration" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-e.pdf): The property "CompressedBitsPerPixel" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-f.pdf): The property "PixelXDimension" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-g.pdf): The property "PixelYDimension" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-h.pdf): The property "MakerNote" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-i.pdf): The property "UserComment" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-j.pdf): The property "RelatedSoundFile" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-k.pdf): The property "DateTimeOriginal" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-l.pdf): The property "DateTimeDigitized" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-m.pdf): The property "MeteringMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-n.pdf): The property "ExposureTime" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-o.pdf): The property "FNumber" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-p.pdf): The property "ExposureProgram" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-q.pdf): The property "SpectralSensitivity" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-r.pdf): The property "ISOSpeedRatings" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-s.pdf): The property "OECF" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-t.pdf): The property "ShutterSpeedValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-u.pdf): The property "ApertureValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-v.pdf): The property "BrightnessValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-w.pdf): The property "ExposureBiasValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-x.pdf): The property "MaxApertureValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t15-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t15-pass-y.pdf): The property "SubjectDistance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-a.pdf): The property "LightSource", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-b.pdf): The property "Flash", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-c.pdf): The property "FocalLength", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-d.pdf): The property "SubjectArea", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-e.pdf): The property "FlashEnergy", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-f.pdf): The property "SpatialFrequencyResponse", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-g.pdf): The property "FocalPlaneXResolution", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-h.pdf): The property "FocalPlaneYResolution", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-i.pdf): The property "FocalPlaneResolutionUnit", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-j.pdf): The property "Sharpness", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-k.pdf): The property "SubjectLocation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-l.pdf): The property "ExposureIndex", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-m.pdf): The property "SensingMethod", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-n.pdf): The property "FileSource", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-o.pdf): The property "SceneType", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-p.pdf): The property "CFAPattern", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-q.pdf): The property "CustomRendered", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-r.pdf): The property "ExposureMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-s.pdf): The property "WhiteBalance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-t.pdf): The property "DigitalZoomRatio", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-u.pdf): The property "FocalLengthIn35mmFilm", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-v.pdf): The property "SceneCaptureType", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-w.pdf): The property "GainControl", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-x.pdf): The property "Contrast", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-fail-y.pdf): The property "Saturation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t16-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-a.pdf): The property "LightSource" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-b.pdf): The property "Flash" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-c.pdf): The property "FocalLength" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-d.pdf): The property "SubjectArea" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-e.pdf): The property "FlashEnergy" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-f.pdf): The property "SpatialFrequencyResponse" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-g.pdf): The property "FocalPlaneXResolution" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-h.pdf): The property "FocalPlaneYResolution" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-i.pdf): The property "FocalPlaneResolutionUnit" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-j.pdf): The property "Sharpness" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-k.pdf): The property "SubjectLocation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-l.pdf): The property "ExposureIndex" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-m.pdf): The property "SensingMethod" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-n.pdf): The property "FileSource" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-o.pdf): The property "SceneType" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-p.pdf): The property "CFAPattern" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-q.pdf): The property "CustomRendered" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-r.pdf): The property "ExposureMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-s.pdf): The property "WhiteBalance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-t.pdf): The property "DigitalZoomRatio" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-u.pdf): The property "FocalLengthIn35mmFilm" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-v.pdf): The property "SceneCaptureType" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-w.pdf): The property "GainControl" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-x.pdf): The property "Contrast" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t16-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t16-pass-y.pdf): The property "Saturation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-a.pdf): The property "DeviceSettingDescription", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-b.pdf): The property "SubjectDistanceRange", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-c.pdf): The property "ImageUniqueID", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-d.pdf): The property "GPSVersionID", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-e.pdf): The property "GPSLatitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-f.pdf): The property "GPSLongitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-g.pdf): The property "GPSAltitudeRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-h.pdf): The property "GPSAltitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-i.pdf): The property "GPSTimeStamp", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-j.pdf): The property "GPSSatellites", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-k.pdf): The property "GPSStatus", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-l.pdf): The property "GPSMeasureMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-m.pdf): The property "GPSDOP", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-n.pdf): The property "GPSSpeedRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-o.pdf): The property "GPSSpeed", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-p.pdf): The property "GPSTrackRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-q.pdf): The property "GPSTrack", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-r.pdf): The property "GPSImgDirectionRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-s.pdf): The property "GPSImgDirection", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-t.pdf): The property "GPSMapDatum", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-u.pdf): The property "GPSDestLatitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-v.pdf): The property "GPSDestLongitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-w.pdf): The property "GPSDestBearingRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-x.pdf): The property "GPSDestBearing", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-y.pdf): The property "GPSDestDistanceRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-fail-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-fail-z.pdf): The property "GPSDestDistance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t17-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-a.pdf): The property "DeviceSettingDescription" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-b.pdf): The property "SubjectDistanceRange" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-c.pdf): The property "ImageUniqueID" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-d.pdf): The property "GPSVersionID" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-e.pdf): The property "GPSLatitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-f.pdf): The property "GPSLongitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-g.pdf): The property "GPSAltitudeRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-h.pdf): The property "GPSAltitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-i.pdf): The property "GPSTimeStamp" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-j.pdf): The property "GPSSatellites" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-k.pdf): The property "GPSStatus" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-l.pdf): The property "GPSMeasureMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-m.pdf): The property "GPSDOP" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-n.pdf): The property "GPSSpeedRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-o.pdf): The property "GPSSpeed" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-p.pdf): The property "GPSTrackRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-q.pdf): The property "GPSTrack" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-r.pdf): The property "GPSImgDirectionRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-s.pdf): The property "GPSImgDirection" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-t.pdf): The property "GPSMapDatum" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-u.pdf): The property "GPSDestLatitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-v.pdf): The property "GPSDestLongitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-w.pdf): The property "GPSDestBearingRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-x.pdf): The property "GPSDestBearing" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-y.pdf): The property "GPSDestDistanceRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t17-pass-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t17-pass-z.pdf): The property "GPSDestDistance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t18-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-fail-a.pdf): The property "GPSProcessingMethod", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t18-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-fail-b.pdf): The property "GPSAreaInformation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t18-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-fail-c.pdf): The property "GPSDifferential", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004, is not used in accordance with definition

[veraPDF test suite 6-7-2-t18-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-pass-a.pdf): The property "GPSProcessingMethod" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t18-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-pass-b.pdf): The property "GPSAreaInformation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

[veraPDF test suite 6-7-2-t18-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.2%20Properties/veraPDF%20test%20suite%206-7-2-t18-pass-c.pdf): The property "GPSDifferential" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2004

## 6.7.3 Document information dictionary

[veraPDF test suite 6-7-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t01-fail-a.pdf): The value of CreationDate entry from the document information dictionary and XMP property xmp:CreateDate are not equivalent

[veraPDF test suite 6-7-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t01-pass-a.pdf): The value of CreationDate entry from the document information dictionary and XMP property xmp:CreateDate are equivalent

[veraPDF test suite 6-7-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t02-fail-a.pdf): The value of Title entry from the document information dictionary and XMP property dc:title are not equivalent

[veraPDF test suite 6-7-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t02-pass-a.pdf): The value of Title entry from the document information dictionary and XMP property dc:title are equivalent

[veraPDF test suite 6-7-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t03-fail-a.pdf): Author mismatch between Info dictionary and XMP metadata. dc:creator contains more than one entry

[veraPDF test suite 6-7-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t03-fail-b.pdf): The value of Author entry from the document information dictionary and XMP property dc:creator are not equivalent

[veraPDF test suite 6-7-3-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t03-pass-a.pdf): The value of Author entry from the document information dictionary and XMP property dc:creator are equivalent

[veraPDF test suite 6-7-3-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t04-fail-a.pdf): The value of Subject entry from the document information dictionary and XMP property dc:description are not equivalent

[veraPDF test suite 6-7-3-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t04-pass-a.pdf): The value of Subject entry from the document information dictionary and XMP property dc:description are equivalent

[veraPDF test suite 6-7-3-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t05-fail-a.pdf): The value of Keywords entry from the document information dictionary and XMP property pdf:Keywords are not equivalent

[veraPDF test suite 6-7-3-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t05-pass-a.pdf): The value of Keywords entry from the document information dictionary and XMP property pdf:Keywords are equivalent

[veraPDF test suite 6-7-3-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t06-fail-a.pdf): The value of Creator entry from the document information dictionary and XMP property xmp:CreatorTool are not equivalent

[veraPDF test suite 6-7-3-t06-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t06-pass-a.pdf): The value of Creator entry from the document information dictionary and XMP property xmp:CreatorTool are equivalent

[veraPDF test suite 6-7-3-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t07-fail-a.pdf): The value of Producer entry from the document Info dictionary and XMP property pdf:Producer are not equivalent

[veraPDF test suite 6-7-3-t07-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t07-pass-a.pdf): The value of Producer entry from the document Info dictionary and XMP property pdf:Producer are equivalent

[veraPDF test suite 6-7-3-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t08-fail-a.pdf): The value of ModDate entry from the document Info dictionary and XMP property xmp:ModifyDate are not equivalent

[veraPDF test suite 6-7-3-t08-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.3%20Document%20information%20dictionary/veraPDF%20test%20suite%206-7-3-t08-pass-a.pdf): The value of ModDate entry from the document Info dictionary and XMP property xmp:ModifyDate are equivalent

## 6.7.8 Extension schemas

[veraPDF test suite 6-7-8-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.8%20Extension%20schemas/veraPDF%20test%20suite%206-7-8-t04-fail-a.pdf): A PDF/A Field Schema namespace prefix is not "pdfaField"

[veraPDF test suite 6-7-8-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.8%20Extension%20schemas/veraPDF%20test%20suite%206-7-8-t05-fail-a.pdf): A PDF/A Property Schema namespace prefix is not "pdfaProperty"

[veraPDF test suite 6-7-8-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.8%20Extension%20schemas/veraPDF%20test%20suite%206-7-8-t06-fail-a.pdf): A PDF/A Schema Description Schema namespace prefix is not "pdfaSchema"

[veraPDF test suite 6-7-8-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.8%20Extension%20schemas/veraPDF%20test%20suite%206-7-8-t07-fail-a.pdf): A PDF/A ValueType Schema namespace prefix is not "pdfaType"

## 6.7.9 Validation

[veraPDF test suite 6-7-9-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t01-pass-a.pdf): rdf:about entries are different in the document Metadata

[veraPDF test suite 6-7-9-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t02-pass-a.pdf): rdf:about is different in the page Metadata

[veraPDF test suite 6-7-9-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-a.pdf): File is a valid PDF/A-1b document: the PDF document contains valid a XMP Metadata package in UTF-8 encoding. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-b.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-8 encoding. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-c.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-8 encoding with the corresponding byte order marker. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-d.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-8 encoding with the corresponding byte order marker. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-e.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 LE encoding. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-f.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 LE encoding. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-g.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 LE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-h.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 LE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-i.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 BE encoding. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-j.pdf): File is a valid PDF/A-1b document: the PDF document contains valid XMP Metadata in UTF-16 BE encoding. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-k.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 BE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-l.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-16 BE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-m.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 LE encoding. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-n.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 LE encoding. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-o.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 LE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-p.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 LE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-q.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 BE encoding. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-r.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 BE encoding. The value of "begin" attribute is specified in double quotes

[veraPDF test suite 6-7-9-t04-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-s.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 BE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in single quotes

[veraPDF test suite 6-7-9-t04-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.9%20Validation/veraPDF%20test%20suite%206-7-9-t04-pass-t.pdf): File is a valid PDF/A-1b document: the PDF document contains a valid XMP Metadata package in UTF-32 BE encoding with the corresponding byte order marker. The value of "begin" attribute is specified in double quotes

## 6.7.11 Version and conformance level identification

[veraPDF test suite 6-7-11-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.11%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-7-11-t02-fail-a.pdf): Required "part" property is missing in the PDF/A identification schema

[veraPDF test suite 6-7-11-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.11%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-7-11-t03-fail-a.pdf): Required "conformance" property is missing in the PDF/A identification schema

[veraPDF test suite 6-7-11-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.11%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-7-11-t04-fail-a.pdf): The "corr" property of the PDF Identification Schema is used in the XMP Metadata, but is neither predefined, notr defined in the extension schema

[veraPDF test suite 6-7-11-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.7%20Metadata/6.7.11%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-7-11-t05-fail-a.pdf): Wrong prefix is used for a PDF/A Identification Schema

# 6.9 Interactive Forms

[veraPDF test suite 6-9-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.9%20Interactive%20Forms/veraPDF%20test%20suite%206-9-t01-fail-a.pdf): Text form field doesn't have an appereance dictionary

[veraPDF test suite 6-9-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.9%20Interactive%20Forms/veraPDF%20test%20suite%206-9-t01-fail-b.pdf): Signature form field doesn't have an appereance dictionary

[veraPDF test suite 6-9-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.9%20Interactive%20Forms/veraPDF%20test%20suite%206-9-t01-fail-c.pdf): Choice form field doesn't have an appereance dictionary

[veraPDF test suite 6-9-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-1b/6.9%20Interactive%20Forms/veraPDF%20test%20suite%206-9-t01-fail-d.pdf): Button form field doesn't have an appereance dictionary

