---
title: "get_fonts"
second_title: Aspose.PDF for Rust via C++
description: "Return list fonts' names from a PDF-document."
type: docs
url: /rust-cpp/core/get_fonts/
---

_Return list fonts' names from a PDF-document._

```rust
pub fn get_fonts(&self) -> Result<Vec<PdfFont>, PdfError>
```

**Arguments**

**Returns**
  * **Vec\<PdfFont\>** - if the operation succeeds
  * **Err(PdfError)** - if the operation fails

**Example**

```rust
use asposepdf::Document;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Open a PDF-document with filename
    let pdf = Document::open("sample.pdf")?;

    // Return list fonts' names from a PDF-document
    let fonts = pdf.get_fonts()?;

    // Print font information
    for (i, f) in fonts.iter().enumerate() {
        println!("Font #{}:", i + 1);
        println!("  Font Name:         {}", f.font_name);
        println!("  Base Font:         {}", f.base_font);
        println!("  Decoded Font Name: {}", f.decoded_font_name);
        println!("  Is Embedded:       {}", f.is_embedded);
        println!("  Is Subset:         {}", f.is_subset);
        println!("  Is Accessible:     {}", f.is_accessible);
    }

    Ok(())
}

```