---
title: System::Diagnostics::TraceListenerCollection class
linktitle: TraceListenerCollection
second_title: Aspose.PDF for C++ API Reference
description: 'System::Diagnostics::TraceListenerCollection class. Provides a list of TraceListener objects. Objects of this class should only be allocated using System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++.'
type: docs
weight: 900
url: /cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Provides a list of [TraceListener](../tracelistener/) objects. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Methods

| Method | Description |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Adds listener to the end of the list. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Adds array of listeners to the end of the list. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Adds contents of another listener collection to the end of the list. |
| [AddRange](./addrange/)(IEnumerablePtr) | RTTI data. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Sets listener at specified position. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Inserts listener at specified position. |
| [TraceListenerCollection](./tracelistenercollection/)() | Constructs empty collection. |
## See Also

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.PDF for C++](../../)
