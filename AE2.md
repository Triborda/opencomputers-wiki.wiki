# AE2 with OC

OC has support for AE2 ME systems in the base mod. ME systems may be accessed when a block from the ME system is placed next to
an adapter connected to the computer. Certain functions require a specific block to be connected to the adapter.

- [All ME blocks](AE2#common-functions-for-all-me-system-blocks)
- [ME Controller](example.com)
- [ME Interface](example.com)
- [ME Import Bus](example.com)
- [ME Export Bus](example.com)

# Common functions for all ME system blocks

## `getItemsInNetwork([filter:table]):table`

### Parameters

- **filter**: *table* - uses a [filter table](/Filter.md) to filter items returned

### returns

*table* - A numbered list consisting of elements of type [Item](https://github.com/398-Studios/opencomputers-wiki/wiki/Objects) corresponding to items found in the ME system