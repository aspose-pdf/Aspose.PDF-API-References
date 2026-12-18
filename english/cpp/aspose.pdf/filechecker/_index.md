---
title: Aspose::Pdf::FileChecker class
linktitle: FileChecker
second_title: Aspose.PDF for C++ API Reference
description: 'Aspose::Pdf::FileChecker class. Represents a class for checking file security in C++.'
type: docs
weight: 5200
url: /cpp/aspose.pdf/filechecker/
---
## FileChecker class


Represents a class for checking file security.

```cpp
class FileChecker
```

## Methods

| Method | Description |
| --- | --- |
| [FileChecker](./filechecker/)() |  |
| static [IsContentHeadSafe](./iscontentheadsafe/)(const System::SharedPtr\<System::IO::Stream\>\&) | Checks the beginning of a forward-only stream (for example, a decoding stream) for dangerous content. Reads at most [ContentCheckLimit](../) bytes and does not use Length or Position, which such streams do not support. |
| static [IsContentSafe](./iscontentsafe/)(const System::SharedPtr\<System::IO::Stream\>\&) | Checks the content of files to identify dangerous content. By checking the content, we do not allow adding dangerous content from a text file via stream. |
| static [IsFileExtensionSafe](./isfileextensionsafe/)(const System::String\&) | Checks file extensions. |
## See Also

* Namespace [Aspose::Pdf](../)
* Library [Aspose.PDF for C++](../../)
