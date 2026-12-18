---
title: System::Threading::ManualResetEventSlim class
linktitle: ManualResetEventSlim
second_title: Aspose.PDF for C++ API Reference
description: 'System::Threading::ManualResetEventSlim class. A lightweight manual-reset event that spins briefly before falling back to kernel waiting. Objects of this class should only be allocated using System::MakeObject(). Never create instances on stack or via operator new in C++.'
type: docs
weight: 1000
url: /cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


A lightweight manual-reset event that spins briefly before falling back to kernel waiting. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/). Never create instances on stack or via operator new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [get_IsSet](./get_isset/)() const | True if currently signalled. |
| [get_SpinCount](./get_spincount/)() const | Spin count used before falling back to kernel wait. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Default constructor: initially not signalled, default spin count. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Resets the state to non-signalled. |
| [Set](./set/)() | Sets the state to signalled and releases all waiters. |
| [Wait](./wait/)(int) | Blocks until signalled or timeout expires. |
| [Wait](./wait/)() | Blocks indefinitely until signalled. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.PDF for C++](../../)
