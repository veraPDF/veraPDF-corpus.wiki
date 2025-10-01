# 6.1 File structure

## 6.1.2 File header

[veraPDF test suite 6-1-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-a.pdf): Invalid file header: %PDF-2.0

[veraPDF test suite 6-1-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-b.pdf): The file header does not begin at zero offset

[veraPDF test suite 6-1-2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-c.pdf): Invalid file header: %PDF-1.70

[veraPDF test suite 6-1-2-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-d.pdf): Invalid file header: %PDF-1.9

[veraPDF test suite 6-1-2-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t01-fail-e.pdf): The file header is not followed by a single EOL marker

[veraPDF test suite 6-1-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-a.pdf): The file header is not compliant with PDF/A: the comment following the file header has less than 4 characters

[veraPDF test suite 6-1-2-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-b.pdf): The file header is not compliant with PDF/A: the line following the file header is not a comment

[veraPDF test suite 6-1-2-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-c.pdf): The file header is not compliant with PDF/A: the comment following the file header contains ANSI characters in the first four bytes

[veraPDF test suite 6-1-2-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-fail-d.pdf): The file header is not compliant with PDF/A: the comment not followed by EOL after the file header

[veraPDF test suite 6-1-2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.2%20File%20header/veraPDF%20test%20suite%206-1-2-t02-pass-a.pdf): The file is a valid PDF/A-2b document: the comment following the file header contains ANSI characters after the first four binary bytes

## 6.1.3 File trailer

[veraPDF test suite 6-1-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-fail-a.pdf): The file trailer dictionary not contain the ID keyword

[veraPDF test suite 6-1-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-fail-b.pdf): The file trailer dictionary contain the ID keyword whose value is not File Identifiers as defined in ISO 32000-1:2008, 14.4

[veraPDF test suite 6-1-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-fail-c.pdf): Linearized file: ID is missing in the main page trailer

[veraPDF test suite 6-1-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t01-pass-a.pdf): File is a valid PDF/A-2b document: Linearized file: ID  is missing in the last trailer dictionary, but is present in the first page trailer

[veraPDF test suite 6-1-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.3%20File%20trailer/veraPDF%20test%20suite%206-1-3-t02-fail-a.pdf): The keyword Encrypt is present in the trailer dictionary

## 6.1.4 Cross reference table

[veraPDF test suite 6-1-4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t01-fail-a.pdf): Cross reference subsection is incorrectly formatted: the xref keyword and the following cross reference subsection header are separated by the SPACE and the EOL marker

[veraPDF test suite 6-1-4-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.4%20Cross%20reference%20table/veraPDF%20test%20suite%206-1-4-t01-fail-b.pdf): Cross reference subsection is incorrectly formatted: the xref keyword and the following cross reference subsection header are separated by two LF characters

## 6.1.5 Document information dictionary

[veraPDF test suite 6-1-5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.5%20Document%20information%20dictionary/veraPDF%20test%20suite%206-1-5-t01-pass-a.pdf): The file is a valid PDF/A-2b document: Document information dictionary is not consistent with the document XMP metadata

## 6.1.6 String objects

[veraPDF test suite 6-1-6-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t01-fail-a.pdf): A string object in hexadecimal format contains odd number of non-white-space characters

[veraPDF test suite 6-1-6-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t01-pass-a.pdf): The file is a valid PDF/A-2b document: All String obejcts in hexadecimal format have even number of non-white-space characters in the range 0 to 9, A to F or a to f

[veraPDF test suite 6-1-6-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.6%20String%20objects/veraPDF%20test%20suite%206-1-6-t02-fail-a.pdf): Several string objects in hexadecimal format contain non-white-space symbols outside the range 0 to 9, A to F or a to f

## 6.1.7.1 General

[veraPDF test suite 6-1-7-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t01-fail-a.pdf): The stream keyword is followed by a CARRIAGE RETURN (0Dh)

[veraPDF test suite 6-1-7-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t01-fail-b.pdf): The stream keyword has extra white-space character before EOL marker

[veraPDF test suite 6-1-7-1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t02-fail-a.pdf): The endstream keyword is not preceded by an EOL marker

[veraPDF test suite 6-1-7-1-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t03-fail-a.pdf): The value of the Length key does not match the actual number of bytes in the stream
TWG: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005 except for clauses 6.1.2 to 6.1.11.

[veraPDF test suite 6-1-7-1-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t04-fail-a.pdf): A stream dictionary contains the F key

[veraPDF test suite 6-1-7-1-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t04-fail-b.pdf): A stream dictionary contains the F and FFilter keys

[veraPDF test suite 6-1-7-1-t04-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.7.1%20General/veraPDF%20test%20suite%206-1-7-1-t04-fail-c.pdf): A stream dictionary contains the F, FFilter, FDecodeParams keys

## 6.1.8 Name objects

[veraPDF test suite 6-1-8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.8%20Name%20objects/veraPDF%20test%20suite%206-1-8-t01-fail-a.pdf): The colorant name in a DeviceN colour space is not a valid UTF-8 string

[veraPDF test suite 6-1-8-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.8%20Name%20objects/veraPDF%20test%20suite%206-1-8-t01-fail-b.pdf): The colorant name in a Separation colour space is not a valid UTF-8 string

## 6.1.9 Indirect objects

[veraPDF test suite 6-1-9-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t01-fail-a.pdf): The object number and generation number are not separated by a single white-space character

[veraPDF test suite 6-1-9-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t02-fail-a.pdf): The generation number and obj keyword are not separated by a single white-space character

[veraPDF test suite 6-1-9-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t03-fail-a.pdf): The object number is not preceded by an EOL marker

[veraPDF test suite 6-1-9-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t03-fail-b.pdf): The endobj keyword is not preceded by an EOL marker

[veraPDF test suite 6-1-9-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t03-fail-c.pdf): The endobj keyword is not preceded by an EOL marker: An extra space character located before endobj keyword

[veraPDF test suite 6-1-9-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t04-fail-a.pdf): The obj keyword is not followed by an EOL marker

[veraPDF test suite 6-1-9-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.9%20Indirect%20objects/veraPDF%20test%20suite%206-1-9-t04-fail-b.pdf): The endobj keyword is not followed by an EOL marker

## 6.1.10 Inline image dictionaries

[veraPDF test suite 6-1-10-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.10%20Inline%20image%20dictionaries/veraPDF%20test%20suite%206-1-10-t01-fail-a.pdf): LZW compression used in Inline Image; the F entry has value "LZW" in the Inline Image dictionary

[veraPDF test suite 6-1-10-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.10%20Inline%20image%20dictionaries/veraPDF%20test%20suite%206-1-10-t01-fail-b.pdf): LZW compression used in Inline Image; the F entry has value "LZWDecode" in the Inline Image dictionary

## 6.1.12 Permissions

[veraPDF test suite 6-1-12-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t01-fail-a.pdf): The permissions dictionary contains keys other than UR3 and DocMDP

[veraPDF test suite 6-1-12-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t01-pass-a.pdf): The key UR3 is present in a permission dictionary

[veraPDF test suite 6-1-12-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t02-fail-a.pdf): The DocMDP key is present in the permissions dictionary; The Signature References dictionary contains the DigestMethod key

[veraPDF test suite 6-1-12-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t02-fail-b.pdf): The DocMDP key is present in the permissions dictionary; The Signature References dictionary contains the DigestLocation key

[veraPDF test suite 6-1-12-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t02-fail-c.pdf): The DocMDP key is present in the permissions dictionary; The Signature References dictionary contains the DigestValue key

[veraPDF test suite 6-1-12-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.12%20Permissions/veraPDF%20test%20suite%206-1-12-t02-pass-a.pdf): The Signature References dictionary does not contain any of the keys DigestLocation, DigestMethod, and DigestValue

## 6.1.13 Implementation limits

[veraPDF test suite 6-1-13-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t01-fail-a.pdf): Integer value out of range. Contains -2157483648 value in /Widths entry

[veraPDF test suite 6-1-13-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t01-fail-b.pdf): Integer value out of range. Contains 2157483648 value in content stream

[veraPDF test suite 6-1-13-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t01-fail-c.pdf): Integer value out of range. Contains 2157483648 value in /Dest entry

[veraPDF test suite 6-1-13-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t03-fail-a.pdf): Maximum length of the string (32767) is exceeded. Content stream contains a string with 32770 bytes

[veraPDF test suite 6-1-13-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t03-fail-d.pdf): Maximum length of a string is more than 32767. The last bookmark contains 32918 bytes

[veraPDF test suite 6-1-13-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t04-fail-a.pdf): A named XObject, which has name more than 127 bytes, is present in a resources dictionary, but is not referenced from the associated content stream

[veraPDF test suite 6-1-13-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t04-fail-b.pdf): A named Type3 font, which has name more than 127 bytes, is present in a resources dictionary and is referenced from the associated content stream

[veraPDF test suite 6-1-13-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t04-pass-a.pdf): Name object contains more than maximum allowed length (127) bytes in unescaped form, but has less than 127 characters after all escape sequences are decoded

[veraPDF test suite 6-1-13-t08-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t08-fail-b.pdf): The file is not a valid PDF/A-2b document: Maximum value of a CID (65535) is exceeded in CMap stream

[veraPDF test suite 6-1-13-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-a.pdf): The sizes of page boundaries are less than 3 units

[veraPDF test suite 6-1-13-t09-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-b.pdf): The sizes of page boundaries are greater than 14400 units

[veraPDF test suite 6-1-13-t09-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-c.pdf): The sizes of page boundaries are less than 3 units; A MediaBox entry with incorrect value is defined in the root node of the page tree.

[veraPDF test suite 6-1-13-t09-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-d.pdf): The sizes of page boundaries are less than 3 units; A CropBox entry with incorrect value is defined in the root node of the page tree.

[veraPDF test suite 6-1-13-t09-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-e.pdf): The sizes of page boundaries are greater than 14400 units; A MediaBox entry with incorrect value is defined in the root node of the page tree.

[veraPDF test suite 6-1-13-t09-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-fail-f.pdf): The sizes of page boundaries are greater than 14400 units; A CropBox entry with incorrect value is defined in the root node of the page tree.

[veraPDF test suite 6-1-13-t09-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-pass-a.pdf): The sizes of page boundaries are less than 3 units; A MediaBox entry with incorrect value is defined in the root node of the page tree; The page object overrides a MediaBox entry

[veraPDF test suite 6-1-13-t09-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t09-pass-b.pdf): The sizes of page boundaries are less than 3 units; A CropBox entry with incorrect value is defined in the root node of the page tree: The page object overrides a CropBox entry

[veraPDF test suite 6-1-13-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.1%20File%20structure/6.1.13%20Implementation%20limits/veraPDF%20test%20suite%206-1-13-t10-fail-a.pdf): Character identifier greater than 65535

# 6.2 Graphics

## 6.2.2 Content streams

[veraPDF test suite 6-2-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t01-fail-a.pdf): Content stream contains operators not defined in ISO 32000-1:2008

[veraPDF test suite 6-2-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t01-fail-b.pdf): A named XObject is present in the page resources dictionary and is referenced from the associated content stream; this XObject contains unknow operators in the content stream

[veraPDF test suite 6-2-2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t01-fail-c.pdf): Content stream contains undefined operator, which is bracketed by the BX/EX compatibility operators

[veraPDF test suite 6-2-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t01-pass-a.pdf): A named XObject present in a resources dictionary, but is not referenced from the associated content stream; this XObject contains unknow operators in the content stream

[veraPDF test suite 6-2-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t02-fail-a.pdf): Rendering intent operator (ri) contains custom value

[veraPDF test suite 6-2-2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t02-pass-a.pdf): Rendering intent operator (ri) contains standart values

[veraPDF test suite 6-2-2-t04-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-fail-d.pdf): The page resource dictionary contains a color space, which is inherited by the Type3 font; Type3 font is referenced from the associated content stream

[veraPDF test suite 6-2-2-t04-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-fail-e.pdf): The page resource dictionary contains a color space, which is inherited by the XObject; XObject is referenced from the associated content stream

[veraPDF test suite 6-2-2-t04-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-fail-f.pdf): The pages resource dictionary contains an XObject, which is inherited by the page dictionary; XObject is used for rendering on the page

[veraPDF test suite 6-2-2-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-pass-a.pdf): Type3 font present in a resources dictionary and is referenced from the associated content stream; this Type3 font doesn't have Resources dictionary
TWG: A content stream that references other objects, such as images and fonts that are necessary to fully render or process the stream, shall have an explicitly associated Resources dictionary as described in ISO 32000-1:2008, 7.8.3. Such Resources dictionary shall define all named resources referenced by this content stream

[veraPDF test suite 6-2-2-t04-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-pass-b.pdf): Named XObject present in a resources dictionary and is referenced from the associated content stream; this XObject doesn't have Resources dictionary
TWG: A content stream that references other objects, such as images and fonts that are necessary to fully render or process the stream, shall have an explicitly associated Resources dictionary as described in ISO 32000-1:2008, 7.8.3. Such Resources dictionary shall define all named resources referenced by this content stream

[veraPDF test suite 6-2-2-t04-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.2%20Content%20streams/veraPDF%20test%20suite%206-2-2-t04-pass-c.pdf): Named XObject present in a resources dictionary and is referenced from the associated content stream; this XObject doesn't have Resources dictionary
TWG: A content stream that references other objects, such as images and fonts that are necessary to fully render or process the stream, shall have an explicitly associated Resources dictionary as described in ISO 32000-1:2008, 7.8.3. Such Resources dictionary shall define all named resources referenced by this content stream

## 6.2.3 Output intent

[veraPDF test suite 6-2-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t01-fail-a.pdf): The S key in the OutputIntent dictionary contains an incorrect value

[veraPDF test suite 6-2-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t01-fail-b.pdf): The document contains an OutputIntent with an invalid ICC profile

[veraPDF test suite 6-2-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t01-fail-c.pdf): Uncalibrated color space used, but document does not define the GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-3-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t01-fail-d.pdf): The document contains an OutputIntent dictionary with unsupported ICC profile

[veraPDF test suite 6-2-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t01-pass-a.pdf): The document contains an OutputIntent with a valid ICC profile

[veraPDF test suite 6-2-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t02-fail-a.pdf): OutputIntents array contains more than one entry; DestOutputProfile kers in these entries refer to different ICC profiles

[veraPDF test suite 6-2-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t02-pass-a.pdf): OutputIntents array contains more than one entry; DestOutputProfile keys in these entries refer to the same valid ICC profile; the values of S key in are GTS_PDFA1, GTS_PDFX, ISO_PDFE1

[veraPDF test suite 6-2-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t03-fail-a.pdf): Embedded ICC profile contains incorrect value of the deviceClass field

[veraPDF test suite 6-2-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.3%20Output%20intent/veraPDF%20test%20suite%206-2-3-t03-fail-b.pdf): Embedded ICC profile contains incorrect value of the colorSpace field

## 6.2.4.2 ICCBased colour spaces

[veraPDF test suite 6-2-4-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t01-pass-a.pdf): ICCBased colour spaces contain valid embedded ICC profile streams

[veraPDF test suite 6-2-4-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-fail-a.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in the ExtGState dictionary, overprinting for stroke is set to true

[veraPDF test suite 6-2-4-2-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-fail-b.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in the ExtGState dictionary, overprinting for fill is set to true

[veraPDF test suite 6-2-4-2-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-fail-c.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for btoh fill and stroke is set to true

[veraPDF test suite 6-2-4-2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-pass-a.pdf): ICCBased RGB colour space is used for rendering; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for both stroke and fill is set to true

[veraPDF test suite 6-2-4-2-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-pass-b.pdf): ICCBased CMYK colour space is used for fill operation; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for stroke is set to true, overprinting for fill is false

[veraPDF test suite 6-2-4-2-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.2%20ICCBased%20colour%20spaces/veraPDF%20test%20suite%206-2-4-2-t02-pass-c.pdf): ICCBased CMYK colour space is used for stroke; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for fill is set to true, overprinting for stoke is false

## 6.2.4.3 Uncalibrated -Device colour spaces

[veraPDF test suite 6-2-4-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-a.pdf): DeviceRGB colour space is used for path drawing on the page; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-b.pdf): DeviceRGB colour space is used for path drawing on the page; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-c.pdf): DeviceRGB colour space is used in Image XObject; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-d.pdf): DeviceRGB colour space is used in Image XObject; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-e.pdf): DeviceRGB colour space is used in inline image; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-f.pdf): DeviceRGB colour space is used in colored tilling pattern; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-g.pdf): DeviceRGB colour space is used in shading; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-h.pdf): DeviceRGB colour space is used in CharProcs of the Type3 font starting with "d0" operator; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-i.pdf): Both the first and the second page have the identical page content, which uses the DeviceRGB color space. In addition, the first page has DefaultRGB key defined pointing to an ICCBased color space. The output intent is not defined. It is expected that the document fails, but all errors are located only on the second page.

[veraPDF test suite 6-2-4-3-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-j.pdf): DeviceRGB colour space is used in the normal appearance streams of an annotation; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-k.pdf): Indexed DeviceRGB colour space used in the image; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-l.pdf): Indexed DeviceRGB colour space used in the inline image; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-m.pdf): DeviceRGB colour space is used for inline image; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-n.pdf): DeviceRGB colour space is used in a Form XObject; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-o.pdf): DeviceRGB colour space is used in a Form XObject, but the file does not define the OutputIntent

[veraPDF test suite 6-2-4-3-t01-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-p.pdf): DeviceRGB colour space is used for text with rendering mode 0; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-q.pdf): DeviceRGB colour space is used for text with text rendering mode 1; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-r.pdf): DeviceRGB colour space is used for text fill and stroke with text rendering mode 2; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-s.pdf): DeviceRGB colour space is set for stroke operation, while text is used in rendering mode 0; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t01-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-fail-t.pdf): DeviceRGB colour space is used for fill operation, while text is used in rendering mode 1; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-pass-a.pdf): DeviceRGB colour space is used for text rendering; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-4-3-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-pass-d.pdf): DeviceRGB colour space is used for a inline image; the PDF/A-1 OutputIntent uses a CMYK-based output ICC profile; DefaultRGB uses and ICCBased RGB colorspace

[veraPDF test suite 6-2-4-3-t01-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-pass-e.pdf): The document uses the DeviceRGB color space. In addition, the page has DefaultRGB key defined pointing to an ICCBased color space. The document's output intent is not defined.

[veraPDF test suite 6-2-4-3-t01-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-pass-f.pdf): The document uses the DeviceRGB color space. In addition, the page has DefaultRGB key defined pointing to an ICCBased color space. The document's output intent is CMYK-based.

[veraPDF test suite 6-2-4-3-t01-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t01-pass-g.pdf): DeviceRGB colour space is used for path drawing on the page; DefaultRGB uses CalRGB colorspace

[veraPDF test suite 6-2-4-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-a.pdf): DeviceCMYK colour space is used for path drawing on the page; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-4-3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-b.pdf): DeviceCMYK colour space is used for path drawing on the page; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-c.pdf): DeviceCMYK colour space is used for path drawing on the page; PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-d.pdf): DeviceCMYK colour space is used in Image XObject; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t02-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-e.pdf): DeviceCMYK colour space is used in Image XObject; PDF/A-1 OutputIntent uses an RGB output ICC profile

[veraPDF test suite 6-2-4-3-t02-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-f.pdf): DeviceCMYK colour space is used in inline image; Document doesn't contain a GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t02-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-g.pdf): Type 3 font is used for rendering on the page; The rendered glyphs start with operator "d0" and use DeviceCMYK colour space for rendering; PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-4-3-t02-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-h.pdf): A colored tiling pattern uses the DeviceCMYK color space. The document does not contain output intent. The page content stream, where the pattern is used, defines DefaultCMYK entry pointing to an ICC-based color space

[veraPDF test suite 6-2-4-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-a.pdf): DeviceCMYK colour space is used in image; PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-b.pdf): A named Form XObject uses DeviceCMYK colour space via K and k operators, is present in a resources dictionary, but is not referenced from the associated content stream. The output intent contains RGB ICC profile

[veraPDF test suite 6-2-4-3-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-c.pdf): DeviceCMYK colour space is used for path drawing on the page; DefaultCMYK key is defined ans refers to an ICCBased CMYK colorspace; Document doesn't contain a GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-d.pdf): The PDF document doesn't contain output intent; DeviceCMYK colour space is used for a uncolored tilling pattern; DefaultCMYK, which describe in the pattern and page resource dictionaries, uses CMYK-ICCbased colorspace

[veraPDF test suite 6-2-4-3-t02-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-e.pdf): DeviceCMYK colour space is used for an image; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile; DefaultCMYK key is present and refers to an  ICCBased CMYK colour space

[veraPDF test suite 6-2-4-3-t02-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-pass-f.pdf): DeviceCMYK colour space is used for inside the colored tilling pattern content stream; DefaultCMYK is predent in the the pattern resource dictionary and refers to an ICCBased CMYK colour space

[veraPDF test suite 6-2-4-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-fail-a.pdf): DeviceGray colour space is used for path drawing on the page; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-fail-b.pdf): DeviceGray colour space is used in image; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-fail-c.pdf): DeviceGray colour space is used in inline image; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-fail-d.pdf): Default fill color is used for path drawing on the page; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-3-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-pass-a.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent has a monochrome output ICC profile

[veraPDF test suite 6-2-4-3-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-pass-b.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent uses a CMYK-based output ICC profile

[veraPDF test suite 6-2-4-3-t03-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-pass-c.pdf): DeviceGray colour space is used for path drawing on the page; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile

[veraPDF test suite 6-2-4-3-t03-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.3%20Uncalibrated%20-Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t03-pass-d.pdf): DeviceGray colour space is used for path drawing on the page; DefaultGray key is present and refers to a CalGray colour space

## 6.2.4.4 Separation and DeviceN colour spaces

[veraPDF test suite 6-2-4-4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-a.pdf): DeviceN color space with DeviceCMYK alternate is used for rendering; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-4-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-b.pdf): DeviceN color space with DeviceCMYK alternate is used in presence of RGB-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-c.pdf): DeviceN color space with DeviceRGB alternate is used for rendering; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-4-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-d.pdf): DeviceN color space with DeviceRGB alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-e.pdf): Separation color space with DeviceCMYK alternate is used for rendering; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-4-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-f.pdf): Separation color space with DeviceCMYK alternate is used in presence of RGB-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-g.pdf): Separation color space with DeviceRGB alternate is used for rendering; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-4-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-fail-h.pdf): Separation color space with DeviceRGB alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-a.pdf): DeviceN color space with DeviceCMYK alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-b.pdf): Separation color space with DeviceCMYK alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-c.pdf): DeviceN color space with DeviceRGB alternate is used in presence of RGB-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-d.pdf): DeviceN color space with CalRGB alternate is used for rendering; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-4-t01-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-e.pdf): DeviceN color space with Lab alternate is used in presence of CMYK-based output ICC profile

[veraPDF test suite 6-2-4-4-t01-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t01-pass-f.pdf): Separation color space with DeviceRGB alternate is used in presence of RGB-based output ICC profile

[veraPDF test suite 6-2-4-4-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t02-fail-a.pdf): Spot colour is used in a DeviceN color space, but not defined in the colorants dictionary

[veraPDF test suite 6-2-4-4-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t02-fail-b.pdf): Spot colour is used in a DeviceN color space, but the colorants dictionary is empty

[veraPDF test suite 6-2-4-4-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t02-fail-c.pdf): Spot colour is used in a DeviceN color space, but the colorants dictionary is not present

[veraPDF test suite 6-2-4-4-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t02-pass-a.pdf): Spot colours are used in a NChannel color space and all correctly defined in its colorant dictionary

[veraPDF test suite 6-2-4-4-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t03-fail-a.pdf): The Separation arrays with the same name have different tintTransform

[veraPDF test suite 6-2-4-4-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t03-fail-b.pdf): The Separation arrays with the same name have different alternateSpace

[veraPDF test suite 6-2-4-4-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t03-fail-c.pdf): The Separation arrays used in NChannel colorants dictionaries have the same name but different tintTransform

[veraPDF test suite 6-2-4-4-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t03-fail-d.pdf): The Separation arrays used in NChannel colorants dictionaries have the same name but different alternateSpace

[veraPDF test suite 6-2-4-4-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.4%20Separation%20and%20DeviceN%20colour%20spaces/veraPDF%20test%20suite%206-2-4-4-t03-pass-a.pdf): The Separation arrays with the same name use identical alternateSpace and tintTransform

## 6.2.4.5 Indexed and Pattern colour spaces

[veraPDF test suite 6-2-4-5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.5%20Indexed%20and%20Pattern%20colour%20spaces/veraPDF%20test%20suite%206-2-4-5-t01-fail-a.pdf): DeviceRGB is used as a base colour space in an Indexed colour space; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-5-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.5%20Indexed%20and%20Pattern%20colour%20spaces/veraPDF%20test%20suite%206-2-4-5-t01-fail-b.pdf): DeviceRGB is used as a base colour space in an Indexed colour space; Document contain CMYK-based output ICC profile

[veraPDF test suite 6-2-4-5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.5%20Indexed%20and%20Pattern%20colour%20spaces/veraPDF%20test%20suite%206-2-4-5-t01-pass-a.pdf): ICCBased RGB is used as a base colour space in an Indexed color space; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-5-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.5%20Indexed%20and%20Pattern%20colour%20spaces/veraPDF%20test%20suite%206-2-4-5-t01-pass-b.pdf): CalRGB is used as a base colour space in an Indexed color space; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-5-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.4.5%20Indexed%20and%20Pattern%20colour%20spaces/veraPDF%20test%20suite%206-2-4-5-t01-pass-c.pdf): Lab is used as a base colour space in an Indexed color space; Document contain CMYK-based output ICC profile

## 6.2.5 Extended graphics state

[veraPDF test suite 6-2-5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t01-fail-a.pdf): The ExtGState dictionary contains the TR key

[veraPDF test suite 6-2-5-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t01-fail-b.pdf): The ExtGState dictionary contains the HTP key

[veraPDF test suite 6-2-5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t02-fail-a.pdf): The ExtGState contains the TR2 key with a value other than Default

[veraPDF test suite 6-2-5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t02-pass-a.pdf): The ExtGState contains the TR2 key with a Default value

[veraPDF test suite 6-2-5-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t03-fail-a.pdf): The HalftoneType key has value other than 1 or 5 in the halftone dictionary

[veraPDF test suite 6-2-5-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t03-fail-b.pdf): The TransferFunction is absent for non-primary colorant

[veraPDF test suite 6-2-5-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t03-pass-a.pdf): The HalftoneType key has value 1 in the halftone dictionary

[veraPDF test suite 6-2-5-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t04-fail-a.pdf): The halftone dictionary contains the HalftoneName key

[veraPDF test suite 6-2-5-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t05-fail-a.pdf): A ExtGState dictionary contains the RI key with "Custom" value

[veraPDF test suite 6-2-5-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.5%20Extended%20graphics%20state/veraPDF%20test%20suite%206-2-5-t05-pass-a.pdf): ExtGState dictionaries contain the RI keys with allowed values: RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation

## 6.2.6 Rendering intents

[veraPDF test suite 6-2-6-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.6%20Rendering%20intents/veraPDF%20test%20suite%206-2-6-t01-fail-a.pdf): Inline image contains Intent entry with "Custom" value

[veraPDF test suite 6-2-6-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.6%20Rendering%20intents/veraPDF%20test%20suite%206-2-6-t01-pass-a.pdf): Content stream contains ri operators with RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation values

[veraPDF test suite 6-2-6-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.6%20Rendering%20intents/veraPDF%20test%20suite%206-2-6-t01-pass-b.pdf): Inline images contain Intent entries with RelativeColorimetric, AbsoluteColorimetric, Perceptual and Saturation values

## 6.2.8 Images

### 6.2.8.1 General

[veraPDF test suite 6-2-8-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t01-fail-a.pdf): An Image dictionary contains the Alternates key

[veraPDF test suite 6-2-8-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t01-fail-b.pdf): An Image dictionary contains the OPI key

[veraPDF test suite 6-2-8-1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t02-fail-a.pdf): An Image dictionary contains the Interpolate key, which has value true

[veraPDF test suite 6-2-8-1-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t02-fail-b.pdf): Inline image contains the I key, which has value true

[veraPDF test suite 6-2-8-1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t02-pass-a.pdf): An Image dictionary contains the Interpolate key, which has value false

[veraPDF test suite 6-2-8-1-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t02-pass-b.pdf): Inline image contains the I key, which has value false

[veraPDF test suite 6-2-8-1-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t03-fail-a.pdf): An Image dictionary contains the Intent key with "Custom" value

[veraPDF test suite 6-2-8-1-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.1%20General/veraPDF%20test%20suite%206-2-8-1-t03-pass-a.pdf): An Image dictionary contains the Intent key with allowed values

### 6.2.8.3 JPEG2000

[veraPDF test suite 6-2-8-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t01-fail-b.pdf): NC entry (number of components) in the 'ihdr' box of JPEG image has value 5 that is neither 1, 3 or 4

[veraPDF test suite 6-2-8-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t01-pass-a.pdf): JPEG2000 image contains correct header and ColorSpace entry

[veraPDF test suite 6-2-8-3-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t01-pass-b.pdf): JPEG2000 image contains correct header and doesn't have ColorSpace entry

[veraPDF test suite 6-2-8-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t02-fail-a.pdf): JPEG2000 image doesn't have ColorSpace entry. Header of image contains 2 'colr' boxes each with colour specification

[veraPDF test suite 6-2-8-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t03-fail-a.pdf): JPEG2000 image doesn't have ColorSpace entry. The value 0x04 of the METH entry in its 'colr' box is different from 0x01, 0x02 or 0x03

[veraPDF test suite 6-2-8-3-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t04-fail-a.pdf): JPEG2000 image doesn't have ColorSpace entry. JPEG2000 image uses enumerated colour space 19 (CIEJab)

[veraPDF test suite 6-2-8-3-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.8%20Images/6.2.8.3%20JPEG2000/veraPDF%20test%20suite%206-2-8-3-t05-fail-a.pdf): The bit-depth of the JPEG2000 data has value 41. 'bpcc' box is not present

## 6.2.9 XObjects

### 6.2.9.1 Form XObjects

[veraPDF test suite 6-2-9-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.9%20XObjects/6.2.9.1%20Form%20XObjects/veraPDF%20test%20suite%206-2-9-1-t01-fail-a.pdf): Document contains a form XObject dictionary with the OPI key

[veraPDF test suite 6-2-9-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.9%20XObjects/6.2.9.1%20Form%20XObjects/veraPDF%20test%20suite%206-2-9-1-t01-fail-b.pdf): Document contains a form XObject with Subtype2 key, which has value PS

[veraPDF test suite 6-2-9-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.9%20XObjects/6.2.9.1%20Form%20XObjects/veraPDF%20test%20suite%206-2-9-1-t01-fail-c.pdf): Document contains a form XObject dictionary with PS key

### 6.2.9.2 Reference XObjects

[veraPDF test suite 6-2-9-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.9%20XObjects/6.2.9.2%20Reference%20XObjects/veraPDF%20test%20suite%206-2-9-2-t01-fail-a.pdf): Document contains a reference XObject

### 6.2.9.3 PostScript XObjects

[veraPDF test suite 6-2-9-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.9%20XObjects/6.2.9.3%20PostScript%20XObjects/veraPDF%20test%20suite%206-2-9-3-t01-fail-a.pdf): Document contains a PostScript XObject

## 6.2.10 Transparency

[veraPDF test suite 6-2-10-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-a.pdf): The ExtGState contains the /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined. The document does not contain any GTS_PDFA1 output intent.

[veraPDF test suite 6-2-10-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-b.pdf): The ExtGState contains the /CA key with value 0.5 and is used for rendering on the page. The page blending color space is not defined. The document does not contain any GTS_PDFA1 output intent.

[veraPDF test suite 6-2-10-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-c.pdf): The ExtGState contains the /BM key with value Darken and is used for rendering on the page. The page blending color space is not defined. The document does not contain any GTS_PDFA1 output intent.

[veraPDF test suite 6-2-10-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-d.pdf): The ExtGState contains the /SMask key and is used for rendering on the page. The page blending color space is not defined. The document does not contain any GTS_PDFA1 output intent.

[veraPDF test suite 6-2-10-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-e.pdf): The ExtGState contains the /ca key with value 0.5 and is used for rendering on the page. Transparency group on page level without color space entry and no PDF/A OutputIntent present

[veraPDF test suite 6-2-10-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-f.pdf): DeviceRGB is used as blending color space of the transparency group; the document has a CMYK-based output ICC profile

[veraPDF test suite 6-2-10-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-fail-g.pdf): DeviceCMYK is used as blending color space of the transparency group; the document has an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-pass-a.pdf): The ExtGState contains the /ca key with value 0.5 and is used for rendering on the page. Transparency group on page level defines device-independ color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t01-pass-b.pdf): The ExtGState contains the /ca key with value 0.5 and is used for rendering on the page. Transparency group on page level defines DeviceRGB color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t02-fail-a.pdf): A Form XObject uses ExtGState, which contains /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t02-pass-a.pdf): The BM key contains predefined value in the ExtGState dictionary

[veraPDF test suite 6-2-10-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-a.pdf): A Form XObject uses ExtGState, which contains /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined. The document contains no a GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-b.pdf): A Form XObject uses ExtGState, which contains /CA key with value 0.5 and is used for rendering on the page. The page blending color space is not defined. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-c.pdf): A Form XObject uses ExtGState, which contains /BM key with value Darken and is used for rendering on the page. The page blending color space is not defined. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-d.pdf): A Form XObject uses ExtGState, which contains /SMask key and is used for rendering on the page. The page blending color space is not defined. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-e.pdf): A page contains a transparency group XObject, but has no Group key. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-f.pdf): A page contains a transparency group XObject, but has undefined blending colour space. The document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t03-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-g.pdf): A transparency group XObject uses DeviceCMYK as a blending colour space, but PDF/A OutputIntent is RGB-based

[veraPDF test suite 6-2-10-t03-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-fail-h.pdf): A transparency group XObject uses DeviceRGB as a blending colour space, but PDF/A OutputIntent is CMYK-based

[veraPDF test suite 6-2-10-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t03-pass-a.pdf): A page contains a transparency group XObject; the page Transparency group uses a device-independ blending color space; the PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-a.pdf): A Type3 font uses an ExtGState, which contains the /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-b.pdf): A Type3 font uses an ExtGState, which contains the /CA key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-c.pdf): A Type 3 font uses an ExtGState, which contains the /BM key with value Darken and is used for rendering on the page. The page blending color space is not defined; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-d.pdf): A Type3 font uses an ExtGState, which contains the /SMask key and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-e.pdf): A Type3 font uses a transparency group XObject. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-f.pdf): A Page contains transparent objects inside Type3 font glyphs; the transparency group on page level does not define the blending colour space; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-g.pdf): CMYK used in blending color space of transparent object (Type 3 font) but PDF/A OutputIntent not CMYK

[veraPDF test suite 6-2-10-t04-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-h.pdf): RGB used in blending color space of transparent object (Type 3 font) but PDF/A OutputIntent not RGB

[veraPDF test suite 6-2-10-t04-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-fail-i.pdf): A Type3 font uses an ExtGState, which contains the /ca key with value 0.5 and is no used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t04-pass-a.pdf): Page contains transparent object (Type 3 font); Transparency group on page level defines device-independ color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-a.pdf): An annotation uses an ExtGState, which contains the /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-b.pdf): An annotation uses an ExtGState, which contains the /CA key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-c.pdf): An annotation uses an ExtGState, which contains the /BM key with value Darken and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-d.pdf): An annotation uses an ExtGState, which contains the /SMask key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-e.pdf): Annotation's appearance stream has transparency group; the parent Page object does not define the transparency group; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-f.pdf): Annotation's appearance stream has transparency group; the parent Page object does not define the blending colour space; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-g.pdf): DeviceCMYK is used as blending color space of the transparency group in the annotation's appearance stream; the document has an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t05-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-h.pdf): DeviceRGB is used as blending color space of the transparency group in the annotation's appearance stream; the document has a CMYK-based output ICC profile

[veraPDF test suite 6-2-10-t05-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-fail-i.pdf): Transparency group is defined for the appereance stream of a Widget annotation, but is missing in the parent Page object; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t05-pass-a.pdf): Page contains transparent object (Annotation); Transparency group on page level defines device-independ color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-a.pdf): A Type1 Pattern uses an ExtGState, which contains the /ca key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t06-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-b.pdf): A Type1 Pattern uses an ExtGState, which contains the /CA key with value 0.5 and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t06-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-c.pdf): A Type1 Pattern uses an ExtGState, which contains the /BM key with value Darken and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t06-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-d.pdf): A Type 1 Pattern uses an ExtGState, which contains the /SMask and is used for rendering on the page. The page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t06-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-e.pdf): Page contains transparent object (Type 1 Pattern); Transparency group on page level without color space entry and no PDF/A OutputIntent present

[veraPDF test suite 6-2-10-t06-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-f.pdf): CMYK used in blending color space of transparent object (Type 1 Pattern) but PDF/A OutputIntent not CMYK

[veraPDF test suite 6-2-10-t06-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-fail-g.pdf): RGB used in blending color space of transparent object (Type 1 Pattern) but PDF/A OutputIntent not RGB

[veraPDF test suite 6-2-10-t06-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t06-pass-a.pdf): Page contains transparent object (Type 1 Pattern); Transparency group on page level defines device-independ color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

[veraPDF test suite 6-2-10-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-a.pdf): The ExtGState with /ca entry value 0.5 is used for rendering of an Image XObject; the page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t07-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-b.pdf): The ExtGState with Darken blend mode is used for rendering of an Image XObject; the page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t07-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-c.pdf): The ExtGState with non-trivial SMask is used for rendering of an Image XObject; the page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t07-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-d.pdf): An Image XObject™s dictionary contains an SMask key; the page blending color space is not defined; the document contains no GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-10-t07-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-e.pdf): A page contains a transparent object (Image XObject); the Transparency group on page level does not define the blending colour space; the document contains no PDF/A OutputIntent

[veraPDF test suite 6-2-10-t07-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-f.pdf): CMYK used in blending color space of transparent object (Image XObject) but PDF/A OutputIntent not CMYK

[veraPDF test suite 6-2-10-t07-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-fail-g.pdf): RGB used in blending color space of transparent object (Image XObject) but PDF/A OutputIntent not RGB

[veraPDF test suite 6-2-10-t07-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.10%20Transparency/veraPDF%20test%20suite%206-2-10-t07-pass-a.pdf):  A page contains a transparent object (Image XObject); the Transparency group on page level defines device-independ color space entry; PDF/A-1 OutputIntent uses an RGB-based output ICC profile

## 6.2.11 Fonts

### 6.2.11.3 Composite fonts

#### 6.2.11.3.1 General

[veraPDF test suite 6-2-11-3-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-fail-a.pdf): Registry values in CIDSystemInfo dictionaries of the CIDFont and CMap are not the same

[veraPDF test suite 6-2-11-3-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-fail-b.pdf): Ordering values in CIDSystemInfo dictionaries of the CIDFont and CMap are not the same

[veraPDF test suite 6-2-11-3-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-fail-c.pdf): The values of the Registry and Ordering keys in both CIDSystemInfo dictionaries are identical, the value of the Supplement key in CIDFont is greater than the key in CMap

[veraPDF test suite 6-2-11-3-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-pass-a.pdf): The values of the Registry, Ordering and Supplement keys in both CIDSystemInfo dictionaries are identical

[veraPDF test suite 6-2-11-3-1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-pass-b.pdf): The Encoding key in the Type 0 font dictionary has a value of Identity-H

[veraPDF test suite 6-2-11-3-1-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-pass-c.pdf): The Encoding key in the Type 0 font dictionary has a value of Identity-V

[veraPDF test suite 6-2-11-3-1-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.1%20General/veraPDF%20test%20suite%206-2-11-3-1-t01-pass-d.pdf): The value of the Supplement key in the CIDSystemInfo dictionary of the CIDFont is less than the value of the Supplement key in the CIDSystemInfo dictionary of the CMap

#### 6.2.11.3.2 CIDFonts

[veraPDF test suite 6-2-11-3-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.2%20CIDFonts/veraPDF%20test%20suite%206-2-11-3-2-t01-fail-a.pdf): The CIDFont dictionary contains a CIDToGIDMap entry but its value is not Identity

[veraPDF test suite 6-2-11-3-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.2%20CIDFonts/veraPDF%20test%20suite%206-2-11-3-2-t01-fail-b.pdf): The CIDFont dictionary does not contain a CIDToGIDMap entry

[veraPDF test suite 6-2-11-3-2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.2%20CIDFonts/veraPDF%20test%20suite%206-2-11-3-2-t01-fail-c.pdf): The CIDFont dictionary contains a CIDToGIDMap entry, its name is not defined

[veraPDF test suite 6-2-11-3-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.2%20CIDFonts/veraPDF%20test%20suite%206-2-11-3-2-t01-pass-a.pdf): The CIDFont dictionary contains a CIDToGIDMap entry that is the name Identity

#### 6.2.11.3.3 CMaps

[veraPDF test suite 6-2-11-3-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t01-fail-a.pdf): The CMap is not embedded in the file and not listed in ISO 32000-1:2008, 9.7.5.2 Table 118

[veraPDF test suite 6-2-11-3-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t01-pass-a.pdf): The CMap is listed in ISO 32000-1:2008, 9.7.5.2 Table 118 and not embedded in the file

[veraPDF test suite 6-2-11-3-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t02-fail-a.pdf): The integer value of the WMode entry in the CMap dictionary (1) is not identical to the WMode value in the embedded CMap stream (0)

[veraPDF test suite 6-2-11-3-3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t02-fail-b.pdf): The integer value of the WMode entry in the CMap dictionary (0) is not identical to the WMode value in the embedded CMap stream (1)

[veraPDF test suite 6-2-11-3-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t02-pass-a.pdf): The integer value of the WMode entry in the CMap dictionary is identical to the WMode value in the embedded CMap stream

[veraPDF test suite 6-2-11-3-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t03-fail-a.pdf): The CMap references other CMap which is not listed in ISO 32000-1:2008, 9.7.5.2 Table 118

[veraPDF test suite 6-2-11-3-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t03-fail-b.pdf)
[veraPDF test suite 6-2-11-3-3-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.3%20Composite%20fonts/6.2.11.3.3%20CMaps/veraPDF%20test%20suite%206-2-11-3-3-t03-pass-a.pdf): The CMap references other CMap which is listed in ISO 32000-1:2008, 9.7.5.2 Table 118

### 6.2.11.4 Embedding

#### 6.2.11.4.1 General

[veraPDF test suite 6-2-11-4-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t01-fail-a.pdf): Type1 font that is used for rendering is not embedded

[veraPDF test suite 6-2-11-4-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t01-fail-b.pdf): MMType1 font that is used for rendering is not embedded

[veraPDF test suite 6-2-11-4-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t01-fail-c.pdf): TrueType font that is used for rendering is not embedded

[veraPDF test suite 6-2-11-4-1-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t01-fail-d.pdf): CIDFontType0 font that is used for rendering is not embedded

[veraPDF test suite 6-2-11-4-1-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t01-fail-e.pdf): CIDFontType2 font that is used for rendering is not embedded

[veraPDF test suite 6-2-11-4-1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t02-fail-a.pdf): Embedded Type1 does not define all glyphs referenced for rendering

[veraPDF test suite 6-2-11-4-1-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t02-fail-b.pdf): Embedded MMType1 does not define all glyphs referenced for rendering

[veraPDF test suite 6-2-11-4-1-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t02-fail-c.pdf): Embedded TrueType does not define all glyphs referenced for rendering

[veraPDF test suite 6-2-11-4-1-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t02-fail-d.pdf): Embedded CIDFontType0 does not define all glyphs referenced for rendering

[veraPDF test suite 6-2-11-4-1-t02-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.1%20General/veraPDF%20test%20suite%206-2-11-4-1-t02-fail-e.pdf): Embedded CIDFontType2 does not define all glyphs referenced for rendering

#### 6.2.11.4.2 Subset embedding

[veraPDF test suite 6-2-11-4-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.2%20Subset%20embedding/veraPDF%20test%20suite%206-2-11-4-2-t01-fail-a.pdf): Embedded Type1 font contains a CharSet string that does not list the all character names of all glyphs present in the font program

[veraPDF test suite 6-2-11-4-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.2%20Subset%20embedding/veraPDF%20test%20suite%206-2-11-4-2-t01-pass-a.pdf): Embedded Type1 font contains a CharSet string that lists all character names of all glyphs present in the font program

[veraPDF test suite 6-2-11-4-2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.2%20Subset%20embedding/veraPDF%20test%20suite%206-2-11-4-2-t02-fail-a.pdf): Embedded CID font contains a CIDSet stream that does not list all character names of all glyphs present in the font program

[veraPDF test suite 6-2-11-4-2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.4%20Embedding/6.2.11.4.2%20Subset%20embedding/veraPDF%20test%20suite%206-2-11-4-2-t02-pass-a.pdf): Embedded CID font contains a CIDSet stream that lists all character names of all glyphs present in the font program

### 6.2.11.5 Font metrics

[veraPDF test suite 6-2-11-5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-a.pdf)
[veraPDF test suite 6-2-11-5-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-b.pdf): Width information for glyphs used for rendering is incosistent in MMType1 font

[veraPDF test suite 6-2-11-5-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-c.pdf): Width information for glyphs used for rendering is incosistent in Type3 font

[veraPDF test suite 6-2-11-5-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-d.pdf): Width information for glyphs used for rendering is incosistent in TrueType font

[veraPDF test suite 6-2-11-5-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-e.pdf): Width information for glyphs used for rendering is incosistent in CIDFontType0 font

[veraPDF test suite 6-2-11-5-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.5%20Font%20metrics/veraPDF%20test%20suite%206-2-11-5-t01-fail-f.pdf): Width information for glyphs used for rendering is incosistent in CIDFontType2 font

### 6.2.11.6 Character encodings

[veraPDF test suite 6-2-11-6-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-fail-a.pdf): The value of BaseEncoding key is not WinAnsiEncoding or MacRomanEncoding

[veraPDF test suite 6-2-11-6-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-fail-b.pdf): BaseEncoding entry is not present in Encoding dictionary

[veraPDF test suite 6-2-11-6-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-fail-c.pdf): Encoding entry is not present in Font dictionary

[veraPDF test suite 6-2-11-6-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-fail-d.pdf): The glyph name in the Differences array is not listed in the Adobe Glyph List

[veraPDF test suite 6-2-11-6-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-pass-a.pdf): The value of BaseEncoding key is WinAnsiEncoding

[veraPDF test suite 6-2-11-6-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-pass-b.pdf): The value of Encoding key is MacRomanEncoding

[veraPDF test suite 6-2-11-6-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-pass-c.pdf): The value of Encoding key is WinAnsiEncoding

[veraPDF test suite 6-2-11-6-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t02-pass-d.pdf): The glyph name in the Differences array is listed in the Adobe Glyph List and the embedded font program contains at least the Microsoft Unicode (3,1 - Platform ID=3, Encoding ID=1) encoding in the cmap subtable

[veraPDF test suite 6-2-11-6-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t03-fail-a.pdf): Symbolic TrueType font contains an Encoding entry in the font dictionary

[veraPDF test suite 6-2-11-6-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.6%20Character%20encodings/veraPDF%20test%20suite%206-2-11-6-t03-pass-a.pdf): Symbolic TrueType font does not contain an Encoding entry in the font dictionary

### 6.2.11.8 Use of .notdef glyph

[veraPDF test suite 6-2-11-8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.8%20Use%20of%20.notdef%20glyph/veraPDF%20test%20suite%206-2-11-8-t01-fail-a.pdf): The text showing operator contains a reference to the .notdef glyph in Type1 font

[veraPDF test suite 6-2-11-8-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.8%20Use%20of%20.notdef%20glyph/veraPDF%20test%20suite%206-2-11-8-t01-fail-b.pdf): The text showing operator contains a reference to the .notdef glyph in TrueType font

[veraPDF test suite 6-2-11-8-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.8%20Use%20of%20.notdef%20glyph/veraPDF%20test%20suite%206-2-11-8-t01-fail-c.pdf): The text showing operator contains a reference to the .notdef glyph in CIDFontType0 font

[veraPDF test suite 6-2-11-8-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.2%20Graphics/6.2.11%20Fonts/6.2.11.8%20Use%20of%20.notdef%20glyph/veraPDF%20test%20suite%206-2-11-8-t01-fail-d.pdf): The text showing operator contains a reference to the .notdef glyph in CIDFontType2 font

# 6.3 Annotations

## 6.3.1 Annotation types

[veraPDF test suite 6-3-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-a.pdf): Annotation of non-standard type is used in the PDF document

[veraPDF test suite 6-3-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-b.pdf): Prohibited annotation type '3D' is used in the PDF document

[veraPDF test suite 6-3-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-c.pdf): Prohibited annotation type 'Sound' is used in the PDF document

[veraPDF test suite 6-3-1-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-d.pdf): Prohibited annotation type 'Screen' is used in the PDF document

[veraPDF test suite 6-3-1-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-e.pdf): Prohibited annotation type 'Movie' is used in the PDF document

## 6.3.2 Annotation dictionaries

[veraPDF test suite 6-3-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-a.pdf): The F key is missing in a Text annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-b.pdf): The F key is missing in a Link annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-c.pdf): The F key is missing in a FreeText annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-d.pdf): The F key is missing in a Line annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-e.pdf): The F key is missing in a Square annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-f.pdf): The F key is missing in a Circle annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-g.pdf): The F key is missing in a Polygon annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-h.pdf): The F key is missing in a PolyLine annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-i.pdf): The F key is missing in a Highlight annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-j.pdf): The F key is missing in a Underline annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-k.pdf): The F key is missing in a Squiggly annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-l.pdf): The F key is missing in a StrikeOut annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-m.pdf): The F key is missing in a Stamp annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-n.pdf): The F key is missing in a Caret annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-o.pdf): The F key is missing in a Ink annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-p.pdf): The F key is missing in a FileAttachment annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-q.pdf): The F key is missing in a Sound annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-r.pdf): The F key is missing in a Movie annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-s.pdf): The F key is missing in a Widget annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-t.pdf): The F key is missing in a Screen annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-u.pdf): The F key is missing in a PrinterMark annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-v.pdf): The F key is missing in a TrapNet annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-w.pdf): The F key is missing in a Watermark annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-x.pdf): The F key is missing in a 3D annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-y.pdf): The F key is missing in a Redact annotation dictionary

[veraPDF test suite 6-3-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-pass-a.pdf): A Circle annotation contain the F key with correct value

[veraPDF test suite 6-3-2-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-pass-b.pdf): The F key is missing in a Popup annotation dictionary

## 6.3.3 Annotation appearances

[veraPDF test suite 6-3-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-a.pdf): The Text annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-b.pdf): The Redact annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-c.pdf): The FreeText annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-d.pdf): The Line annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-e.pdf): The Square annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-f.pdf): The Circle annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-g.pdf): The Polygon annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-h.pdf): The PolyLine annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-i.pdf): The Highlight annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-j.pdf): The Underline annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-k.pdf): The Squiggly annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-l.pdf): The StrikeOut annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-m.pdf): The Stamp annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-n.pdf): The Caret annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-o.pdf): The Ink annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-p.pdf): The FileAttachment annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-q.pdf): The Sound annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-r.pdf): The Movie annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-s.pdf): The Widget annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-t.pdf): The Screen annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-u.pdf): The PrinterMark annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-v.pdf): The TrapNet annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-w.pdf): The Watermark annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-x.pdf): The 3D annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-pass-a.pdf): The Text annotation has no appearance dictionary; The value of the Rect key in this annotation dictionary consists of an array where value 1 is equal to value 3 and value 2 is equal to value 4

[veraPDF test suite 6-3-3-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-pass-b.pdf): The Popup annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-pass-c.pdf): The Link annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t02-fail-a.pdf): The Circle annotation has appearance dictionary, which contains both the N and D keys

[veraPDF test suite 6-3-3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t02-fail-b.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is an appearance stream

[veraPDF test suite 6-3-3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t02-pass-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is an appearance subdictionary

[veraPDF test suite 6-3-3-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t02-pass-b.pdf): Widget annotation has FT key with a value of Tx, the value of the N key is an appearance stream

# 6.4 Interactive forms

## 6.4.1 General

[veraPDF test suite 6-4-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.1%20General/veraPDF%20test%20suite%206-4-1-t01-fail-a.pdf): A Widget annotation dictionary contain the A key

[veraPDF test suite 6-4-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.1%20General/veraPDF%20test%20suite%206-4-1-t01-fail-b.pdf): A Widget annotation dictionary contain the AA key

[veraPDF test suite 6-4-1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.1%20General/veraPDF%20test%20suite%206-4-1-t02-fail-a.pdf): The NeedAppearances flag is present in the interactive form dictionary with value true

[veraPDF test suite 6-4-1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.1%20General/veraPDF%20test%20suite%206-4-1-t02-pass-a.pdf): The NeedAppearances flag is present in the interactive form dictionary with value false

## 6.4.2 XFA forms

[veraPDF test suite 6-4-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.2%20XFA%20forms/veraPDF%20test%20suite%206-4-2-t01-fail-a.pdf): The document's interactive form dictionary contains the XFA key

[veraPDF test suite 6-4-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.4%20Interactive%20forms/6.4.2%20XFA%20forms/veraPDF%20test%20suite%206-4-2-t01-fail-b.pdf): The document Catalog contains the NeedsRendering key

# 6.5 Action

## 6.5.1 General

[veraPDF test suite 6-5-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-a.pdf): A Launch action is used in the document

[veraPDF test suite 6-5-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-b.pdf): A Sound action is used in the document

[veraPDF test suite 6-5-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-c.pdf): A Movie action is used in the document

[veraPDF test suite 6-5-1-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-d.pdf): A ResetForm action is used in the document

[veraPDF test suite 6-5-1-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-e.pdf): A ImportData action is used in the document

[veraPDF test suite 6-5-1-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-f.pdf): A Hide action is used in the document

[veraPDF test suite 6-5-1-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-g.pdf): A SetOCGState action is used in the document

[veraPDF test suite 6-5-1-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-h.pdf): A Rendition action is used in the document

[veraPDF test suite 6-5-1-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-i.pdf): A Trans action is used in the document

[veraPDF test suite 6-5-1-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-j.pdf): A GoTo3DView action is used in the document

[veraPDF test suite 6-5-1-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-k.pdf): A JavaScript action is used in the document

[veraPDF test suite 6-5-1-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-l.pdf): A set-state action is used in the document

[veraPDF test suite 6-5-1-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-m.pdf): A no-op action is used in the document

[veraPDF test suite 6-5-1-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t01-fail-n.pdf): Bookmarks contain non-permitted Named actions

[veraPDF test suite 6-5-1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.1%20General/veraPDF%20test%20suite%206-5-1-t02-pass-a.pdf): Bookmarks contain permitted Named actions

## 6.5.2 Trigger events

[veraPDF test suite 6-5-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.2%20Trigger%20events/veraPDF%20test%20suite%206-5-2-t01-fail-a.pdf): A Widget annotation dictionary contains the AA entry

[veraPDF test suite 6-5-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.2%20Trigger%20events/veraPDF%20test%20suite%206-5-2-t01-fail-b.pdf): The document's Catalog contains the AA entry

[veraPDF test suite 6-5-2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.5%20Action/6.5.2%20Trigger%20events/veraPDF%20test%20suite%206-5-2-t01-fail-c.pdf): A Page dictionary contains the AA entry

# 6.6 Metadata

## 6.6.2 Metadata streams

### 6.6.2.1 General

[veraPDF test suite 6-6-2-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.1%20General/veraPDF%20test%20suite%206-6-2-1-t01-fail-a.pdf): The Metadata key is missing in the Catalog dictionary

[veraPDF test suite 6-6-2-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.1%20General/veraPDF%20test%20suite%206-6-2-1-t01-fail-b.pdf): The bytes attribute is used in the header of an XMP packet

[veraPDF test suite 6-6-2-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.1%20General/veraPDF%20test%20suite%206-6-2-1-t01-fail-c.pdf): The encoding attribute is used in the header of an XMP packet

### 6.6.2.3 Schemas

#### 6.6.2.3.1 General

[veraPDF test suite 6-6-2-3-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-a.pdf): The property "projectRef", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-b.pdf): The property "videoFrameRate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-c.pdf): The property "videoFrameSize", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-d.pdf): The property "videoPixelAspectRatio", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-e.pdf): The property "videoPixelDepth", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-f.pdf): The property "videoColorSpace", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-g.pdf): The property "videoAlphaMode", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-h.pdf): The property "videoAlphaPremultipleColor", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-i.pdf): The property "videoAlphaUnityIsTransparent", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-j.pdf): The property "videoCompressor", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-k.pdf): The property "videoFieldOrder", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-l.pdf): The property "pullDown", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-m.pdf): The property "audioSampleRate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-n.pdf): The property "audioSampleType", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-o.pdf): The property "audioChannelType", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-p.pdf): The property "audioCompressor", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-q.pdf): The property "speakerPlacement", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-r.pdf): The property "fileDataRate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-s.pdf): The property "tapeName", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-t.pdf): The property "altTapeName", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-u.pdf): The property "startTimecode", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-v.pdf): The property "altTimecode", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-w.pdf): The property "duration", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-x.pdf): The property "scene", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-y.pdf): The property "shotDate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-fail-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-fail-z.pdf): The property "shotLocation", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-a.pdf): The property "projectRef" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-b.pdf): The property "videoFrameRate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-c.pdf): The property "videoFrameSize" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-d.pdf): The property "videoPixelAspectRatio" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-e.pdf): The property "videoPixelDepth" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-f.pdf): The property "videoColorSpace" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-g.pdf): The property "videoAlphaMode" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-h.pdf): The property "videoAlphaPremultipleColor" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-i.pdf): The property "videoAlphaUnityIsTransparent" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-j.pdf): The property "videoCompressor" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-k.pdf): The property "videoFieldOrder" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-l.pdf): The property "pullDown" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-m.pdf): The property "audioSampleRate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-n.pdf): The property "audioSampleType" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-o.pdf): The property "audioChannelType" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-p.pdf): The property "audioCompressor" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-q.pdf): The property "speakerPlacement" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-r.pdf): The property "fileDataRate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-s.pdf): The property "tapeName" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-t.pdf): The property "altTapeName" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-u.pdf): The property "startTimecode" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-v.pdf): The property "altTimecode" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-w.pdf): The property "duration" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-x.pdf): The property "scene" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-y.pdf): The property "shotDate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t01-pass-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t01-pass-z.pdf): The property "shotLocation" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-a.pdf): The property "logComment", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-b.pdf): The property "markers", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-c.pdf): The property "contributedMedia", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-d.pdf): The property "absPeakAudioFilePath", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-e.pdf): The property "relativePeakAudioFilePath", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-f.pdf): The property "videoModDate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-g.pdf): The property "audioModDate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-h.pdf): The property "metadataModDate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-i.pdf): The property "artist", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-j.pdf): The property "album", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-k.pdf): The property "trackNumber", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-l.pdf): The property "genre", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-m.pdf): The property "copyright", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-n.pdf): The property "releaseDate", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-o.pdf): The property "composer", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-p.pdf): The property "engineer", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-q.pdf): The property "tempo", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-r.pdf): The property "instrument", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-s.pdf): The property "introTime", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-t.pdf): The property "outCue", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-u.pdf): The property "relativeTimestamp", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-v.pdf): The property "loop", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-w.pdf): The property "numberOfBeats", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-x.pdf): The property "key", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-y.pdf): The property "stretchMode", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-fail-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-fail-z.pdf): The property "timeScaleParams", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-a.pdf): The property "logComment" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-b.pdf): The property "markers" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-c.pdf): The property "contributedMedia" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-d.pdf): The property "absPeakAudioFilePath" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-e.pdf): The property "relativePeakAudioFilePath" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-f.pdf): The property "videoModDate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-g.pdf): The property "audioModDate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-h.pdf): The property "metadataModDate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-i.pdf): The property "artist" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-j.pdf): The property "album" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-k.pdf): The property "trackNumber" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-l.pdf): The property "genre" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-m.pdf): The property "copyright" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-n.pdf): The property "releaseDate" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-o.pdf): The property "composer" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-p.pdf): The property "engineer" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-q.pdf): The property "tempo" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-r.pdf): The property "instrument" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-s.pdf): The property "introTime" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-t.pdf): The property "outCue" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-u.pdf): The property "relativeTimestamp" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-v.pdf): The property "loop" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-w.pdf): The property "numberOfBeats" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-x.pdf): The property "key" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-y.pdf): The property "stretchMode" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t02-pass-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t02-pass-z.pdf): The property "timeScaleParams" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-fail-a.pdf): The property "resampleParams", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-fail-b.pdf): The property "beatSpliceParams", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-fail-c.pdf): The property "timeSignature", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-fail-d.pdf): The property "scaleType", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t03-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-fail-e.pdf): The property "shotName", which is permitted in XMP Dynamic Media Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-pass-a.pdf): The property "resampleParams" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-pass-b.pdf): The property "beatSpliceParams" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t03-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-pass-c.pdf): The property "timeSignature" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t03-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-pass-d.pdf): The property "scaleType" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t03-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t03-pass-e.pdf): The property "shotName" is permitted in XMP Dynamic Media Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-a.pdf): The property "AutoBrightness", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-b.pdf): The property "AutoContrast", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-c.pdf): The property "AutoExposure", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-d.pdf): The property "AutoShadows", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-e.pdf): The property "BlueHue", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-f.pdf): The property "BlueSaturation", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-g.pdf): The property "Brightness", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-h.pdf): The property "CameraProfile", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-i.pdf): The property "ChromaticAberrationB", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-j.pdf): The property "ChromaticAberrationR", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-k.pdf): The property "ColorNoiseReduction", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-l.pdf): The property "Contrast", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-m.pdf): The property "CropTop", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-n.pdf): The property "CropLeft", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-o.pdf): The property "CropBottom", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-p.pdf): The property "CropRight", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-q.pdf): The property "CropAngle", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-r.pdf): The property "CropWidth", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-s.pdf): The property "CropHeight", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-t.pdf): The property "CropUnits", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-u.pdf): The property "Exposure", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-v.pdf): The property "GreenHue", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-w.pdf): The property "GreenSaturation", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-x.pdf): The property "HasCrop", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-y.pdf): The property "HasSettings", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-fail-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-fail-z.pdf): The property "LuminanceSmoothing", which is permitted in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-a.pdf): The property "AutoBrightness" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-b.pdf): The property "AutoContrast" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-c.pdf): The property "AutoExposure" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-d.pdf): The property "AutoShadows" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-e.pdf): The property "BlueHue" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-f.pdf): The property "BlueSaturation" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-g.pdf): The property "Brightness" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-h.pdf): The property "CameraProfile" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-i.pdf): The property "ChromaticAberrationB" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-j.pdf): The property "ChromaticAberrationR" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-k.pdf): The property "ColorNoiseReduction" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-l.pdf): The property "Contrast" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-m.pdf): The property "CropTop" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-n.pdf): The property "CropLeft" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-o.pdf): The property "CropBottom" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-p.pdf): The property "CropRight" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-q.pdf): The property "CropAngle" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-r.pdf): The property "CropWidth" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-s.pdf): The property "CropHeight" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-t.pdf): The property "CropUnits" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-u.pdf): The property "Exposure" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-v.pdf): The property "GreenHue" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-w.pdf): The property "GreenSaturation" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-x.pdf): The property "HasCrop" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-y.pdf): The property "HasSettings" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t04-pass-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t04-pass-z.pdf): The property "LuminanceSmoothing" is permitted in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-a.pdf): The property "RawFileName", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-b.pdf): The property "RedHue", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-c.pdf): The property "RedSaturation", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-d.pdf): The property "Saturation", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-e.pdf): The property "Shadows", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-f.pdf): The property "ShadowTint", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-g.pdf): The property "Sharpness", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-h.pdf): The property "Temperature", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-i.pdf): The property "Tint", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-j.pdf): The property "ToneCurve", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-k.pdf): The property "ToneCurveName", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-l.pdf): The property "Version", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-m.pdf): The property "VignetteAmount", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-n.pdf): The property "VignetteMidpoint", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-fail-o.pdf): The property "WhiteBalance", which is permitted  in Camera Raw Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-a.pdf): The property "RawFileName" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-b.pdf): The property "RedHue" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-c.pdf): The property "RedSaturation" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-d.pdf): The property "Saturation" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-e.pdf): The property "Shadows" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-f.pdf): The property "ShadowTint" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-g.pdf): The property "Sharpness" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-h.pdf): The property "Temperature" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-i.pdf): The property "Tint" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-j.pdf): The property "ToneCurve" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-k.pdf): The property "ToneCurveName" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-l.pdf): The property "Version" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-m.pdf): The property "VignetteAmount" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-n.pdf): The property "VignetteMidpoint" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t05-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t05-pass-o.pdf): The property "WhiteBalance" is permitted  in Camera Raw Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-a.pdf): The property "contributor", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-b.pdf): The property "coverage", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-c.pdf): The property "creator", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-d.pdf): The property "date", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-e.pdf): The property "description", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-f.pdf): The property "format", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-g.pdf): The property "identifier", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-i.pdf): The property "publisher", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-j.pdf): The property "relation", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-k.pdf): The property "rights", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-l.pdf): The property "source", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-m.pdf): The property "subject", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-n.pdf): The property "title", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-o.pdf): The property "type", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-fail-p.pdf): The property "creator", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t06-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-a.pdf): The property "contributor" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-b.pdf): The property "coverage" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-c.pdf): The property "creator" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-d.pdf): The property "date" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-e.pdf): The property "description" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-f.pdf): The property "format" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-g.pdf): The property "identifier" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-h.pdf): The property "language" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-i.pdf): The property "publisher" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-j.pdf): The property "relation" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-k.pdf): The property "rights" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-l.pdf): The property "source" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-m.pdf): The property "subject" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-n.pdf): The property "title" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-o.pdf): The property "type" is permitted in Dublin Core Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t06-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t06-pass-p.pdf): The property "language", which is permitted in Dublin Core Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-a.pdf): The property "Advisory", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-b.pdf): The property "BaseURL", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-c.pdf): The property "CreateDate", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-d.pdf): The property "CreatorTool", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-e.pdf): The property "Identifier", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-f.pdf): The property "MetadataDate", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-g.pdf): The property "ModifyDate", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-h.pdf): The property "Nickname", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-i.pdf): The property "Thumbnails", which  is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-j.pdf): The property "Identifier" with "xmpidq:Scheme" qualifier, which  is permitted in XMP Basic Schema in XMP 2005; This predefined property is not used in accordance with definition	

[veraPDF test suite 6-6-2-3-1-t07-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-fail-k.pdf): The property "Label", which is permitted in XMP Basic Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t07-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-a.pdf): The property "Advisory" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-b.pdf): The property "BaseURL" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-c.pdf): The property "CreateDate" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-d.pdf): The property "CreatorTool" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-e.pdf): The property "Identifier" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-f.pdf): The property "MetadataDate" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-g.pdf): The property "ModifyDate" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-h.pdf): The property "Nickname" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-i.pdf): The property "Thumbnails" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-j.pdf): The property "Identifier", which is qualified with xmpodq:Scheme, is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-k.pdf): The property "Label" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-l.pdf): The property "Rating" is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t07-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t07-pass-m.pdf): The property "Rating", which is permitted in XMP Basic Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-fail-a.pdf): The property "Certificate", which is permitted  in XMP Rights Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t08-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-fail-b.pdf): The property "Marked", which is permitted  in XMP Rights Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t08-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-fail-c.pdf): The property "Owner", which is permitted  in XMP Rights Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t08-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-fail-d.pdf): The property "UsageTerms", which is permitted  in XMP Rights Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t08-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-fail-e.pdf): The property "WebStatement", which is permitted in XMP Rights Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t08-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-pass-a.pdf): The property "Certificate" is permitted in XMP Rights Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t08-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-pass-b.pdf): The property "Marked" is permitted in XMP Rights Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t08-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-pass-c.pdf): The property "Owner" is permitted in XMP Rights Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t08-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-pass-d.pdf): The property "UsageTerms" is permitted in XMP Rights Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t08-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t08-pass-e.pdf): The property "WebStatement" is permitted in XMP Rights Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-a.pdf): The property "DerivedFrom", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-b.pdf): The property "DocumentID", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-c.pdf): The property "History", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-d.pdf): The property "ManagedFrom", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-e.pdf): The property "Manager", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-f.pdf): The property "ManageTo", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-g.pdf): The property "ManageUI", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-h.pdf): The property "ManagerVariant", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-i.pdf): The property "RenditionClass", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-k.pdf): The property "RenditionParams", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-l.pdf): The property "VersionID", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-m.pdf): The property "Versions", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-n.pdf): The property "LastURL", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-o.pdf): The property "RenditionOf", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-p.pdf): The property "SaveID", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-fail-q.pdf): The property "InstanceID", which is permitted in XMP Media Management Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t09-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-a.pdf): The property "DerivedFrom" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-b.pdf): The property "DocumentID" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-c.pdf): The property "History" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-d.pdf): The property "ManagedFrom" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-e.pdf): The property "Manager" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-f.pdf): The property "ManageTo" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-g.pdf): The property "ManageUI" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-h.pdf): The property "ManagerVariant" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-i.pdf): The property "RenditionClass" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-k.pdf): The property "RenditionParams" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-l.pdf): The property "VersionID" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-m.pdf): The property "Versions" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-n.pdf): The property "LastURL" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-o.pdf): The property "RenditionOf" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-p.pdf): The property "SaveID" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t09-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t09-pass-q.pdf): The property "InstanceID" is permitted in XMP Media Management Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t10-fail-a.pdf): The property "JobRef", which is permitted in XMP Basic Job Ticket Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t10-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t10-pass-a.pdf): The property "JobRef" is permitted in XMP Basic Job Ticket Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t11-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-fail-a.pdf): The property "MaxPageSize", which is permitted in XMP Paged-Text Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t11-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-fail-b.pdf): The property "NPages", which is permitted in XMP Paged-Text Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t11-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-fail-c.pdf): The property "Colorants", which is permitted in XMP Paged-Text Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t11-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-fail-d.pdf): The property "Fonts ", which is permitted in XMP Paged-Text Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t11-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-fail-e.pdf): The property "PlateNames ", which is permitted in XMP Paged-Text Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t11-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-pass-a.pdf): The property "MaxPageSize" is permitted in XMP Paged-Text Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t11-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-pass-b.pdf): The property "NPages" is permitted in XMP Paged-Text Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t11-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-pass-c.pdf): The property "Colorants" is permitted in XMP Paged-Text Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t11-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-pass-d.pdf): The property "Fonts " is permitted in XMP Paged-Text Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t11-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t11-pass-e.pdf): The property "PlateNames " is permitted in XMP Paged-Text Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t12-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-fail-a.pdf): The property "Keywords", which is permitted in Adobe PDF Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t12-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-fail-b.pdf): The property "PDFVersion", which is permitted in Adobe PDF Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t12-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-fail-c.pdf): The property "Producer", which is permitted in Adobe PDF Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t12-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-pass-a.pdf): The property "Keywords" is permitted in Adobe PDF Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t12-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-pass-b.pdf): The property "PDFVersion" is permitted in Adobe PDF Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t12-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t12-pass-c.pdf): The property "Producer" is permitted in Adobe PDF Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-a.pdf): The property "AuthorsPosition", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-b.pdf): The property "CaptionWriter", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-c.pdf): The property "Category", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-d.pdf): The property "City", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-e.pdf): The property "Country", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-f.pdf): The property "Credit", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-g.pdf): The property "DateCreated", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-h.pdf): The property "Headline", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-i.pdf): The property "Instructions", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-j.pdf): The property "Source", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-k.pdf): The property "State", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-l.pdf): The property "SupplementalCategories", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-m.pdf): The property "TransmissionReference", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-fail-n.pdf): The property "Urgency", which is permitted in Photoshop Schema in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t13-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-a.pdf): The property "AuthorsPosition" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-b.pdf): The property "CaptionWriter" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-c.pdf): The property "Category" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-d.pdf): The property "City" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-e.pdf): The property "Country" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-f.pdf): The property "Credit" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-g.pdf): The property "DateCreated" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-h.pdf): The property "Headline" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-i.pdf): The property "Instructions" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-j.pdf): The property "Source" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-k.pdf): The property "State" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-l.pdf): The property "SupplementalCategories" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-m.pdf): The property "TransmissionReference" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t13-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t13-pass-n.pdf): The property "Urgency" is permitted in Photoshop Schema in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-a.pdf): The property "ImageWidth", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-b.pdf): The property "ImageLength", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-c.pdf): The property "BitsPerSample", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-d.pdf): The property "Compression", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-e.pdf): The property "PhotometricInterpretation", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-f.pdf): The property "Orientation", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-g.pdf): The property "SamplesPerPixel", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-h.pdf): The property "PlanarConfiguration", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-i.pdf): The property "YCbCrSubSampling", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-j.pdf): The property "YCbCrPositioning", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-k.pdf): The property "XResolution", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-l.pdf): The property "YResolution", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-m.pdf): The property "ResolutionUnit", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-n.pdf): The property "TransferFunction", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-o.pdf): The property "WhitePoint", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-p.pdf): The property "PrimaryChromaticities", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-q.pdf): The property "YCbCrCoefficients", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-r.pdf): The property "ReferenceBlackWhite", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-s.pdf): The property "DateTime", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-t.pdf): The property "ImageDescription", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-u.pdf): The property "Make", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-v.pdf): The property "Model", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-w.pdf): The property "Software", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-x.pdf): The property "Artist", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-fail-y.pdf): The property "Copyright", which is permitted in EXIF Schema for TIFF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t14-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-a.pdf): The property "ImageWidth" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-b.pdf): The property "ImageLength" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-c.pdf): The property "BitsPerSample" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-d.pdf): The property "Compression" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-e.pdf): The property "PhotometricInterpretation" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-f.pdf): The property "Orientation" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-g.pdf): The property "SamplesPerPixel" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-h.pdf): The property "PlanarConfiguration" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-i.pdf): The property "YCbCrSubSampling" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-j.pdf): The property "YCbCrPositioning" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-k.pdf): The property "XResolution" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-l.pdf): The property "YResolution" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-m.pdf): The property "ResolutionUnit" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-n.pdf): The property "TransferFunction" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-o.pdf): The property "WhitePoint" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-p.pdf): The property "PrimaryChromaticities" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-q.pdf): The property "YCbCrCoefficients" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-r.pdf): The property "ReferenceBlackWhite" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-s.pdf): The property "DateTime" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-t.pdf): The property "ImageDescription" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-u.pdf): The property "Make" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-v.pdf): The property "Model" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-w.pdf): The property "Software" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-x.pdf): The property "Artist" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t14-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t14-pass-y.pdf): The property "Copyright" is permitted in EXIF Schema for TIFF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-a.pdf): The property "ExifVersion", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-b.pdf): The property "FlashpixVersion", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-c.pdf): The property "ColorSpace", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-d.pdf): The property "ComponentsConfiguration", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-e.pdf): The property "CompressedBitsPerPixel", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-f.pdf): The property "PixelXDimension", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-g.pdf): The property "PixelYDimension", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-h.pdf): The property "SubjectDistance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-i.pdf): The property "UserComment", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-j.pdf): The property "RelatedSoundFile", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-k.pdf): The property "DateTimeOriginal", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-l.pdf): The property "DateTimeDigitized", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-m.pdf): The property "MeteringMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-n.pdf): The property "ExposureTime", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-o.pdf): The property "FNumber", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-p.pdf): The property "ExposureProgram", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-q.pdf): The property "SpectralSensitivity", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-r.pdf): The property "ISOSpeedRatings", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-s.pdf): The property "OECF", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-t.pdf): The property "ShutterSpeedValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-u.pdf): The property "ApertureValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-v.pdf): The property "BrightnessValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-w.pdf): The property "ExposureBiasValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-fail-x.pdf): The property "MaxApertureValue", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t15-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-a.pdf): The property "ExifVersion" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-b.pdf): The property "FlashpixVersion" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-c.pdf): The property "ColorSpace" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-d.pdf): The property "ComponentsConfiguration" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-e.pdf): The property "CompressedBitsPerPixel" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-f.pdf): The property "PixelXDimension" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-g.pdf): The property "PixelYDimension" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-h.pdf): The property "SubjectDistance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-i.pdf): The property "UserComment" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-j.pdf): The property "RelatedSoundFile" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-k.pdf): The property "DateTimeOriginal" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-l.pdf): The property "DateTimeDigitized" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-m.pdf): The property "MeteringMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-n.pdf): The property "ExposureTime" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-o.pdf): The property "FNumber" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-p.pdf): The property "ExposureProgram" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-q.pdf): The property "SpectralSensitivity" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-r.pdf): The property "ISOSpeedRatings" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-s.pdf): The property "OECF" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-t.pdf): The property "ShutterSpeedValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-u.pdf): The property "ApertureValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-v.pdf): The property "BrightnessValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-w.pdf): The property "ExposureBiasValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t15-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t15-pass-x.pdf): The property "MaxApertureValue" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-a.pdf): The property "LightSource", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-b.pdf): The property "Flash", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-c.pdf): The property "FocalLength", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-d.pdf): The property "SubjectArea", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-e.pdf): The property "FlashEnergy", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-f.pdf): The property "SpatialFrequencyResponse", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-g.pdf): The property "FocalPlaneXResolution", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-h.pdf): The property "FocalPlaneYResolution", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-i.pdf): The property "FocalPlaneResolutionUnit", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-j.pdf): The property "Sharpness", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-k.pdf): The property "SubjectLocation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-l.pdf): The property "ExposureIndex", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-m.pdf): The property "SensingMethod", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-n.pdf): The property "FileSource", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-o.pdf): The property "SceneType", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-p.pdf): The property "CFAPattern", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-q.pdf): The property "CustomRendered", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-r.pdf): The property "ExposureMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-s.pdf): The property "WhiteBalance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-t.pdf): The property "DigitalZoomRatio", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-u.pdf): The property "FocalLengthIn35mmFilm", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-v.pdf): The property "SceneCaptureType", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-w.pdf): The property "GainControl", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-x.pdf): The property "Contrast", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-fail-y.pdf): The property "Saturation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t16-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-a.pdf): The property "LightSource" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-b.pdf): The property "Flash" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-c.pdf): The property "FocalLength" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-d.pdf): The property "SubjectArea" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-e.pdf): The property "FlashEnergy" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-f.pdf): The property "SpatialFrequencyResponse" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-g.pdf): The property "FocalPlaneXResolution" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-h.pdf): The property "FocalPlaneYResolution" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-i.pdf): The property "FocalPlaneResolutionUnit" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-j.pdf): The property "Sharpness" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-k.pdf): The property "SubjectLocation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-l.pdf): The property "ExposureIndex" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-m.pdf): The property "SensingMethod" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-n.pdf): The property "FileSource" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-o.pdf): The property "SceneType" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-p.pdf): The property "CFAPattern" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-q.pdf): The property "CustomRendered" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-r.pdf): The property "ExposureMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-s.pdf): The property "WhiteBalance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-t.pdf): The property "DigitalZoomRatio" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-u.pdf): The property "FocalLengthIn35mmFilm" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-v.pdf): The property "SceneCaptureType" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-w.pdf): The property "GainControl" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-x.pdf): The property "Contrast" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t16-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t16-pass-y.pdf): The property "Saturation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-a.pdf): The property "DeviceSettingDescription", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-b.pdf): The property "SubjectDistanceRange", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-c.pdf): The property "ImageUniqueID", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-d.pdf): The property "GPSVersionID", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-e.pdf): The property "GPSLatitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-f.pdf): The property "GPSLongitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-g.pdf): The property "GPSAltitudeRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-h.pdf): The property "GPSAltitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-i.pdf): The property "GPSTimeStamp", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-j.pdf): The property "GPSSatellites", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-k.pdf): The property "GPSStatus", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-l.pdf): The property "GPSMeasureMode", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-m.pdf): The property "GPSDOP", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-n.pdf): The property "GPSSpeedRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-o.pdf): The property "GPSSpeed", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-p.pdf): The property "GPSTrackRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-q.pdf): The property "GPSTrack", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-r.pdf): The property "GPSImgDirectionRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-s.pdf): The property "GPSImgDirection", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-t.pdf): The property "GPSMapDatum", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-u.pdf): The property "GPSDestLatitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-v.pdf): The property "GPSDestLongitude", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-w.pdf): The property "GPSDestBearingRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-x.pdf): The property "GPSDestBearing", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-y.pdf): The property "GPSDestDistanceRef", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-fail-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-fail-z.pdf): The property "GPSDestDistance", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t17-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-a.pdf): The property "DeviceSettingDescription" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-b.pdf): The property "SubjectDistanceRange" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-c.pdf): The property "ImageUniqueID" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-d.pdf): The property "GPSVersionID" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-e.pdf): The property "GPSLatitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-f.pdf): The property "GPSLongitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-g.pdf): The property "GPSAltitudeRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-h.pdf): The property "GPSAltitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-i.pdf): The property "GPSTimeStamp" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-j.pdf): The property "GPSSatellites" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-k.pdf): The property "GPSStatus" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-l.pdf): The property "GPSMeasureMode" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-m.pdf): The property "GPSDOP" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-n.pdf): The property "GPSSpeedRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-o.pdf): The property "GPSSpeed" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-p.pdf): The property "GPSTrackRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-q.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-q.pdf): The property "GPSTrack" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-r.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-r.pdf): The property "GPSImgDirectionRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-s.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-s.pdf): The property "GPSImgDirection" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-t.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-t.pdf): The property "GPSMapDatum" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-u.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-u.pdf): The property "GPSDestLatitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-v.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-v.pdf): The property "GPSDestLongitude" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-w.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-w.pdf): The property "GPSDestBearingRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-x.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-x.pdf): The property "GPSDestBearing" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-y.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-y.pdf): The property "GPSDestDistanceRef" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t17-pass-z.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t17-pass-z.pdf): The property "GPSDestDistance" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t18-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-fail-a.pdf): The property "GPSProcessingMethod", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t18-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-fail-b.pdf): The property "GPSAreaInformation", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t18-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-fail-c.pdf): The property "GPSDifferential", which is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t18-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-pass-a.pdf): The property "GPSProcessingMethod" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t18-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-pass-b.pdf): The property "GPSAreaInformation" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t18-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t18-pass-c.pdf): The property "GPSDifferential" is permitted in EXIF Schema for EXIF-specific Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t19-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t19-fail-a.pdf): The property "Lens", which is permitted in EXIF Schema for Additional EXIF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t19-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t19-fail-b.pdf): The property "SerialNumber", which is permitted in EXIF Schema for Additional EXIF Properties in XMP 2005, is not used in accordance with definition

[veraPDF test suite 6-6-2-3-1-t19-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t19-pass-a.pdf): The property "Lens" is permitted in EXIF Schema for Additional EXIF Properties in XMP 2005

[veraPDF test suite 6-6-2-3-1-t19-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.1%20General/veraPDF%20test%20suite%206-6-2-3-1-t19-pass-b.pdf): The property "SerialNumber" is permitted in EXIF Schema for Additional EXIF Properties in XMP 2005

#### 6.6.2.3.2 Extension schemas

[veraPDF test suite 6-6-2-3-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.2%20Extension%20schemas/veraPDF%20test%20suite%206-6-2-3-2-t01-fail-a.pdf): A custom property is used in the Catalog metadata without definition

[veraPDF test suite 6-6-2-3-2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.2%20Extension%20schemas/veraPDF%20test%20suite%206-6-2-3-2-t01-pass-a.pdf): The Catalog metadata defines custom property, which is used in the same metadata

[veraPDF test suite 6-6-2-3-2-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.2%20Extension%20schemas/veraPDF%20test%20suite%206-6-2-3-2-t01-pass-b.pdf): The Catalog metadata defines custom property, which is used in the page metadata

[veraPDF test suite 6-6-2-3-2-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.2%20Extension%20schemas/veraPDF%20test%20suite%206-6-2-3-2-t01-pass-c.pdf): The Catalog metadata defines custom property; The page metadata replaces the definition of this property

[veraPDF test suite 6-6-2-3-2-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.2%20Extension%20schemas/veraPDF%20test%20suite%206-6-2-3-2-t01-pass-d.pdf): The Catalog metadata defines custom value used in a custom property in the page metadata

#### 6.6.2.3.3 Extension schema container schemas

[veraPDF test suite 6-6-2-3-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t01-fail-a.pdf): The pdfaSchema:namespaceURI entry is missing in PDF/A Extension Schema Container Schema

[veraPDF test suite 6-6-2-3-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t01-fail-b.pdf): The pdfaSchema:prefix entry is missing in PDF/A Extension Schema Container Schema

[veraPDF test suite 6-6-2-3-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t01-fail-c.pdf): The pdfaSchema:schema entry is missing in PDF/A Extension Schema Container Schema

[veraPDF test suite 6-6-2-3-3-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t01-fail-f.pdf): A PDF/A Schema Description Schema namespace prefix is not "pdfaSchema"

[veraPDF test suite 6-6-2-3-3-t01-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t01-pass-e.pdf): The pdfaSchema:valueType entry is missing in PDF/A Extension Schema Container Schema
TWG: The pdfaSchema:valueType entry is not essential for validating custom properties

[veraPDF test suite 6-6-2-3-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t02-fail-a.pdf): The pdfaProperty:category entry is missing in PDF/A Property Value Type

[veraPDF test suite 6-6-2-3-3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t02-fail-b.pdf): The pdfaProperty:description entry is missing in PDF/A Property Value Type

[veraPDF test suite 6-6-2-3-3-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t02-fail-c.pdf): The pdfaProperty:name entry is missing in PDF/A Property Value Type

[veraPDF test suite 6-6-2-3-3-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t02-fail-d.pdf): The pdfaProperty:valueType entry is missing in PDF/A Property Value Type

[veraPDF test suite 6-6-2-3-3-t02-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t02-fail-e.pdf): A PDF/A Property Schema namespace prefix is not "pdfaProperty"

[veraPDF test suite 6-6-2-3-3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-a.pdf): The pdfaType:description entry is missing in PDF/A Property Value Type

[veraPDF test suite 6-6-2-3-3-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-b.pdf): The pdfaType:field is missing in the PDF/A ValueType schema

[veraPDF test suite 6-6-2-3-3-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-c.pdf): The pdfaType:namespaceURI is missing in the PDF/A ValueType schema

[veraPDF test suite 6-6-2-3-3-t03-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-e.pdf): The pdfaType:type is missing in the PDF/A ValueType schema

[veraPDF test suite 6-6-2-3-3-t03-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-f.pdf): A PDF/A ValueType Schema namespace prefix is not "pdfaType"

[veraPDF test suite 6-6-2-3-3-t03-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t03-fail-g.pdf): The pdfaType:prefix entry is missing in the PDF/A ValueType schema

[veraPDF test suite 6-6-2-3-3-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t04-fail-a.pdf): The pdfaField:description is missing in the PDF/A Field Value Type schema

[veraPDF test suite 6-6-2-3-3-t04-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t04-fail-b.pdf): The pdfaField:name is missing in the PDF/A Field Value Type schema

[veraPDF test suite 6-6-2-3-3-t04-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t04-fail-c.pdf): The pdfaField:valueType is missing in the PDF/A Field Value Type schema

[veraPDF test suite 6-6-2-3-3-t04-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t04-fail-d.pdf): A PDF/A Field Schema namespace prefix is not "pdfaField"

[veraPDF test suite 6-6-2-3-3-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.2%20Metadata%20streams/6.6.2.3%20Schemas/6.6.2.3.3%20Extension%20schema%20container%20schemas/veraPDF%20test%20suite%206-6-2-3-3-t05-pass-a.pdf): The pdfaSchema:property entry is missing in PDF/A Extension Schema Container Schema
TWG: The pdfaSchema:property entry is not essential for validating custom properties

## 6.6.4 Version and conformance level identification

[veraPDF test suite 6-6-4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-a.pdf): Wrong namespace is used for PDF/A Identification Schema

[veraPDF test suite 6-6-4-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-b.pdf): Wrong prefix is used for a PDF/A Identification Schema

[veraPDF test suite 6-6-4-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-c.pdf): Required "part" property is missing in the PDF/A identification schema

[veraPDF test suite 6-6-4-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-d.pdf): Required "conformance" property is missing in the PDF/A identification schema

[veraPDF test suite 6-6-4-t01-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-e.pdf): Required "part" property contains incorrect value

[veraPDF test suite 6-6-4-t01-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-fail-f.pdf): Required "conformance" property contains incorrect value

[veraPDF test suite 6-6-4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-pass-a.pdf): The "corr" property is used in PDF/A Identification Schema

[veraPDF test suite 6-6-4-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.4%20Version%20and%20conformance%20level%20identification/veraPDF%20test%20suite%206-6-4-t01-pass-b.pdf): The "amd" property is used in PDF/A Identification Schema

## 6.6.6 File provenance information

[veraPDF test suite 6-6-6-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.6%20File%20provenance%20information/veraPDF%20test%20suite%206-6-6-t01-pass-a.pdf): The xmpMM:History property is used in the Catalog metadata; All required fields are specified

[veraPDF test suite 6-6-6-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.6%20File%20provenance%20information/veraPDF%20test%20suite%206-6-6-t01-pass-b.pdf): The xmpMM:History property is used in the Catalog metadata; the 'action' field is not specified

[veraPDF test suite 6-6-6-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.6%20File%20provenance%20information/veraPDF%20test%20suite%206-6-6-t01-pass-c.pdf): The xmpMM:History property is used in the Catalog metadata; the 'parameters' field is not specified

[veraPDF test suite 6-6-6-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.6%20Metadata/6.6.6%20File%20provenance%20information/veraPDF%20test%20suite%206-6-6-t01-pass-d.pdf): The xmpMM:History property is used in the Catalog metadata; the 'when' field is not specified

# 6.9 Optional content

[veraPDF test suite 6-9-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-2b/6.9%20Optional%20content/veraPDF%20test%20suite%206-9-t03-pass-a.pdf): Optional content configuration dictionary specifies Order that lists every OCG in the file

