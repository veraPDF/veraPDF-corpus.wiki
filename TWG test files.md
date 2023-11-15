[TWG test suite A001-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-fail-a.pdf): Number value out of range. Contains 60000.1 Tz in page content stream
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-fail-b.pdf): Number value out of range. Contains /Font [12 0 R 60000.1] in ExtGState dictionary
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-fail-c.pdf): Number value out of range. Contains 60000.0 Tz in page content stream
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-fail-d.pdf): Number value out of range. Contains /Font [12 0 R 60000.0] in ExtGState dictionary
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-fail-e.pdf): Number value out of range. Contains -32676.9 50 Td in content stream
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-pass-a.pdf): Number value out of range. Contains 30000 Tz in page content stream
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-pass-b.pdf): Number value out of range. Contains /Font [12 0 R 30000] in ExtGState dictionary
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-pass-c.pdf): Number value out of range. Contains 30000.1 Tz in page content stream
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A001-pdfa1-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A001-pdfa1-pass-d.pdf): Number value out of range. Contains /Font [12 0 R 30000.1] in ExtGState dictionary
ISO WG Resolution: If a Number is expected according to the PDF specification, then both Integer and Real are accepted and implementation limits apply separately to an Integer and a Real object type. But if a Real is specified as an object type, then only implementation limits for Real apply.

[TWG test suite A002-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A002-pdfa2-fail-a.pdf): The pages resource dictionary contains an XObject, which is inherited by the page dictionary; XObject is used for rendering on the page
ISO WG Resolution: Resources dictionary shall define all named resources referenced by this content stream.

[TWG test suite A002-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A002-pdfa2-fail-b.pdf): The page resource dictionary contains a color space, which is inherited by the Type3 font; Type3 font is referenced from the associated content stream
ISO WG Resolution: Resources dictionary shall define all named resources referenced by this content stream.

[TWG test suite A002-pdfa2-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A002-pdfa2-fail-c.pdf): The page resource dictionary contains a color space, which is inherited by the XObject; XObject is referenced from the associated content stream
ISO WG Resolution: Resources dictionary shall define all named resources referenced by this content stream.

[TWG test suite A003-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A003-pdfa1-pass-a.pdf): Resources of the page dictionary is inherited from an ancestor node in the page tree
ISO WG Resolution: ISO 19005-2 and 19005-3 resolve this ambiguity by requiring that the Resources dictionary is present in the Page dictionary itself, rather than inherited from its parent nodes in the Pages tree.

[TWG test suite A003-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A003-pdfa2-fail-a.pdf): Resources of the page dictionary is inherited from an ancestor node in the page tree
ISO WG Resolution: ISO 19005-2 and 19005-3 resolve this ambiguity by requiring that the Resources dictionary is present in the Page dictionary itself, rather than inherited from its parent nodes in the Pages tree.

[TWG test suite A004-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A004-pdfa1-pass-a.pdf): Named XObject present in a resources dictionary and is referenced from the associated content stream; Nesting level of q/Q operators is 15 in page content stream; Nesting level of q/Q operators is 15 in XObject content stream
ISO WG Resolution: The implementation limits for the number of nested q/Q pairs assume that each content stream is considered in isolation, ignoring the potential cumulative effect of nesting form XObjects.

[TWG test suite A005-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-fail-a.pdf): Maximum length of a string is more than 65535. The last bookmark contains 65827 bytes
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A005-pdfa1-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-fail-b.pdf): Maximum length of a string is more than 65535. Info and XMP dictionaries contain 65550 bytes in Keywords entry
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A005-pdfa1-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-fail-c.pdf): Maximum length of the string (65535) is exceeded. Content stream contains a string with 65538 bytes
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A005-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-pass-a.pdf):  Bookmark contains more than 65535 bytes in octal representation, but has less than maximum allowed length (65535) after decoding from octal format
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A005-pdfa1-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-pass-b.pdf): File is a valid PDF/A-1b document: Bookmark contains more than 65535 bytes in hexadecimal representation, but has less than maximum allowed length (65535) after decoding from hexadecimal format
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A005-pdfa1-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A005-pdfa1-pass-c.pdf): File is a valid PDF/A-1b document: Name object contains more than maximum allowed length (127) bytes in unescaped form, but has less than 127 characters after all escape sequences are decoded
ISO WG Resolution: The length of a Name or a String object is defined as the length of its internal byte representation resulting from decoding all escape sequences used to represent the Name or a String in the PDF file, or decoding the hexadecimal representation of a String.

[TWG test suite A006-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A006-pdfa1-fail-a.pdf): Width information for rendered glyphs is incosistent in Type3 font
ISO WG Resolution: For every font embedded in a conforming file, the glyph width information in the font dictionary and in the embedded font program shall be consistent for every glyph used for rendering with a rendering mode other than 3. Glyphs that are used only with rendering mode 3 are exempt from this requirement.

[TWG test suite A006-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A006-pdfa1-pass-a.pdf): File is a valid PDF/A-1b document: In embedded font, which not used for rendering, the glyphs width information are not consistent in the font dictionary and in the embedded font program 
ISO WG Resolution: For every font embedded in a conforming file, the glyph width information in the font dictionary and in the embedded font program shall be consistent for every glyph used for rendering with a rendering mode other than 3. Glyphs that are used only with rendering mode 3 are exempt from this requirement.

[TWG test suite A007-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A007-pdfa2-fail-a.pdf): Character identifier greater than 65535
ISO WG Resolution: The implementation limit for CID values is applied to a CMap syntax to guarantee that the CMap stream can be parsed.

[TWG test suite A007-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A007-pdfa2-fail-b.pdf): File is not a valid PDF/A-2b document: Maximum value of a CID (65535) is exceeded in the CMap
ISO WG Resolution: The implementation limit for CID values is applied to a CMap syntax to guarantee that the CMap stream can be parsed.

[TWG test suite A008-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A008-pdfa1-pass-a.pdf): Vertical width information (/W2 entry) for rendered glyphs is incosistent in CID font
ISO WG Resolution: Consistency for glyph metrics in vertical writing mode is out of scope in ISO 19005-1, ISO 19005-2 and ISO 19005-3. Accordingly, validators of these parts of ISO 19005 are not obliged to validate documents in this regard.

[TWG test suite A009-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A009-pdfa1-fail-a.pdf): LZW compression used for private data. A stream reffered from Catalog dictionary by /XXData key
ISO WG Resolution: A conforming PDF/A-1 document may contain any custom data not specified by PDF Reference. However, this data shall not be used for rendering by a conforming reader and shall still comply to the requirements of clauses 6.1.2-6.1.11.

[TWG test suite A009-pdfa1-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A009-pdfa1-fail-b.pdf): Maximum length of a string is more than 65535. Catalog contains a custom entry with the string value of length 65540
ISO WG Resolution: A conforming PDF/A-1 document may contain any custom data not specified by PDF Reference. However, this data shall not be used for rendering by a conforming reader and shall still comply to the requirements of clauses 6.1.2-6.1.11.

[TWG test suite A010-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A010-pdfa1-fail-a.pdf): A named XObject, which has name more than 127 bytes, is present in a resources dictionary, but is not referenced from the associated content stream
ISO WG Resolution: Any named resource present in a resources dictionary, but whose name is not referenced from the associated content stream, is not used for rendering and therefore shall be exempt from all requirements of this part of ISO 19005 except for clauses 6.1.2 to 6.1.11.

[TWG test suite A011-A015-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A011-A015-pdfa1-fail-a.pdf): Different device-dependent colors are used for Fill & Stroke operation; For Fill operation -  DeviceCMYK is used; For Stroke operation - DeviceRGB is used; The path is drawn by an operator S; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile
ISO WG Resolution: The colours shall also be specified (even if not used for rendering) in a device-independent manner according to 19005-1, 6.2.3.1; 19005-2, 6.2.4.1 and ISO 19005-3, 6.2.4.1.

[TWG test suite A011-A015-pdfa1-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A011-A015-pdfa1-fail-b.pdf): DeviceCMYK and DeviceRGB colors are used for Fill operation but DeviceRGB is used after DeviceCMYK; The path is drawn by an operator f; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile
ISO WG Resolution: The colours shall also be specified (even if not used for rendering) in a device-independent manner according to 19005-1, 6.2.3.1; 19005-2, 6.2.4.1 and ISO 19005-3, 6.2.4.1.

[TWG test suite A011-A015-pdfa1-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A011-A015-pdfa1-fail-c.pdf): Different device-dependent colors are used for Fill operation; For Stroke operation -  DeviceCMYK is used; For Fill operation - DeviceRGB is used; The path is drawn by an operator f; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile
ISO WG Resolution: The colours shall also be specified (even if not used for rendering) in a device-independent manner according to 19005-1, 6.2.3.1; 19005-2, 6.2.4.1 and ISO 19005-3, 6.2.4.1.

[TWG test suite A011-A015-pdfa1-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A011-A015-pdfa1-fail-d.pdf): DeviceCMYK and DeviceRGB colors are used for Stroke operation but DeviceRGB is used after DeviceCMYK; The path is drawn by an operator S; the PDF/A-1 OutputIntent uses a RGB-based output ICC profile
ISO WG Resolution: The colours shall also be specified (even if not used for rendering) in a device-independent manner according to 19005-1, 6.2.3.1; 19005-2, 6.2.4.1 and ISO 19005-3, 6.2.4.1.

[TWG test suite A012-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A012-pdfa1-pass-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is appearance subdictionary
ISO WG Resolution: The button fields may also have multiple appearance states. Accordingly, the push button shall always have an appearance subdictionary as the value of the N key, even if it has only a single entry.

[TWG test suite A012-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A012-pdfa2-fail-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is an appearance stream
ISO WG Resolution: The button fields may also have multiple appearance states. Accordingly, the push button shall always have an appearance subdictionary as the value of the N key, even if it has only a single entry.  

[TWG test suite A012-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A012-pdfa2-pass-a.pdf): Widget annotation has FT key with a value of Btn, the value of the N key is an appearance subdictionary
ISO WG Resolution: The button fields may also have multiple appearance states. Accordingly, the push button shall always have an appearance subdictionary as the value of the N key, even if it has only a single entry.  

[TWG test suite A013-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A013-pdfa1-pass-a.pdf): The ICC profile ICC.1:2001-04 (internal version 2.4.0) is used in a PDF/A-1b file
ISO WG Resolution: As any conforming ISO 19005-1 reader shall process ICC profiles with internal major version 2, such ICC profiles should be allowed in ISO 19005-1. In addition to the versions of ICC specifications supported by PDF Reference 4.5.4, ICC profiles based on ICC.1:2001-04 (internal version 2.4.0) is also permitted.

[TWG test suite A014-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A014-pdfa1-fail-a.pdf): OpenType font is used for rendering
ISO WG Resolution: The OpenType file format is not recognized in the PDF 1.4 Reference, and thus shall result in a ISO 19005-1 validation error due to an unsupported font file format.

[TWG test suite A016-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A016-pdfa2-fail-a.pdf): Embedded Type1 font contains a CharSet string that does not list the all character names of all glyphs present in the font program
ISO WG Resolution: These keys are depreciated in PDF 2.0. However, existing standards unambiguously define CharSet and CIDSet entries; the text of these specifications does not change.

[TWG test suite A016-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A016-pdfa2-fail-b.pdf): Embedded CID font contains a CIDSet stream that does not list all character names of all glyphs present in the font program
ISO WG Resolution: These keys are depreciated in PDF 2.0. However, existing standards unambiguously define CharSet and CIDSet entries; the text of these specifications does not change.

[TWG test suite A016-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A016-pdfa2-pass-a.pdf): Embedded Type1 font contains a CharSet string that lists all character names of all glyphs present in the font program
ISO WG Resolution: These keys are depreciated in PDF 2.0. However, existing standards unambiguously define CharSet and CIDSet entries; the text of these specifications does not change.

[TWG test suite A016-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A016-pdfa2-pass-b.pdf): Embedded CID font contains a CIDSet stream that lists all character names of all glyphs present in the font program
ISO WG Resolution: These keys are depreciated in PDF 2.0. However, existing standards unambiguously define CharSet and CIDSet entries; the text of these specifications does not change.

[TWG test suite A017-pdfa1-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A017-pdfa1-fail-a.pdf): Page metadata is compressed
ISO WG Resolution: All other "shall" clauses of ISO 19005-1 concern only the document Metadata stream referenced from the Catalog dictionary. This has been changed in ISO 19005-2 and ISO 19005-3, which add additional requirements for non-document level Metadata streams.

[TWG test suite A018-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A018-pdfa2-fail-a.pdf): Named XObject contains rg operator with value 1.173e-38 as first operand
ISO WG Resolution: Non-zero values between the positive and negative thresholds are not permitted in ISO 19005-2 and ISO 19005-3 since this is clearly defined in these standards.

[TWG test suite A018-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A018-pdfa2-fail-b.pdf): Colored Pattern contains entry /YStep operator with value -1.173e-38
ISO WG Resolution: Non-zero values between the positive and negative thresholds are not permitted in ISO 19005-2 and ISO 19005-3 since this is clearly defined in these standards.

[TWG test suite A018-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A018-pdfa2-pass-a.pdf): Named XObject contains rg operator with value 1.175e-38 as first operand
ISO WG Resolution: Non-zero values between the positive and negative thresholds are not permitted in ISO 19005-2 and ISO 19005-3 since this is clearly defined in these standards.

[TWG test suite A018-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A018-pdfa2-pass-b.pdf): Colored Pattern contains entry /YStep operator with value -1.175e-38
ISO WG Resolution: Non-zero values between the positive and negative thresholds are not permitted in ISO 19005-2 and ISO 19005-3 since this is clearly defined in these standards.

[TWG test suite A019-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A019-pdfa2-pass-a.pdf): The page content stream contains an operator l with value 3.4029*10^38 as first operand
ISO WG Resolution: The maximal real value is given (slightly) incorrectly in the implementation limits of ISO 19005-2. The requirement itself is unambiguous; implementation is outside the scope of the ISO WG.

[TWG test suite A019-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A019-pdfa2-pass-b.pdf): The page content stream contains an operator cm with value -3.4029*10^38 as fifth operand
ISO WG Resolution: The maximal real value is given (slightly) incorrectly in the implementation limits of ISO 19005-2. The requirement itself is unambiguous; implementation is outside the scope of the ISO WG.

[TWG test suite A020-pdfa1-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A020-pdfa1-pass-a.pdf): Semantic meaning of the XMP property "PlanarConfiguration" is violated while the value type is correct 
ISO WG Resolution: : Semantic meaning of the XMP property "PlanarConfiguration" is violated while the value type is correct 

[TWG test suite A020-pdfa1-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A020-pdfa1-pass-b.pdf): : Semantic meaning of the XMP property "YCbCrSubSampling" is violated while the value type is correct 
ISO WG Resolution: XMP values shall be validated by only considering their type. Other semantic meaning that can possibly inferred by the name or description of the property shall be disregarded.

[TWG test suite A021-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A021-pdfa2-pass-a.pdf): The xmpMM:History property is used in the Catalog metadata; All required fields are specified
ISO WG Resolution: Requirements on the xmpMM:History property are application requirements, and are thus irrelevant to ISO 19005 validation.

[TWG test suite A021-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A021-pdfa2-pass-b.pdf): The xmpMM:History property is used in the Catalog metadata; the 'action' field is not specified
ISO WG Resolution: Requirements on the xmpMM:History property are application requirements, and are thus irrelevant to ISO 19005 validation.

[TWG test suite A021-pdfa2-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A021-pdfa2-pass-c.pdf): The xmpMM:History property is used in the Catalog metadata; the 'parameters' field is not specified
ISO WG Resolution: Requirements on the xmpMM:History property are application requirements, and are thus irrelevant to ISO 19005 validation.

[TWG test suite A021-pdfa2-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A021-pdfa2-pass-d.pdf): The xmpMM:History property is used in the Catalog metadata; the 'when' field is not specified
ISO WG Resolution: Requirements on the xmpMM:History property are application requirements, and are thus irrelevant to ISO 19005 validation.

[TWG test suite A024-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-fail-a.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in the ExtGState dictionary, overprinting for stroke is set to true
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A024-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-fail-b.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in the ExtGState dictionary, overprinting for fill is set to true
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A024-pdfa2-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-fail-c.pdf): ICCBased CMYK colour space is used for rendering; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for btoh fill and stroke is set to true
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A024-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-pass-a.pdf): ICCBased RGB colour space is used for rendering; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for both stroke and fill is set to true
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A024-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-pass-b.pdf): ICCBased CMYK colour space is used for fill operation; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for stroke is set to true, overprinting for fill is false
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A024-pdfa2-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A024-pdfa2-pass-c.pdf): ICCBased CMYK colour space is used for stroke; Overprint mode (OPM) is set to 1 in ExtGState dictionary, overprinting for fill is set to true, overprinting for stoke is false
ISO WG Resolution: Overprint mode (as set by the OPM value in an ExtGState dictionary) shall not be one (1) when an ICCBased CMYK colour space is used for stroke and overprinting for stroke is set to true, or when ICCBased CMYK colour space is used for fill and overprinting for fill is set to true, or both.

[TWG test suite A025-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A025-pdfa2-fail-a.pdf): A CMap references another CMap that is not predefined
ISO WG Resolution: The “usecmap” operator inside the embedded CMap shall only refer to the predefined CMaps. Referring to other embedded CMaps might cause ambiguities, and shall be avoided.

[TWG test suite A025-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A025-pdfa2-pass-a.pdf): A CMap reference another CMap that is listed in ISO 32000-1:2008
ISO WG Resolution: The “usecmap” operator inside the embedded CMap shall only refer to the predefined CMaps. Referring to other embedded CMaps might cause ambiguities, and shall be avoided.

[TWG test suite A026-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A026-pdfa2-pass-a.pdf): An Image XObjects dictionary contains an SMask key; DeviceGray colour space is used as value of the ColorSpace entry in soft mask; The document contains no GTS_PDFA1 OutputIntent
ISO WG Resolution: DeviceGray shall only be used if a device independent DefaultGray colour space has been set when the DeviceGray colour space is used, or if a PDF/A OutputIntent is present, or as a value of the ColorSpace entry in soft mask image dictionaries.

[TWG test suite A027-pdfa3-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-fail-a.pdf): The document contains an embedded file. The AFRelationship key is missing in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-fail-b.pdf): The PDF document contains embedded file. The AFRelationship key has value Data in a file specification dictionary. AF key is not defined
ISO WG Resolution: Each embedded file shall represent the data associated with the entire document or its parts. In particular, each file specification dictionary shall be present in at least one of the arrays referred by the AF key as specified in E.3-E.8.

[TWG test suite A027-pdfa3-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-fail-c.pdf): The PDF document contains embedded file. The AFRelationship key has value Unspecified in a file specification dictionary. AF key is not defined
ISO WG Resolution: Each embedded file shall represent the data associated with the entire document or its parts. In particular, each file specification dictionary shall be present in at least one of the arrays referred by the AF key as specified in E.3-E.8.

[TWG test suite A027-pdfa3-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-fail-d.pdf): The PDF document contains embedded file. The AFRelationship key has value Supplement in a file specification dictionary. AF key is not defined
ISO WG Resolution: Each embedded file shall represent the data associated with the entire document or its parts. In particular, each file specification dictionary shall be present in at least one of the arrays referred by the AF key as specified in E.3-E.8.

[TWG test suite A027-pdfa3-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-fail-e.pdf): The PDF document contains embedded file. The AFRelationship key has value Source in a file specification dictionary. AF key is not defined
ISO WG Resolution: Each embedded file shall represent the data associated with the entire document or its parts. In particular, each file specification dictionary shall be present in at least one of the arrays referred by the AF key as specified in E.3-E.8.

[TWG test suite A027-pdfa3-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-a.pdf): The PDF document contains embedded file. The AFRelationship key has value Source in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-b.pdf): The PDF document contains embedded file. The AFRelationship key has value Data in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-c.pdf): The PDF document contains embedded file. The AFRelationship key has value Unspecified in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-d.pdf): The PDF document contains embedded file. The AFRelationship key has value Supplement in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-e.pdf): The PDF document contains embedded file. The AFRelationship key has value Alternative in a file specification dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-f.pdf): The PDF document contain embedded file. The AFRelationship key has value Supplement in a file specification dictionary. AF key is defined in the Page dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A027-pdfa3-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A027-pdfa3-pass-g.pdf): The PDF document contain embedded file. The AFRelationship key has value Undefined in a file specification dictionary. AF key is defined in the annotation dictionary
ISO WG Resolution: In order to enable identification of the relationship between the file specification dictionary and the content that is referring to it, a new (required) key, AFRelationship, has been defined (see ISO 32000-2, Table 43) and its presence in the file specification dictionary is required

[TWG test suite A028-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A028-pdfa2-fail-a.pdf): A colored tiling pattern uses the DeviceCMYK color space. The document does not contain output intent. The page content stream, where the pattern is used, defines DefaultCMYK entry pointing to an ICC-based color space
ISO WG Resolution: Any default colour space as specified in ISO 32000-1, 8.6.5.6 shall also be defined in the explicitly associated resources dictionary. A conforming reader shall ignore any resources not defined in this resources dictionary.

[TWG test suite A028-pdfa2-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A028-pdfa2-fail-b.pdf): Both the first and the second page have the identical page content, which uses the DeviceRGB color space. In addition, the first page has DefaultRGB key defined pointing to an ICCBased color space. The output intent is not defined. It is expected that the document fails, but all errors are located only on the second page.
ISO WG Resolution: Any default colour space as specified in ISO 32000-1, 8.6.5.6 shall also be defined in the explicitly associated resources dictionary. A conforming reader shall ignore any resources not defined in this resources dictionary.

[TWG test suite A028-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A028-pdfa2-pass-a.pdf): DeviceCMYK colour space is used for path drawing on the page; DefaultCMYK key is defined ans refers to an ICCBased CMYK colorspace; Document doesn't contain a GTS_PDFA1 OutputIntent
ISO WG Resolution: Any default colour space as specified in ISO 32000-1, 8.6.5.6 shall also be defined in the explicitly associated resources dictionary. A conforming reader shall ignore any resources not defined in this resources dictionary.

[TWG test suite A028-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A028-pdfa2-pass-b.pdf): DeviceRGB colour space is used for a inline image; the PDF/A-1 OutputIntent uses a CMYK-based output ICC profile; DefaultRGB uses and ICCBased RGB colorspace
ISO WG Resolution: Any default colour space as specified in ISO 32000-1, 8.6.5.6 shall also be defined in the explicitly associated resources dictionary. A conforming reader shall ignore any resources not defined in this resources dictionary.

[TWG test suite A029-pdfa2-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A029-pdfa2-fail-a.pdf): The pdfaSchema:valueType and pdfaType:field entries are present in PDF/A Extension Schema Container Schema; The pdfaType:description entry is missing
ISO WG Resolution: No empty entry is required to be present. e.g. if no custom value type is used then none of the entries in Table 4 or Table 5 have to be present in an embedded extension schema. ISO 19005-1, -2 and -3 validators shall allow missing pdfaSchema:valueType field in the Extension Schema definition, and treat it as an equivalent of an empty array.

[TWG test suite A029-pdfa2-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A029-pdfa2-pass-a.pdf): The pdfaSchema:valueType and pdfaType:field entries are missing in PDF/A Extension Schema Container Schema
ISO WG Resolution: No empty entry is required to be present. e.g. if no custom value type is used then none of the entries in Table 4 or Table 5 have to be present in an embedded extension schema. ISO 19005-1, -2 and -3 validators shall allow missing pdfaSchema:valueType field in the Extension Schema definition, and treat it as an equivalent of an empty array.

[TWG test suite A029-pdfa2-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A029-pdfa2-pass-b.pdf): The pdfaSchema:valueType and pdfaType:field entries are missing in PDF/A Extension Schema Container Schema; The custom property uses a simple value type
ISO WG Resolution: No empty entry is required to be present. e.g. if no custom value type is used then none of the entries in Table 4 or Table 5 have to be present in an embedded extension schema. ISO 19005-1, -2 and -3 validators shall allow missing pdfaSchema:valueType field in the Extension Schema definition, and treat it as an equivalent of an empty array.

[TWG test suite A029-pdfa2-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A029-pdfa2-pass-c.pdf): The pdfaSchema:valueType, pdfaType:field and pdfaType:description entries are present in PDF/A Extension Schema Container Schema
ISO WG Resolution: No empty entry is required to be present. e.g. if no custom value type is used then none of the entries in Table 4 or Table 5 have to be present in an embedded extension schema. ISO 19005-1, -2 and -3 validators shall allow missing pdfaSchema:valueType field in the Extension Schema definition, and treat it as an equivalent of an empty array.

[TWG test suite A029-pdfa2-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/TWG%20test%20files/TWG%20test%20suite%20A029-pdfa2-pass-d.pdf): The pdfaSchema:valueType and pdfaType:description entries are present in PDF/A Extension Schema Container Schema; The pdfaType:field enrty is missing
ISO WG Resolution: No empty entry is required to be present. e.g. if no custom value type is used then none of the entries in Table 4 or Table 5 have to be present in an embedded extension schema. ISO 19005-1, -2 and -3 validators shall allow missing pdfaSchema:valueType field in the Extension Schema definition, and treat it as an equivalent of an empty array.

