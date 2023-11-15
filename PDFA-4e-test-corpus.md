# 6.2 Graphics

## 6.2.4 Colour spaces

### 6.2.4.1 General

[veraPDF test suite 6-2-4-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.2%20Graphics/6.2.4%20Colour%20spaces/6.2.4.1%20General/veraPDF%20test%20suite%206-2-4-1-t01-pass-a.pdf): CalRGB colour space is used in 3D annotation; Document doesn't contain GTS_PDFA1 OutputIntent

[veraPDF test suite 6-2-4-1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.2%20Graphics/6.2.4%20Colour%20spaces/6.2.4.1%20General/veraPDF%20test%20suite%206-2-4-1-t01-pass-b.pdf): ICCBased RGB colour space is used in 3D annotation; Document doesn't contain GTS_PDFA1 OutputIntent

### 6.2.4.3 Uncalibrated - Device colour spaces

[veraPDF test suite 6-2-4-3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.2%20Graphics/6.2.4%20Colour%20spaces/6.2.4.3%20Uncalibrated%20-%20Device%20colour%20spaces/veraPDF%20test%20suite%206-2-4-3-t02-fail-a.pdf): DeviceRGB colour space is used in 3D annotation; Document does't contain GTS_PDFA1 OutputIntent

# 6.3 Annotations

## 6.3.1 Annotation types

[veraPDF test suite 6-3-1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-fail-a.pdf): The Subtype entry in a 3D stream dictionary has a value which is not U3D or PRC

[veraPDF test suite 6-3-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-pass-a.pdf): The Subtype entry in a 3D stream dictionary has a value U3D

[veraPDF test suite 6-3-1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-pass-b.pdf): The Subtype entry in a 3D stream dictionary has a value PRC

[veraPDF test suite 6-3-1-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-pass-c.pdf): Annotation type '3D' is used in the PDF document

[veraPDF test suite 6-3-1-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.1%20Annotation%20types/veraPDF%20test%20suite%206-3-1-t01-pass-d.pdf): Annotation type 'Rich Media' is used in the PDF document

## 6.3.2 Annotation dictionaries

[veraPDF test suite 6-3-2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-a.pdf): The F key is missing in a 3D annotation dictionary

[veraPDF test suite 6-3-2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.2%20Annotation%20dictionaries/veraPDF%20test%20suite%206-3-2-t01-fail-b.pdf): The F key is missing in a RichMedia annotation dictionary

## 6.3.3 Annotation appearances

[veraPDF test suite 6-3-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-a.pdf): The 3D annotation has no appearance dictionary

[veraPDF test suite 6-3-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.3%20Annotations/6.3.3%20Annotation%20appearances/veraPDF%20test%20suite%206-3-3-t01-fail-b.pdf): The RichMedia annotation has no appearance dictionary

# 6.6 Action

## 6.6.1 General

[veraPDF test suite 6-6-1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.6%20Action/6.6.1%20General/veraPDF%20test%20suite%206-6-1-t01-pass-a.pdf): A SetOCGState action is used in the document

[veraPDF test suite 6-6-1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.6%20Action/6.6.1%20General/veraPDF%20test%20suite%206-6-1-t01-pass-b.pdf): A GoTo3DView action is used in the document

# 6.7 Metadata

## 6.7.3 Version identification

[veraPDF test suite 6-7-3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.7%20Metadata/6.7.3%20Version%20identification/veraPDF%20test%20suite%206-7-3-t01-fail-a.pdf): "conformance" property is empty in the PDF/A identification schema

[veraPDF test suite 6-7-3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.7%20Metadata/6.7.3%20Version%20identification/veraPDF%20test%20suite%206-7-3-t01-fail-b.pdf): Required "conformance" property is missing in the PDF/A identification schema

[veraPDF test suite 6-7-3-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.7%20Metadata/6.7.3%20Version%20identification/veraPDF%20test%20suite%206-7-3-t01-fail-c.pdf): Required "conformance" property contains incorrect value

[veraPDF test suite 6-7-3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.7%20Metadata/6.7.3%20Version%20identification/veraPDF%20test%20suite%206-7-3-t01-pass-a.pdf): Required "conformance" property contains value E

# 6.9 Embedded files

[veraPDF test suite 6-9-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_A-4e/6.9%20Embedded%20files/veraPDF%20test%20suite%206-9-t01-pass-a.pdf): The document contains embedded files: odp, pdf, binary file, png, xlsx

