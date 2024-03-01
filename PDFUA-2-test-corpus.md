# 5 Version identification

[5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t01-fail-a.pdf): PDF/UA Identifier is not present.

[5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t02-fail-a.pdf): PDF/UA part number is set to 3.

[5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t02-pass-a.pdf): PDF/UA-2 Identifier is present.

[5-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t03-fail-a.pdf): Property 'pdfuaid:part' of the PDF/UA Identification Schema doesn't have namespace prefix 'pdfuaid'.

[5-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t04-fail-a.pdf): Property 'pdfuaid:rev' of the PDF/UA Identification Schema doesn't have namespace prefix 'pdfuaid'.

[5-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/5%20Version%20identification/5-t05-fail-a.pdf): Property 'pdfuaid:rev' of the PDF/UA Identification Schema does not have the four digit year number.

# 8.2 Logical structure

## 8.2.2 Real content

[8.2.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.2%20Logical%20structure/8.2.2%20Real%20content/8.2.2-t01-fail-a.pdf): Content is not marked as Artifact and is not tagged as real content.

## 8.2.5 Additional requirements for specific structure types

### 8.2.5.2 Document and DocumentFragment

[8.2.5.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.2%20Logical%20structure/8.2.5%20Additional%20requirements%20for%20specific%20structure%20types/8.2.5.2%20Document%20and%20DocumentFragment/8.2.5.2-t01-fail-a.pdf): The StructureTreeRoot contains no element instead of a Document structure element.

[8.2.5.2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.2%20Logical%20structure/8.2.5%20Additional%20requirements%20for%20specific%20structure%20types/8.2.5.2%20Document%20and%20DocumentFragment/8.2.5.2-t02-fail-a.pdf): The document structure element doesn't belong to the PDF 2.0 namespace.

### 8.2.5.25 List (L, LI, LBody)

[8.2.5.25-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.2%20Logical%20structure/8.2.5%20Additional%20requirements%20for%20specific%20structure%20types/8.2.5.25%20List%20(L,%20LI,%20LBody)/8.2.5.25-t01-fail-a.pdf): The ListNumbering attribute has value None on the List structure element.

# 8.4 Text representation for content

## 8.4.3 Replacements and alternatives for text

[8.4.3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.4%20Text%20representation%20for%20content/8.4.3%20Replacements%20and%20alternatives%20for%20text/8.4.3-t02-fail-a.pdf): The ActualText entry in a property list of marked-content sequence contains PUA values.

[8.4.3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.4%20Text%20representation%20for%20content/8.4.3%20Replacements%20and%20alternatives%20for%20text/8.4.3-t03-fail-a.pdf): The Alt entry in a property list of marked-content sequence contains PUA values.

# 8.5 Real content without textual semantics

## 8.5.1 General

[8.5.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.5%20Real%20content%20without%20textual%20semantics/8.5.1%20General/8.5.1-t01-fail-a.pdf): Line art content does not have an alternate textual representation and is not enclosed within Figure or Formula structure elements.

# 8.6 Text string objects

[8.6-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.6%20Text%20string%20objects/8.6-t01-fail-a.pdf): The Lang entry contains the Unicode PUA value.

# 8.7 Optional content

[8.7-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.7%20Optional%20content/8.7-t01-fail-a.pdf): The Name is not present in the optional content configuration dictionary.

# 8.8 Intra-document destinations

[8.8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.8%20Intra-document%20destinations/8.8-t01-fail-a.pdf): Outline item contains not a structure destination entry.

[8.8-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.8%20Intra-document%20destinations/8.8-t02-fail-a.pdf): GoTo action contains not a structure destination entry.

# 8.9 Annotations

## 8.9.2 Semantics and content

### 8.9.2.1 General

[8.9.2.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.9%20Annotations/8.9.2%20Semantics%20and%20content/8.9.2.1%20General/8.9.2.1-t01-fail-a.pdf): The annotation is not included in the structure tree.

### 8.9.2.2 Annotations as artifacts

[8.9.2.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.9%20Annotations/8.9.2%20Semantics%20and%20content/8.9.2.2%20Annotations%20as%20artifacts/8.9.2.2-t01-fail-a.pdf): An annotation with invisible flag is included in logical structure and is not marked as Artifact.

### 8.9.2.4 Annotation types

#### 8.9.2.4.10 File attachment

[8.9.2.4.10-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.9%20Annotations/8.9.2%20Semantics%20and%20content/8.9.2.4%20Annotation%20types/8.9.2.4.10%20File%20attachment/8.9.2.4.10-t01-fail-a.pdf): The file specification dictionary does not include AFRelationship entry.

# 8.10 Forms

## 8.10.1 General

[8.10.1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.10%20Forms/8.10.1%20General/8.10.1-t02-fail-a.pdf): A Form structure element contains more than one widget annotation.

## 8.10.2 Context

### 8.10.2.3 Contents entry

[8.10.2.3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.10%20Forms/8.10.2%20Context/8.10.2.3%20Contents%20entry/8.10.2.3-t01-fail-a.pdf): Contents entry is not provided to supply description and context for the widget.

## 8.10.3 Fields

[8.10.3.5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.10%20Forms/8.10.3%20Fields/8.10.3.5-t01-fail-a.pdf): The alternative text is not provided for the appearance of a signature graphic.

# 8.14 Use of embedded files

## 8.14.1 Descriptions for embedded files

[8.14.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-2/8.14%20Use%20of%20embedded%20files/8.14.1%20Descriptions%20for%20embedded%20files/8.14.1-t01-fail-a.pdf): The Desc entry is missing for the file specification dictionary in the EmbeddedFiles name tree.

