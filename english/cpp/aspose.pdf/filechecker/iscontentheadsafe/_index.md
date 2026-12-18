---
title: Aspose::Pdf::FileChecker::IsContentHeadSafe method
linktitle: IsContentHeadSafe
second_title: Aspose.PDF for C++ API Reference
description: 'Aspose::Pdf::FileChecker::IsContentHeadSafe method. Checks the beginning of a forward-only stream (for example, a decoding stream) for dangerous content. Reads at most ContentCheckLimit bytes and does not use Length or Position, which such streams do not support in C++.'
type: docs
weight: 100
url: /cpp/aspose.pdf/filechecker/iscontentheadsafe/
---
## FileChecker::IsContentHeadSafe method


Checks the beginning of a forward-only stream (for example, a decoding stream) for dangerous content. Reads at most [ContentCheckLimit](../) bytes and does not use Length or Position, which such streams do not support.

```cpp
static bool Aspose::Pdf::FileChecker::IsContentHeadSafe(const System::SharedPtr<System::IO::Stream> &stream)
```


| Parameter | Type | Description |
| --- | --- | --- |
| stream | const System::SharedPtr\<System::IO::Stream\>\& | The content stream. |

### ReturnValue

**True** if check passed.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [FileChecker](../)
* Namespace [Aspose::Pdf](../../)
* Library [Aspose.PDF for C++](../../../)
