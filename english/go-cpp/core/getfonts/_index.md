---
title: "GetFonts"
second_title: Aspose.PDF for Go via C++
description: "Return list fonts' names from a PDF-document."
type: docs
url: /go-cpp/core/getfonts/
---

_Return list fonts' names from a PDF-document._

```go
func (document *Document) GetFonts() ([]PdfFont, error)
```

**Parameters**: 

**Return**: 
  * **[]PdfFont** - slice of PdfFont structs, deserialized from a JSON string:
```go
// PdfFont contains information about a font in PDF-document.
type PdfFont struct {
	BaseFont        string `json:"base_font"`         // BaseFont value of PDF font object (PostScript name)
	DecodedFontName string `json:"decoded_font_name"` // decoded font name in a readable form
	FontName        string `json:"font_name"`         // font name of the Font object
	IsAccessible    bool   `json:"is_accessible"`     // indicates whether the font is installed in the system
	IsEmbedded      bool   `json:"is_embedded"`       // indicates whether the font is embedded
	IsSubset        bool   `json:"is_subset"`         // indicates whether the font is a subset
}
```
  * **error** - contains an error or nil if absent


**Example**:
```go
package main

import (
	"fmt"
	"github.com/aspose-pdf/aspose-pdf-go-cpp"
	"log"
)

func main() {
	// Open(filename string) opens a PDF-document with filename
	pdf, err := asposepdf.Open("sample.pdf")
	if err != nil {
		log.Fatal(err)
	}
	// Close() releases allocated resources for PDF-document
	defer pdf.Close()

	// GetFonts() returns list fonts' names from a PDF-document
	fonts, err := pdf.GetFonts()
	if err != nil {
		log.Fatal(err)
	}

	// Print font information
	for i, f := range fonts {
		fmt.Printf("Font #%d:\n", i+1)
		fmt.Printf("  Font Name:         %s\n", f.FontName)
		fmt.Printf("  Base Font:         %s\n", f.BaseFont)
		fmt.Printf("  Decoded Font Name: %s\n", f.DecodedFontName)
		fmt.Printf("  Is Embedded:       %t\n", f.IsEmbedded)
		fmt.Printf("  Is Subset:         %t\n", f.IsSubset)
		fmt.Printf("  Is Accessible:     %t\n", f.IsAccessible)
	}
}
```
