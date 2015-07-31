Algorithmic rules
=================

Iterate decomposition rule:
```
iterate (I + J) M -> iterate I M o iterate J M
```

Reorder commutativity rule:
```
map M o reorder -> reorder o Map M
reorder o map M -> map M o reorder
```

Split-join rule:
```
map M -> join o map(map M) o split I
```

Reduce rules:
```
reduce M N -> reduce M N o reducePart M N J

reducePart M N 1       -> reduce M N
reducePart M N J       -> reducePart M N J o reorder
reducePart M N J       -> iterate K (reducePart M N)
reducePart M N (J x K) -> join o map(reducePart M N J) o split (I x J)
```

Cancellation rules:
```
join o split I -> id
split I o join -> id

joinVec o splitVec I -> id
splitVec I o joinVec -> id
```

Fusion rules:
```
map M o map N -> map (M o N)
reduceSeq M N o mapSeq P -> reduceSeq( \ (acc, x) . M (acc, P x) ) N
```

OpenCL-specific rules
=====================

Map rules:
```
map M -> mapWorkgroup M | mapLocal M | mapGlobal M | mapSeq M
```

Reduce rule:
```
reduce M N -> reduceSeq M N
```

Stride access or normal access rules:
```
reorder -> reorderStride I | id
```

Local/Global memory rules:
```
mapLocal M -> toGlobal( mapLocal M )
mapLocal M -> toLocal( mapLocal M )
```

Vectorization rule:
```
map M -> joinVec o map(mapVec M) o splitVec I
```

For all formal details of these rules see http://homepages.inf.ed.ac.uk/msteuwer/papers/icfp2015.pdf