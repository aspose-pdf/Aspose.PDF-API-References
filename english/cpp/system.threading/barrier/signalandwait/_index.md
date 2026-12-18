---
title: System::Threading::Barrier::SignalAndWait method
linktitle: SignalAndWait
second_title: Aspose.PDF for C++ API Reference
description: 'System::Threading::Barrier::SignalAndWait method. Signals arrival and blocks until all participants arrive in C++.'
type: docs
weight: 500
url: /cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Signals arrival and blocks until all participants arrive.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## See Also

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.PDF for C++](../../../)
## Barrier::SignalAndWait(int) method


Signals arrival and blocks until all arrive or the timeout elapses.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Parameter | Type | Description |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) in ms, or -1 to wait forever. |

### ReturnValue

True if the phase completed, false on timeout. On timeout the caller's arrival is rolled back.

## See Also

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.PDF for C++](../../../)
