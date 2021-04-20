These are written in C++ code as
```
// @functiontag:param args
```
where `functiontag` is the `--function-tag` argument (default: `dllg`).

## docName \<type name> \<documentation name>

Changes how a type will be labeled in the documentation comments.  
For example, by default the tool will use the source type for typedefs, but you may want to add a custom label if the data type represents a specific ID.  
Currently this is only handy for GMEdit since the default IDE doesn't do this kind of type checking yet.

For example,
```cpp
// @dllg:docName SteamInventoryResult_t steam_inventory_result
```