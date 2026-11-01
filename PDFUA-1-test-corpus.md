# 5 Version identification

[5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t01-fail-a.pdf): PDF/UA Identifier is not present.

[5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t01-pass-a.pdf): PDF/UA Identifier is present.

[5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t02-fail-a.pdf): \<pdfuaid:part\>2\</pdfuaid:part\> is present.

[5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t02-pass-a.pdf): \<pdfuaid:part\>1\</pdfuaid:part\> is present.

[5-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t03-fail-a.pdf): Property 'part' of the PDF/UA Identification Schema has namespace 'pdfuaia' prefix.

[5-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t03-pass-a.pdf): Property 'part' of the PDF/UA Identification Schema has namespace 'pdfuaid' prefix.

[5-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t04-fail-a.pdf): Property 'amd' of the PDF/UA Identification Schema has namespace 'pdfuaia' prefix.

[5-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t04-pass-a.pdf): Property 'amd' of the PDF/UA Identification Schema has namespace 'pdfuaid' prefix.

[5-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t05-fail-a.pdf): Property 'corr' of the PDF/UA Identification Schema has namespace 'pdfuaia' prefix.

[5-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/5%20Version%20identification/5-t05-pass-a.pdf): Property 'corr' of the PDF/UA Identification Schema has namespace 'pdfuaid' prefix.

# 7.1 General

[7.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t01-fail-a.pdf): All real content is tagged.
Artifact is present in real content.

[7.1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t01-pass-a.pdf): All real content is tagged.
Artifact is not tagged in the structure tree.

[7.1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t01-pass-b.pdf): Artifact is present in P.
P has not MCID.

[7.1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t02-fail-a.pdf): Note is real content.
Note is present in Artifact.

[7.1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t02-pass-a.pdf): Note is real content.
Note is not present in Artifact.

[7.1-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t02-pass-b.pdf): junk is present in Artifact.
junk has not MCID.

[7.1-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t03-fail-a.pdf): Image is not marked as Artifact or real content.

[7.1-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t03-fail-b.pdf): Content stream doesn't contain an "Artifact" tag.

[7.1-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t03-pass-a.pdf): Content is marked as Artifact.
Real content is tagged.

[7.1-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t03-pass-b.pdf): Content stream explicitly distinguished with the "Artifact" tag.

[7.1-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t04-fail-a.pdf): Suspect entry is present with value of true in MarkInfo dictionary.

[7.1-t04-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t04-pass-a.pdf): Suspect entry is present with value of false in MarkInfo dictionary.

[7.1-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-fail-a.pdf): RoleMap entry is present with value : "Standard - \> p".
p is not standard type; standard type is P(case sensitive).

[7.1-t05-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-fail-b.pdf): RoleMap entry is present with next values:
• Standard -> Text body
• Text body -> p(case sensitive)

[7.1-t05-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-fail-c.pdf): Standard structure element is remapped to empty string.
• Standard -> ""

[7.1-t05-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-fail-d.pdf): Non-standard structure elements "Text body" and "Standard" are rolemapped to each other.

[7.1-t05-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-pass-a.pdf): RoleMap entry is present with value : "Standard - \> P".

[7.1-t05-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t05-pass-b.pdf): RoleMap entry is present with next values:
• Standard -> Text body
• Text body -> P

[7.1-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t06-fail-a.pdf): Rolemap entry is present.
LI rolemapped to LI.

[7.1-t06-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t06-pass-a.pdf): All structure elements in document have Standard type.

[7.1-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t07-fail-a.pdf): Document is remapped to Book.

[7.1-t07-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t07-pass-a.pdf): All structure elements are standard.

[7.1-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t08-fail-a.pdf): Metadata stream is not present.

[7.1-t08-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t08-pass-a.pdf): Metadata stream is present.

[7.1-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t09-fail-a.pdf): dc:title is not present in metadata stream.

[7.1-t09-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t09-pass-a.pdf): dc:title "title" is present in metadata stream.

[7.1-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t10-fail-a.pdf): DisplayDocTitle entry is not present in ViewerPreferences dictionary.

[7.1-t10-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t10-fail-b.pdf): "DisplayDocTitle: False" is present in ViewerPreferences dictionary.

[7.1-t10-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t10-pass-a.pdf): "DisplayDocTitle: True" is present in ViewerPreferences dictionary.

[7.1-t11-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.1%20General/7.1-t11-fail-a.pdf): StructTreeRoot entry of the document catalog dictionary is not present.

# 7.2 Text

[7.2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t02-fail-a.pdf): Lang entry is not present in Document Catalog for determine language of "Outlines".

[7.2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t02-pass-a.pdf): Lang entry is present in Document Catalog.

[7.2-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-fail-a.pdf): P is enclosed in Table structure element.

[7.2-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-fail-b.pdf): More than one Caption is present in Table.

[7.2-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-fail-c.pdf): Caption is not a first or last child of Table.

[7.2-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-pass-a.pdf): Caption is a last child of Table.
THead may be present and shall be only one.
"THead" shall be followed by one or more "TBody".
TFoot may be present and shall be only one.
Each TH and TD shall be enclosed in TR.
Each TR shall be enclosed in Table.

[7.2-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-pass-b.pdf): Caption is a first child of Table.
THead may be present and shall be only one.
"THead" shall be followed by one or more "TBody".
TFoot may be present and shall be only one.
Each TH and TD shall be enclosed in TR.
Each TR shall be enclosed in Table.

[7.2-t03-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t03-pass-c.pdf): Caption is a last child of Table.
Each TH and TD shall be enclosed in TR.
Each TR shall be enclosed in Table.

[7.2-t04-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t04-fail-a.pdf): TR is not enclosed in Table, THead, TBody or TFoot.

[7.2-t05-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t05-fail-a.pdf): THead is not enclosed in Table.

[7.2-t06-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t06-fail-a.pdf): TBody is not enclosed in Table.

[7.2-t07-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t07-fail-a.pdf): TFoot is not enclosed in Table.

[7.2-t08-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t08-fail-a.pdf): TH is not enclosed in TR.

[7.2-t09-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t09-fail-a.pdf): TD is not enclosed in TR.

[7.2-t10-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t10-fail-a.pdf): THead-TR contains Span.

[7.2-t11-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t11-fail-a.pdf): More than one THead is present.

[7.2-t12-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t12-fail-a.pdf): More than one TFoot is present.

[7.2-t13-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t13-fail-a.pdf): TFoot is present without TBody.

[7.2-t14-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t14-fail-a.pdf): THead is present without TBody.

[7.2-t15-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t15-pass-a.pdf): Attribute RowSpan with value 2 is present in empty cell.
Attribute ColSpan with value 3 is present in TH1.

[7.2-t15-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t15-pass-b.pdf): Reading order of Table is good.

[7.2-t17-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-fail-a.pdf): Each List items are not enclosed in List structure element.

[7.2-t17-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-a.pdf): Caption is a first child of List.
Each LI is present in L.
Each Lbl and LBody is present in LI.
LBody contains Paragraph BLSE.

[7.2-t17-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-b.pdf): Caption is a first child of List.
Each LI is present in L.
Lbl and LBody are not present in LI.

[7.2-t17-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-c.pdf): Lbl is present in L.
LBody is not present in L.

[7.2-t17-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-d.pdf): Lbl is not present in L.
LBody is present in L.

[7.2-t17-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-e.pdf): Caption is not a child of List.
Each LI is present in L.
Each Lbl and LBody is present in LI.
LBody contains Paragraph BLSE.

[7.2-t17-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-f.pdf): Lbl is not enclosed in LI.

[7.2-t17-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t17-pass-g.pdf): List is present in List.

[7.2-t18-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t18-fail-a.pdf): LBody is not enclosed in LI.

[7.2-t19-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t19-fail-a.pdf): Caption is not a first child of List.

[7.2-t19-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t19-fail-b.pdf): Span is a child of L.

[7.2-t19-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t19-fail-c.pdf): More than one Caption is present in List.

[7.2-t20-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t20-fail-a.pdf): Span is present in first LI.

[7.2-t20-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t20-fail-b.pdf): L is present in List item.

[7.2-t21-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t21-fail-a.pdf): ActualText entry is present in H1 structure element.
Lang entry is not present in Document Catalog, structure element dictionary.

[7.2-t21-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t21-pass-a.pdf): ActualText entry is present in H1 structure element.
Lang entry is present in Document Catalog.

[7.2-t21-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t21-pass-b.pdf): Lang and ActualText entries are present in H1.

[7.2-t21-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t21-pass-c.pdf): Lang entry is present in Document structure element, Document is a parent structure element.
ActualText is present in Second Paragraph.

[7.2-t22-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t22-fail-a.pdf): Alt entry is present in Figure.
Lang entry is not present in Document Catalog, structure element dictionary.

[7.2-t22-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t22-pass-a.pdf): Alt entry is present in Figure.
Lang entry is present in Document Catalog.

[7.2-t22-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t22-pass-b.pdf): Lang and Alt entries are present in Figure.

[7.2-t22-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t22-pass-c.pdf): Lang entry is present in Document structure element, Document is a parent structure element.
Alt is present in Figure.

[7.2-t23-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t23-fail-a.pdf): E entry is present in P structure element.
Lang entry is not present in Document Catalog, structure element dictionary.

[7.2-t23-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t23-pass-a.pdf): E entry is present in Paragraph.
Lang entry is present in Document Catalog.

[7.2-t23-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t23-pass-b.pdf): Lang and E entries are present in Paragraph.

[7.2-t23-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t23-pass-c.pdf): Lang entry is present in Document structure element,  Document is a parent structure element.
E is present in Span.

[7.2-t24-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t24-fail-a.pdf): Lang entry is not present in Document Catalog, structure element dictionary.

[7.2-t24-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t24-pass-a.pdf): Lang entry is present in Document Catalog.

[7.2-t24-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t24-pass-b.pdf): Lang and Contents entries are present in Link.

[7.2-t25-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t25-fail-a.pdf): Lang is not present in Form or Document Catalog.

[7.2-t25-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t25-pass-a.pdf): Lang is present in Document Catalog.

[7.2-t25-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t25-pass-b.pdf): Lang and TU entries are present in Form.

[7.2-t26-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t26-fail-a.pdf): TOCI is not contained in TOC.

[7.2-t26-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t26-pass-a.pdf): TOCI is contained in TOC.

[7.2-t27-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t27-fail-a.pdf): TOCI and TOC are immediately children of TOC.
Caption is a last child of TOC.

[7.2-t27-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t27-fail-b.pdf): TOCI and TOC are immediately children of TOC.
More than one Caption is present as a child of TOC.

[7.2-t27-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t27-fail-c.pdf): P is a children of TOC.

[7.2-t27-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t27-pass-a.pdf): TOCI and TOC are immediately children of TOC.
Caption is a first child of TOC.

[7.2-t29-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-a.pdf): Lang entry is present in Document Catalog.
Primary-subtag of Lang is "portugues".

[7.2-t29-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-b.pdf): Lang entry is present in Document Catalog.
Primary-subtag of Lang is digit.

[7.2-t29-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-c.pdf): Lang entry is present in Document Catalog.
Primary-subtag of Lang is empty.

[7.2-t29-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-d.pdf): Lang entry is present in Paragraph.
Primary-subtag of Lang is "portugues".

[7.2-t29-fail-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-e.pdf): Lang entry is present in Paragraph.
Primary-subtag of Lang is digit.

[7.2-t29-fail-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-f.pdf): Lang entry is present in Paragraph.
Primary-subtag of Lang is empty.

[7.2-t29-fail-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-g.pdf): Lang entry is present in property list.
Primary-subtag of Lang is empty.

[7.2-t29-fail-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-h.pdf): Lang entry is present in property list.
Primary-subtag of Lang is "portugues".

[7.2-t29-fail-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-i.pdf): Lang entry is present in property list.
Primary-subtag of Lang is digit.

[7.2-t29-fail-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-j.pdf): Lang entry is present in Document Catalog.
Subtag of Lang is "1234abcde".

[7.2-t29-fail-k.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-k.pdf): Lang entry is present in Document Catalog.
Subtag of Lang is "пт".

[7.2-t29-fail-l.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-l.pdf): Lang entry is present in Paragraph.
Subtag of Lang is "1234abcdf".

[7.2-t29-fail-m.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-m.pdf): Lang entry is present in Paragraph.
Subtag of Lang is "ПТ".

[7.2-t29-fail-n.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-n.pdf): Lang entry is present in Document Catalog.
Value of Lang is empty.

[7.2-t29-fail-o.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-o.pdf): Lang entry is present in Paragraph.
Value of lang is empty.

[7.2-t29-fail-p.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-fail-p.pdf): Lang is present in marked content sequence.
Value of lang is empty.

[7.2-t29-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-a.pdf): Lang entry is present in Document Catalog.
Primary-subtag of Lang is "portugue".

[7.2-t29-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-b.pdf): Lang entry is present in Document Catalog.
Primary-subtag of Lang is "p".

[7.2-t29-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-c.pdf): Lang entry is present in Paragraph structure element.
Primary-subtag of Lang is "portugue".

[7.2-t29-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-d.pdf): Lang entry is present in Paragraph structure element.
Primary-subtag of Lang is "p".

[7.2-t29-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-e.pdf): Lang entry is present in property list.
Primary-subtag of Lang is "portugue".

[7.2-t29-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-f.pdf): Lang entry is present in property list.
Primary-subtag of Lang is "p".

[7.2-t29-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-g.pdf): Lang entry is present in Document Catalog.
Subtag of Lang is "PT".

[7.2-t29-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-h.pdf): Lang entry is present in Document Catalog.
Subtag of Lang is "1234abcd".

[7.2-t29-pass-i.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-i.pdf): Lang entry is present in Paragraph.
Subtag of Lang is "1234abcd".

[7.2-t29-pass-j.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t29-pass-j.pdf): Lang entry is present in Paragraph.
Subtag of Lang is "PT".

[7.2-t30-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t30-fail-a.pdf): ActualText is present in marked content sequence.
Lang is not present in marked content sequence.

[7.2-t30-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t30-pass-a.pdf): Lang and ActualText entries are present in marked content sequence.

[7.2-t30-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t30-pass-b.pdf): Lang entry is present in each Paragraph structure element.
ActualText is present in marked content sequence.
Second Paragraph is a parent structure element where ActualText is present.

[7.2-t31-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t31-fail-a.pdf): Alt is present in marked content sequence.
Lang is not present in marked content sequence.

[7.2-t31-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t31-pass-a.pdf): Lang and Alt entries are present in marked content sequence .

[7.2-t31-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t31-pass-b.pdf): Lang entry is not present anywhere instead Paragraph structure elements.
Alt is present in marked content sequence enclosing in Span.
Paragraph is a parent of Span.

[7.2-t32-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t32-fail-a.pdf): E is present in marked content sequence.
Lang is not present in marked content sequence.

[7.2-t32-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t32-pass-a.pdf): Lang and E entries are present in marked content sequence .

[7.2-t32-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t32-pass-b.pdf): Lang entry is not present anywhere instead Paragraph structure  elements.
E is present in marked content sequence enclosing in Span.
Paragraph is a parent of Span.

[7.2-t33-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t33-fail-a.pdf): Lang entry is not present in Document Catalog for determination "dc:title".

[7.2-t33-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t33-pass-a.pdf): "dc:title" is determined through Lang entry in Document Catalog.

[7.2-t33-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t33-pass-b.pdf): Lang entry is not present in Document Catalog.
xml:lang="en-US" is present for dc:title in metadata.

[7.2-t34-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t34-fail-a.pdf): Lang entry is not present in Document Catalog, structure element dictionary and property list.

[7.2-t34-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t34-pass-a.pdf): Lang entry is present in Document Catalog.

[7.2-t34-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t34-pass-b.pdf): Lang entry is present for each structure elements.

[7.2-t34-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t34-pass-c.pdf): Lang entry is present in property list .

[7.2-t34-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t34-pass-d.pdf): Lang entry is present in Document structure element, Document is a parent structure  element.

[7.2-t36-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t36-fail-a.pdf): Span is contained in THead.

[7.2-t37-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t37-fail-a.pdf): Span is contained in TBody.

[7.2-t38-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t38-fail-a.pdf): Span is contained in TFoot.

[7.2-t41-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t41-fail-a.pdf): Attribute RowSpan with value 5 is present in Header 1.

[7.2-t42-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t42-fail-a.pdf): Attribute RowSpan with value 2 is present in empty cell.
Attribute ColSpan with value 2 is present in TH1.

[7.2-t43-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t43-fail-a.pdf): Attribute RowSpan with value 1 is present in empty cell.
Attribute ColSpan with value 3 is present in TH1.

[7.2-t43-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t43-fail-b.pdf): THead contains all Table Header Cells.
TBody contains all Table Data Cells.

[7.2-t43-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.2%20Text/7.2-t43-fail-c.pdf): All Table Header Cells are present in TR.

# 7.3 Graphics

[7.3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.3%20Graphics/7.3-t01-fail-a.pdf): ActualText or Alt entries are not present in Figure structure element.

[7.3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.3%20Graphics/7.3-t01-fail-b.pdf): Alt entry is present in Figure structure element.
Value of Alt is empty.

[7.3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.3%20Graphics/7.3-t01-pass-a.pdf): Alt is present in Figure.

[7.3-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.3%20Graphics/7.3-t01-pass-b.pdf): ActualText is present in Figure.

[7.3-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.3%20Graphics/7.3-t01-pass-c.pdf): ActualText is present in Figure.
Value of ActualText is empty.

# 7.4 Headings

## 7.4.2 Numbered headings

[7.4.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-fail-a.pdf): The first heading level is H2.

[7.4.2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-fail-b.pdf): Heading level 4 follows immediately after Heading level 2 in weakly structured document.

[7.4.2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-pass-a.pdf): The first heading level is H1.

[7.4.2-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-pass-b.pdf): Heading level 1 is repeated more than once.

[7.4.2-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-pass-c.pdf): Heading levels have next sequence: H1-H2-H3-H4-H3-H4-H3-H4-H2-H3 in weakly structured document.

[7.4.2-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.2%20Numbered%20headings/7.4.2-t01-pass-d.pdf): H1 is enclosed in Sect, H2 is enclosed in Sect and H3 is enclosed in Sect.

## 7.4.4 Unnumbered headings

[7.4.4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t01-fail-a.pdf): PDF document is strongly structured.
Sect contains two headings H.

[7.4.4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t01-pass-a.pdf): PDF document is strongly structured.
Document contains two Sect.
Each Sect contains one heading H.

[7.4.4-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t02-fail-a.pdf): PDF document is strongly structured.
First Section contains H.
Second Section contains H1.

[7.4.4-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t02-fail-b.pdf): PDF document is weakly structured.
H and H1 are present in Sect.

[7.4.4-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t02-pass-a.pdf): PDF document is strongly structured.
Document contains two Sections.
Each Sect contains heading H without numbered.

[7.4.4-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t02-pass-b.pdf): PDF document is weakly structured.
Document contains two Heading Level 1.

[7.4.4-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t03-fail-a.pdf): PDF document is strongly structured.
First Section contains H.
Second Section contains H1.

[7.4.4-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.4%20Headings/7.4.4%20Unnumbered%20headings/7.4.4-t03-fail-b.pdf): PDF document is weakly structured.
H and H1 are present in Sect.

# 7.5 Tables

[7.5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-fail-a.pdf): ID and Headers are not present for cell (row = 2, column = 2).
Scope attribute is not defined for the TH cells "15-003" and "Failure Condition".

[7.5-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-fail-b.pdf): Scope, Associated Headers and ID are not present in standard structure types of Table.

[7.5-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-fail-c.pdf): Table has row and column headers but not all TH cells have a Scope attribute.
TD cells do not have an ID.

[7.5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-pass-a.pdf): ID and Header are not present in standard structure types of Table.
Scope attribute is present for all TH cells.

[7.5-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-pass-b.pdf): Scope attribute is not present in TH cells.
ID and Header are present for all corresponding structure elements of Table.

[7.5-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-pass-c.pdf): Scope attribute is not present in TH cells.
(Index) Table Heading has no associated subcells.

[7.5-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-pass-d.pdf): Scope attribute is not present in TH cells.
ID and Header are present for all corresponding structure elements of Table.
Value of ID for Index is empty.
Value of Headers for TH (Row) is empty.

[7.5-t01-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t01-pass-e.pdf): Scope attribute is not present in TH cells.
Table Heading (Row).
• Headers attribute is associated with ID that is not present

[7.5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.5%20Tables/7.5-t02-fail-a.pdf): ID is not present for cell (row = 2, column = 2).
Scope attribute is not defined for the TH cells "15-003" and "Failure Condition".
TD "a cell" references to an undefined Header "12345".

# 7.7 Mathematical expressions

[7.7-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.7%20Mathematical%20expressions/7.7-t01-fail-a.pdf): Alt or Actual entries are not present in Formula.

[7.7-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.7%20Mathematical%20expressions/7.7-t01-fail-b.pdf): Alt entry is present in Formula.
Value of Alt is empty.

[7.7-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.7%20Mathematical%20expressions/7.7-t01-pass-a.pdf): Alt entry is present in Formula.

[7.7-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.7%20Mathematical%20expressions/7.7-t01-pass-b.pdf): ActualText entry is present in Formula.

[7.7-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.7%20Mathematical%20expressions/7.7-t01-pass-c.pdf): ActualText entry is present in Formula.
Value of ActualText is empty.

# 7.9 Notes and references

[7.9-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.9%20Notes%20and%20references/7.9-t01-fail-a.pdf): ID entry is not present in Note structure element.

[7.9-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.9%20Notes%20and%20references/7.9-t01-fail-b.pdf): ID entry is present in Note structure element.
Value of ID is empty.

[7.9-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.9%20Notes%20and%20references/7.9-t01-pass-a.pdf): ID entry is present in Note structure element.

[7.9-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.9%20Notes%20and%20references/7.9-t02-fail-a.pdf): Both Note structure elements are contain the same ID.

[7.9-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.9%20Notes%20and%20references/7.9-t02-pass-a.pdf): ID entry is unique for each Note structure element.

# 7.10 Optional content

[7.10-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.10%20Optional%20content/7.10-t01-fail-a.pdf): Name entry is present in D dictionary and it is empty string.

[7.10-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.10%20Optional%20content/7.10-t01-fail-b.pdf): Name entry is not present in D dictionary.

[7.10-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.10%20Optional%20content/7.10-t01-pass-a.pdf): Name entry is present in D dictionary and it is not empty string.

[7.10-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.10%20Optional%20content/7.10-t02-fail-a.pdf): The AS key appears in an Optional Content Configuration Dictionary.

[7.10-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.10%20Optional%20content/7.10-t02-pass-a.pdf): The AS key doesn't appear in an Optional Content Configuration Dictionary.

# 7.11 Embedded files

[7.11-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.11%20Embedded%20files/7.11-t01-fail-a.pdf): F entry is not present in Embedded files dictionary.

[7.11-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.11%20Embedded%20files/7.11-t01-fail-b.pdf): UF entry is not present in Embedded files dictionary.

[7.11-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.11%20Embedded%20files/7.11-t01-pass-a.pdf): UF and F entries are present in Embedded files dictionary.

# 7.15 XFA

[7.15-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.15%20XFA/7.15-t01-fail-a.pdf): File contains the dynamicRender element with value “required”.
\<dynamicRender \>required\</dynamicRender\> is present.

# 7.16 Security

[7.16-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.16%20Security/7.16-t01-fail-a.pdf): 10th bit is not present.
Password is "password".

[7.16-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.16%20Security/7.16-t01-pass-a.pdf): 10th bit is present.

# 7.18 Annotations

## 7.18.1 General

[7.18.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t01-fail-a.pdf): Highlight annotation is not included in Annot structure element.

[7.18.1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t01-pass-a.pdf): Link annotation is present in Link structure element instead Annot.

[7.18.1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t01-pass-b.pdf): Widget annotation is present in Form structure element instead Annot.

[7.18.1-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t01-pass-c.pdf): Annotation of the subtype "FREETEXT" (in upper case) is not standard.
FREETEXT annot is present in Annot tag.

[7.18.1-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-fail-a.pdf): Annotation of subtype Highlight is present in Annot tag.
Contents key is not present in OBJR.
Alt entry is not present in Annot structure element.

[7.18.1-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-fail-b.pdf): Annotation of subtype Highlight is present in Annot tag.
Contents key is not present in OBJR.
Alt entry is present in Annot structure element.
Value of Alt is empty.

[7.18.1-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-fail-c.pdf): Annotation of subtype Highlight is present in Annot tag.
Alt entry is not present in Annot structure element.
Contents key is present in OBJR.
Value of Contents is empty.

[7.18.1-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-a.pdf): Annotation of subtype Highlight is present in Annot tag.
Contents key is not present in OBJR.
Alt entry is present in Annot structure element.

[7.18.1-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-b.pdf): Annotation of subtype Highlight is present in Annot tag.
Alt entry is not present in Annot structure element.
Contents key is present in OBJR.

[7.18.1-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-c.pdf): Annotation of subtype Highlight is present in Annot tag.
Contents key is not present in Annot dictionary.
Alt entry is not present in Annot structure element.
Hidden flag is set.

[7.18.1-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-d.pdf): Annotation of subtype Highlight is present in Annot tag.
Contents key is not present in Annot dictionary.
Alt entry is not present in Annot structure element.
Rectangle of Annot is outside from Page.

[7.18.1-t02-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-e.pdf): Annotation of the subtype "FREETEXT" (in upper case) is not standard.
FREETEXT annot is present in Annot tag.
Alt key is present instead Contents.

[7.18.1-t02-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-f.pdf): Annotation of the subtype "FREETEXT" (in upper case) is not standard.
FREETEXT annot is present in Annot tag.
Contents key is present instead Alt.

[7.18.1-t02-pass-g.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-g.pdf): Annotation of the subtype "FREETEXT" (in upper case) is not standard.
FREETEXT annot is present in Annot tag.
Alt key is not present instead Contents.
Contents key is not present instead Contents.
Hidden flag is set.

[7.18.1-t02-pass-h.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t02-pass-h.pdf): Annotation of the subtype "FREETEXT" (in upper case) is not standard.
FREETEXT annot is present in Annot tag.
Alt key is not present instead Contents.
Contents key is not present instead Contents.
Rectangle of Annot is outside from Page.

[7.18.1-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-fail-a.pdf): Hidden flag for form field is not set.
Rectangle of CropBox is not outside.
TU key is not present.
Alt key is not present.

[7.18.1-t03-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-fail-b.pdf): Hidden flag for form field is not set.
Rectangle of CropBox is not outside.
Alt key is not present.
TU key is present.
Value in TU is empty string.

[7.18.1-t03-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-fail-c.pdf): Hidden flag for form field is not set.
Rectangle of CropBox is not outside.
Alt key is present.
Value of Alt key is empty.

[7.18.1-t03-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-fail-d.pdf): TU key is not present in Fields entry.
Kids array is present in Fields entry.
Kids key have 2 widget annotation.
TU key is present in both widget annotations.

[7.18.1-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-a.pdf): Hidden flag for form field is not set.
Rectangle of CropBox is not outside.
TU key is present.

[7.18.1-t03-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-b.pdf): Hidden flag for form field is not set.
Rectangle of CropBox is not outside.
Alt key is present.

[7.18.1-t03-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-c.pdf): Rectangle of CropBox is not outside.
TU key is not present.
Alt key is not present.
Hidden flag is set.

[7.18.1-t03-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-d.pdf): Hidden flag is set.
TU key is not present.
Alt key is not present.
Rectangle of CropBox is outside.

[7.18.1-t03-pass-e.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-e.pdf): TU key is present in Fields entry.

[7.18.1-t03-pass-f.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.1%20General/7.18.1-t03-pass-f.pdf): For Widget annotations there is a value of the TU entry.

## 7.18.2 Annotation types

[7.18.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.2%20Annotation%20types/7.18.2-t01-fail-a.pdf): Subtype entry is present.
Value of Subtype entry is TrapNet.

## 7.18.3 Tab order

[7-18.3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.3%20Tab%20order/7-18.3-t01-pass-a.pdf): Page1 dictionary contains Tabs entry with value = "S".
Page2 dictionary contains Tabs entry with value = "S".

[7.18.3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.3%20Tab%20order/7.18.3-t01-fail-a.pdf): Page1 dictionary is not contain Tabs entry.
Page2 dictionary is not contain Tabs entry.

[7.18.3-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.3%20Tab%20order/7.18.3-t01-fail-b.pdf): Page1 dictionary contains Tabs entry with value = "C".
Page2 dictionary contains Tabs entry with value = "R".

## 7.18.4 Forms

[7.18.4-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.4%20Forms/7.18.4-t01-fail-a.pdf): Widget annotation is nested within Document.

[7.18.4-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.4%20Forms/7.18.4-t01-pass-a.pdf): Widget annot is nested within Form.

## 7.18.5 Links

[7.18.5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t01-fail-a.pdf): Link annotation is nested within a Paragraph tag.

[7.18.5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t01-pass-a.pdf): Link annotation is nested within a Link tag.

[7.18.5-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t01-pass-b.pdf): Link annotation is nested within the non-standard structure tag 'Link1' which is role mapped to the standard tag 'Link'.

[7.18.5-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t02-fail-a.pdf): Contents key is not present in Link annotation.

[7.18.5-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t02-fail-b.pdf): Contents key is present in Link annotation.
Value of Contents is empty.

[7.18.5-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.5%20Links/7.18.5-t02-pass-a.pdf): Contents key is present in Link annotation.

## 7.18.6 Media

### 7.18.6.2 Media clip data

[7.18.6.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.6%20Media/7.18.6.2%20Media%20clip%20data/7.18.6.2-t01-fail-a.pdf): Alt array is present.
CT entry is not present.

[7.18.6.2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.6%20Media/7.18.6.2%20Media%20clip%20data/7.18.6.2-t01-pass-a.pdf): Alt array is present.
CT entry is present.
Value of CT is empty.

[7.18.6.2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.6%20Media/7.18.6.2%20Media%20clip%20data/7.18.6.2-t02-fail-a.pdf): CT entry is present.
Alt array is not present.

[7.18.6.2-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.6%20Media/7.18.6.2%20Media%20clip%20data/7.18.6.2-t02-fail-b.pdf): CT entry is present.
Alt array is present.
Value of Alt is empty.

[7.18.6.2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.6%20Media/7.18.6.2%20Media%20clip%20data/7.18.6.2-t02-pass-a.pdf): CT entry is present.
Alt array is present.

## 7.18.7 File Attachments

[7.18.7-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.7%20File%20Attachments/7.18.7-t01-fail-a.pdf): F entry is not present.

[7.18.7-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.7%20File%20Attachments/7.18.7-t01-fail-b.pdf): UF entry is not present.

[7.18.7-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.7%20File%20Attachments/7.18.7-t01-fail-c.pdf): F and UF entries are present.
Value of F entry is empty string.

[7.18.7-t01-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.7%20File%20Attachments/7.18.7-t01-fail-d.pdf): F and UF entries are present.
Value of UF entry is empty string.

[7.18.7-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.7%20File%20Attachments/7.18.7-t01-pass-a.pdf): F and UF entries are present.

## 7.18.8 PrinterMark

[7.18.8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.18%20Annotations/7.18.8%20PrinterMark/7.18.8-t01-fail-a.pdf): Annot is present in structure tree root.
Subtype of annotation is PrinterMark.

# 7.20 XObjects

[7.20-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.20%20XObjects/7.20-t01-fail-a.pdf): Ref key is present in XObject dictionary.

[7.20-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.20%20XObjects/7.20-t01-pass-a.pdf): Ref key is not present in XObject dictionary.

[7.20-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.20%20XObjects/7.20-t02-fail-a.pdf): Form XObjects contains MCID and it is referenced three times.

[7.20-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.20%20XObjects/7.20-t02-pass-a.pdf): Form XObjects contains MCID and it is referenced one time.

# 7.21 Fonts

## 7.21.3 Composite fonts

### 7.21.3.1 General

[7.21.3.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-fail-a.pdf): Registry values in Encoding and DescendantFonts dictionaries are not the same.

[7.21.3.1-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-fail-b.pdf): Ordering values in Encoding and DescendantFonts dictionaries are not the same.

[7.21.3.1-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-fail-c.pdf): Supplement value in DescendantFonts more than value in Encoding.

[7.21.3.1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-pass-a.pdf): Registry values in Encoding and DescendantFonts dictionaries are the same.

[7.21.3.1-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-pass-b.pdf): Ordering values in Encoding and DescendantFonts dictionaries are the same.

[7.21.3.1-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-pass-c.pdf): Supplement value in Encoding and DescendantFonts dictionaries are the same.

[7.21.3.1-t01-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.1%20General/7.21.3.1-t01-pass-d.pdf): Supplement value in DescendantFonts dictionary less than in Encoding dictionary.

### 7.21.3.2 CIDFonts

[7.21.3.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.2%20CIDFonts/7.21.3.2-t01-fail-a.pdf): CIDToGIDMap is name.
Value of CIDToGIDMap is NoIdentity.

[7.21.3.2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.2%20CIDFonts/7.21.3.2-t01-fail-b.pdf): CIDToGIDMap entry is not present.

[7.21.3.2-t01-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.2%20CIDFonts/7.21.3.2-t01-fail-c.pdf): CIDToGIDMap entry is present.
Value of CIDToGIDMap is empty.

[7.21.3.2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.2%20CIDFonts/7.21.3.2-t01-pass-a.pdf): CIDToGIDMap with value "Identity" is present.

### 7.21.3.3 CMaps

[7.21.3.3-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t01-fail-a.pdf): Encoding contains "Adobe-Korea1-2" that is not present in Table 118 of ISO 32000-1.

[7.21.3.3-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t01-pass-a.pdf): Encoding contains "Identity-H" that is present in Table 118 of ISO 32000-1.

[7.21.3.3-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t02-fail-a.pdf): WMode in Encoding is 1.
WMode in CMap stream is 0.

[7.21.3.3-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t02-fail-b.pdf): WMode in Encoding is 0.
WMode in CMap stream is 1.

[7.21.3.3-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t02-pass-a.pdf): WMode in Encoding is 0.
WMode in CMap stream is 0.

[7.21.3.3-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t03-fail-a.pdf): UseCMap contains "Adobe-Korea1-2" that is not present in Table 118 of ISO 32000-1.

[7.21.3.3-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.3%20Composite%20fonts/7.21.3.3%20CMaps/7.21.3.3-t03-pass-a.pdf): UseCMap contains "H" that is present in Table 118 of ISO 32000-1.

## 7.21.4 Embedding

### 7.21.4.1 General

[7.21.4.1-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.1%20General/7.21.4.1-t01-fail-a.pdf): Font is not embedded.

[7.21.4.1-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.1%20General/7.21.4.1-t01-pass-a.pdf): Font is embedded.

### 7.21.4.2 Subset embedding

[7.21.4.2-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.2%20Subset%20embedding/7.21.4.2-t01-fail-a.pdf): "a" character is not present in CharSet string.

[7.21.4.2-t01-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.2%20Subset%20embedding/7.21.4.2-t01-fail-b.pdf): "d" charachter is present in CharSet string.

[7.21.4.2-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.2%20Subset%20embedding/7.21.4.2-t01-pass-a.pdf): Characters in CharSet string are complete.

[7.21.4.2-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.2%20Subset%20embedding/7.21.4.2-t02-fail-a.pdf): Embedded CID font contains a CIDSet stream that does not list all character names of all glyphs present in the font program.

[7.21.4.2-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.4%20Embedding/7.21.4.2%20Subset%20embedding/7.21.4.2-t02-pass-a.pdf): Embedded CID font contains a CIDSet stream that lists all character names of all glyphs present in the font program.

## 7.21.5 Font metrics

[7.21.5-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.5%20Font%20metrics/7.21.5-t01-fail-a.pdf): First value in Width array is 192.

[7.21.5-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.5%20Font%20metrics/7.21.5-t01-pass-a.pdf): First value in Width array is 250.

## 7.21.6 Character encodings

[7.21.6-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-fail-a.pdf): BaseEncoding with value "Identity" is present in Encoding Dictionary.

[7.21.6-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-fail-b.pdf): BaseEncoding entry is not present in Encoding Dictionary.

[7.21.6-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-fail-c.pdf): Encoding entry is not present in Font Dictionary.

[7.21.6-t02-fail-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-fail-d.pdf): Differences array contains "gravee" glyph that not present in Adobe Glyph List.

[7.21.6-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-pass-a.pdf): BaseEncoding with value "WinAnsiEncoding" is present in Encoding Dictionary.

[7.21.6-t02-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-pass-b.pdf): BaseEncoding with value WinAnsiEncoding is present in Encoding Dictionary.

[7.21.6-t02-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-pass-c.pdf): Encoding with value WinAnsiEncoding is present in Font Dictionary.

[7.21.6-t02-pass-d.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t02-pass-d.pdf): Differences array contains "grave" glyph that present in Adobe Glyph List.

[7.21.6-t03-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t03-fail-a.pdf): Encoding entry is present in Font Dictionary for Symbolic TrueType font.

[7.21.6-t03-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.6%20Character%20encodings/7.21.6-t03-pass-a.pdf): Encoding entry is not present in Font Dictionary for Symbolic TrueType font.

## 7.21.7 Unicode character maps

[7.21.7-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t01-fail-a.pdf): A font dictionary does not contain the ToUnicode entry and none of the following is true:
• the font uses MacRomanEncoding, MacExpertEncoding or WinAnsiEncoding,
• the font is a Type 1 or Type 3 font and the glyph names of the glyphs referenced are all contained in the Adobe Glyph List or the set of named characters in the Symbol font, as defined in ISO 32000-1:2008, Annex D,
• the font is a Type 0 font, and its descendant CIDFont uses Adobe-GB1, Adobe-CNS1, Adobe-Japan1 or Adobe-Korea1 character collections
• the font is a non-symbolic TrueType font

[7.21.7-t01-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t01-pass-a.pdf): A Type0 font uses the Adobe-Japan1 character collection and does not contain the ToUnicode entry.

[7.21.7-t01-pass-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t01-pass-b.pdf): A Font uses the predefined encoding MacRomanEncoding and does not contain the ToUnicode entry.

[7.21.7-t01-pass-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t01-pass-c.pdf): non-symbolic TrueType font is present so ToUnicode entry is not required.

[7.21.7-t02-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t02-fail-a.pdf): Unicode value in ToUnicode CMap is \<0000\>.

[7.21.7-t02-fail-b.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t02-fail-b.pdf): Unicode value in ToUnicode CMap is \<fffe\>.

[7.21.7-t02-fail-c.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t02-fail-c.pdf): Unicode value in ToUnicode CMap is \<feff\>.

[7.21.7-t02-pass-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.7%20Unicode%20character%20maps/7.21.7-t02-pass-a.pdf): Unicode value in ToUnicode CMap is \<0075\>.
Unicode values: \<0000\>, \<fffe\>, \<feff\> are not present.

## 7.21.8 Use of .notdef glyph

[7.21.8-t01-fail-a.pdf](https://raw.githubusercontent.com/veraPDF/veraPDF-corpus/staging/PDF_UA-1/7.21%20Fonts/7.21.8%20Use%20of%20.notdef%20glyph/7.21.8-t01-fail-a.pdf): One or more characters used in text showing operators reference the .notdef glyph.

