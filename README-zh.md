# CMake Preset

一个在Rust项目中使用CMake Presets构建C++代码的Rust库。

## 概述

这个库提供了一种简单且类型安全的方式将CMake构建集成到Rust项目中。它使用带有类型状态的构建器模式，确保在使用CMake Presets构建C++代码时所有必需步骤都按正确顺序执行。

## 特性

- 类型安全的构建器模式，强制执行正确的构建步骤顺序
- 自动Cargo集成用于链接C++库
- 跨平台支持（Windows使用MSVC，Linux使用GCC）
- CMake Preset支持一致的构建

## 使用方法

将以下内容添加到你的`Cargo.toml`：

```toml
[build-dependencies]
cmake-preset = { version = "0.1.0" }
```

在你的项目中创建一个`build.rs`文件：

```rust
use cmake_preset::*;

fn main() {
    if cfg!(target_os = "windows") {
        CMakePresetBuilder::new()
            .set_project_dir("cpp-lib")
            .set_config_preset("msvc-x64-static-mt-rel")
            .set_library_name("cpp-lib")
            .config()
            .build();
    } else if cfg!(target_os = "linux") {
        CMakePresetBuilder::new()
            .set_project_dir("cpp-lib")
            .set_config_preset("gcc-x64-static-rel")
            .set_library_name("cpp-lib")
            .config()
            .build();
        // 链接 libstdc++
        println!("cargo:rustc-link-lib=static=stdc++");
    }
}
```

然后你可以在Rust中链接和使用你的C++函数：

```rust
unsafe extern "C" {
    #[link_name = "Add"]
    unsafe fn add(a: i32, b: i32) -> i32;
    #[link_name = "Hello"]
    unsafe fn hello();
}

fn main() {
    println!("{}", unsafe { add(1, 2) });
    unsafe { hello() };
}
```

## 构建器模式和类型状态

该库使用Rust的类型系统在编译时强制正确使用：

1. `StatusSetProjectDir` - 初始状态，需要设置项目目录
2. `StatusSetConfigPreset` - 需要设置CMake预设名称
3. `StatusSetLibraryName` - 需要设置生成的静态库名称
4. `StatusConfig` - 准备运行CMake配置
5. `StatusBuild` - 准备构建项目

这确保了所有必需的步骤都按正确的顺序执行。

## 示例

请参阅`example`目录，了解如何使用此库在Rust项目中构建和链接C++库的完整示例。