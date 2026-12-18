---
title: System::Threading::CountdownEvent class
linktitle: CountdownEvent
second_title: Aspose.PDF for C++ API Reference
description: 'System::Threading::CountdownEvent class. Blocks waiters until its count reaches zero. Objects of this class should only be allocated using System::MakeObject() in C++.'
type: docs
weight: 600
url: /cpp/system.threading/countdownevent/
---
## CountdownEvent class


Blocks waiters until its count reaches zero. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [AddCount](./addcount/)() | Increments the count; not allowed while count is zero. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Current count. |
| [get_InitialCount](./get_initialcount/)() const | Initial count supplied at construction. |
| [get_IsSet](./get_isset/)() const | True if count is zero. |
| [Reset](./reset/)() | Resets the count to initialCount. Not allowed while waiters exist. |
| [Signal](./signal/)() | Decrements the count; sets the internal event when it hits 0. Throws System::InvalidOperationException if already zero. |
| [SignalAndCheck](./signalandcheck/)() | Signals and, if count becomes zero, returns true. |
| [Wait](./wait/)(int) | Blocks until count reaches zero or timeout expires. |
| [Wait](./wait/)() | Blocks indefinitely until count reaches zero. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.PDF for C++](../../)
