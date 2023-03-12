[Here](https://github.com/metaworm/openwrt-luac-parser) is an example to write custom luac parser

To write a custom parser for metaworm's luadec, you should
1. Export a function as name `parse` [like this](https://github.com/metaworm/openwrt-luac-parser/blob/master/src/main.rs#L5), which parse the binary luac into [LuaBytecode](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html) struct, and invoke its [to_msgpack](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html#method.to_msgpack) method to convert to uniform serialized style
```rust
#[wasm_bindgen]
pub fn parse(luac: &[u8]) -> Result<Vec<u8>, String> {
    // ...
}
```
2. Build it as WASM `trunk build --release`