---
title: System::Threading::Barrier class
linktitle: Barrier
second_title: Aspose.PDF for C++ API Reference
description: 'System::Threading::Barrier class. Enables multiple threads to synchronize at a phase boundary. Objects of this class should only be allocated using System::MakeObject() in C++.'
type: docs
weight: 200
url: /cpp/system.threading/barrier/
---
## Barrier class


Enables multiple threads to synchronize at a phase boundary. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Number of the current phase (starts at 0; .NET uses a 64-bit value). |
| [get_ParticipantCount](./get_participantcount/)() const | Number of participants required per phase. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Participants that have not yet arrived in the current phase. |
| [SignalAndWait](./signalandwait/)() | Signals arrival and blocks until all participants arrive. |
| [SignalAndWait](./signalandwait/)(int) | Signals arrival and blocks until all arrive or the timeout elapses. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.PDF for C++](../../)
