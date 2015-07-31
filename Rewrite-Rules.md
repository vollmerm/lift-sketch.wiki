Algorithmic rules
=================

```idris
iterate (I + J) M -> iterate I M o iterate J M
```

```idris
map M o reorder -> reorder o Map M
reorder o map M -> map M o reorder
```

```idris
map M -> join o map(map M) o split I
```

```idris
reduce M N -> reduce M N o reducePart M N J

reducePart M N 1 -> reduce M N
reducePart M N J -> reducePart M N J o reorder
reducePart M N J -> iterate K (reducePart M N)
reducePart M N (J x K) -> join o map(reducePart M N J) o split (I x J)
```

