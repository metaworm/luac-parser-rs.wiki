写一个自定义parser，需要实现
1. 导出名为 `parse` 的函数，[比如这样](https://github.com/metaworm/openwrt-luac-parser/blob/master/src/main.rs#L5)；这个函数需要将luac解析成[LuaBytecode](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html)结构体，然后调用它的[to_msgpack](https://docs.rs/luac-parser/latest/luac_parser/struct.LuaBytecode.html#method.to_msgpack)方法来转换成统一的序列化形式
```rust
use extism_pdk::*;

#[plugin_fn]
pub fn parse(luac: Vec<u8>) -> FnResult<Vec<u8>> {
    parse_(&luac)
        .map_err(|e| WithReturnCode::from(e))?
        .to_msgpack()
        .map_err(|e| WithReturnCode::from(e))
}
```
2. 将代码编译成WASM `cargo b -r --target wasm32-unknown-unknown` 然后加载到反编译器使用

可以参考这个仓库的写法 https://github.com/metaworm/openwrt-luac-parser