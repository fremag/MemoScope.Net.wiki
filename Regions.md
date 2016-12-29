This module displays information about memory regions.
To be really honest, I'm not sure of what to do with this: it's available in [ClrMd](https://github.com/Microsoft/clrmd) so I made a module to display it...

[[/img/MemoScope_Regions.gif]]

| Start    | Size       | Type                    | Heap Number | Module |
|----------|------------|-------------------------|-------------|--------|
| 25C1000  | 1,642,496  | GCSegment               | 0           |        |
| 2752000  | 15,130,624 | ReservedGCSegment       | 0           |        |
| 35C1000  | 335,872    | GCSegment               | 0           |        |
| 3613000  | 16,437,248 | ReservedGCSegment       | 0           |        |
| C511000  | 64,004,096 | GCSegment               | 0           |        |
| 1021B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 15A81000 | 64,004,096 | GCSegment               | 0           |        |
| 1978B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 1F561000 | 64,004,096 | GCSegment               | 0           |        |
| 2326B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 28561000 | 64,004,096 | GCSegment               | 0           |        |
| 2C26B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 10511000 | 64,004,096 | GCSegment               | 0           |        |
| 1421B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 32B21000 | 64,004,096 | GCSegment               | 0           |        |
| 3682B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 3BB21000 | 64,004,096 | GCSegment               | 0           |        |
| 3F82B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 44B21000 | 64,004,096 | GCSegment               | 0           |        |
| 4882B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 4DB21000 | 64,004,096 | GCSegment               | 0           |        |
| 5182B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 616C1000 | 64,004,096 | GCSegment               | 0           |        |
| 653CB000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 656C1000 | 64,004,096 | GCSegment               | 0           |        |
| 693CB000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 19A81000 | 64,004,096 | GCSegment               | 0           |        |
| 1D78B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 2C561000 | 64,004,096 | GCSegment               | 0           |        |
| 3026B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 3FB21000 | 64,004,096 | GCSegment               | 0           |        |
| 4382B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 5C6C1000 | 64,004,096 | GCSegment               | 0           |        |
| 603CB000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 23561000 | 64,004,096 | GCSegment               | 0           |        |
| 2726B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 77AD1000 | 64,004,096 | GCSegment               | 0           |        |
| 7B7DB000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 48B21000 | 64,004,096 | GCSegment               | 0           |        |
| 4C82B000 | 3,100,672  | ReservedGCSegment       | 0           |        |
| 36B21000 | 80,003,072 | GCSegment               | 0           |        |
| 3B76D000 | 3,878,912  | ReservedGCSegment       | 0           |        |
| 7031000  | 64,004,096 | GCSegment               | 0           |        |
| AD3B000  | 3,100,672  | ReservedGCSegment       | 0           |        |
| A0000    | 8,192      | HandleTableChunk        | -1          |        |
| F0000    | 12,288     | LowFrequencyLoaderHeap  | -1          |        |
| F4000    | 36,864     | HighFrequencyLoaderHeap | -1          |        |
| FD000    | 12,288     | StubHeap                | -1          |        |
| 1A0000   | 8,192      | IndcellHeap             | -1          |        |
| 1A5000   | 8,192      | LookupHeap              | -1          |        |
| 1AB000   | 20,480     | ResolveHeap             | -1          |        |
| 1A7000   | 16,384     | DispatchHeap            | -1          |        |
| 1A2000   | 12,288     | CacheEntryHeap          | -1          |        |
| F0000    | 12,288     | LowFrequencyLoaderHeap  | -1          |        |
| F4000    | 36,864     | HighFrequencyLoaderHeap | -1          |        |
| FD000    | 12,288     | StubHeap                | -1          |        |
| 1A0000   | 8,192      | IndcellHeap             | -1          |        |
| 1A5000   | 8,192      | LookupHeap              | -1          |        |
| 1AB000   | 20,480     | ResolveHeap             | -1          |        |
| 1A7000   | 16,384     | DispatchHeap            | -1          |        |
| 1A2000   | 12,288     | CacheEntryHeap          | -1          |        |
| 100000   | 12,288     | LowFrequencyLoaderHeap  | -1          |        |
| 4F0000   | 65,536     | LowFrequencyLoaderHeap  | -1          |        |
| 103000   | 40,960     | HighFrequencyLoaderHeap | -1          |        |
| 5A0000   | 65,536     | HighFrequencyLoaderHeap | -1          |        |
| 10D000   | 12,288     | StubHeap                | -1          |        |
| 110000   | 8,192      | IndcellHeap             | -1          |        |
| 116000   | 4,096      | LookupHeap              | -1          |        |
| 11A000   | 24,576     | ResolveHeap             | -1          |        |
| 117000   | 12,288     | DispatchHeap            | -1          |        |
| 112000   | 16,384     | CacheEntryHeap          | -1          |        |