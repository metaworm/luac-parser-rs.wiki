有一个写好的[定制luac parser的例子](https://github.com/metaworm/openwrt-luac-parser)

写一个自定义parser，需要实现
1. 导出名为 `parse` 的函数，[比如这样](https://github.com/metaworm/openwrt-luac-parser/blob/master/src/main.rs#L5)；这个函数需要将luac解析成[LuaBytecode](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html)结构体，然后调用它的[to_msgpack](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html#method.to_msgpack)方法来转换成统一的序列化形式
```rust
#[wasm_bindgen]
pub fn parse(luac: &[u8]) -> Result<Vec<u8>, String> {
    // ...
}
```
2. 将代码编译成WASM `trunk build --release`