---
title: System::Collections::Generic::IEnumerable::LINQ_Sum method
linktitle: LINQ_Sum
second_title: Aspose.PDF for C++ API Reference
description: 'System::Collections::Generic::IEnumerable::LINQ_Sum method. Computes the sum of all elelments in the sequence in C++.'
type: docs
weight: 3400
url: /cpp/system.collections.generic/ienumerable/linq_sum/
---
## IEnumerable::LINQ_Sum() method


Computes the sum of all elelments in the sequence.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Sum()
```


### ReturnValue

The sum of the all values.

## See Also

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.PDF for C++](../../../)
## IEnumerable::LINQ_Sum(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<Source, ResultType> &selector)
```

## See Also

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.PDF for C++](../../../)
## IEnumerable::LINQ_Sum(const Func\<T, ResultType\>\&) method


Computes the sum of all elelments in the sequence.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Sum(const Func<T, ResultType> &selector)
```


| Parameter | Description |
| --- | --- |
| ResultType | The type of the value returned by selector. |

| Parameter | Type | Description |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | A transform function to apply to each element. |

### ReturnValue

The sum of the all values.

## See Also

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.PDF for C++](../../../)
