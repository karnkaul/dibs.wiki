## Introduction

`dibs` is a thin, transparent wrapper over `GLFW`, `Vulkan`, and `Dear ImGui`, with the primary goal of minimizing friction for developing basic desktop GUI applications. It also strives to be modern, opting to require `C++20`, recommend `CMake 3.20+`, and use `VulkanHPP`. 

### Who is it for?

`dibs` is great for building simple desktop `Dear ImGui` applications in C++ without having to deal with windowing and graphics/native integrations. If you already have a large codebase with potentially archaic/incompatible dependencies, manually integrating `Dear ImGui` is recommended over using `dibs`. On the other hand, if you're starting out with a new project but perhaps have not used C++20 yet, `dibs` is an excellent library to start experimenting with it _and_ be able to visualize output and/or have non-blocking IO!

### What should I know before using it?

C++20 basics, CMake 3.x basics, and how to use `Dear ImGui` widgets. It is possible to develop entire apps exclusively within `dibs` and `Dear ImGui` (`examples/example.cpp` does not even include any other third party headers); however, GLFW and Vulkan are linked as public targets in CMake, so your code can include those headers if desired. 

Use `dibs/bridge.hpp` to extract handles like `vk::Instance`, `vk::Device`, `GLFWwindow*` etc from `dibs::Instance`, and a particular `dibs::Frame`'s `vk::CommandBuffer`.

## Usage

### Requirements

1. CMake 3.14+ (3.20+ recommended)
1. C++20 compiler
1. Windows / GNU-Linux with X/Wayland (x64 and aarch64 tested)

### Integration

`dibs` does not support dynamic linking, and must be statically linked (along with its dependencies, automatically propagated by CMake). It can be built from source via `add_subdirectory(path/to/dibs)` or imported via `find_package(dibs)`.

#### Build Source

Manifest this repository somewhere in the project tree via `git clone` / `git submodule` / CMake `FetchContent` / etc., say to `ext/dibs`.

```
git submodule add https://github.com/karnkaul/dibs ext/dibs
cd ext/dibs
git checkout (tag / commit / branch)
```

```cmake
include(FetchContent)
FetchContent_Declare(
  dibs
  GIT_REPOSITORY https://github.com/karnkaul/dibs
  # GIT_TAG (pin to a specific tag / commit)
)
FetchContent_MakeAvailable(dibs)
```

Add the project to the build tree and link to `dibs::dibs`.

```cmake
add_subdirectory(ext/dibs)  # not needed with FetchContent
add_executable(foo)
target_link_libraries(foo PRIVATE dibs::dibs)
```

Configure and build via CMake as usual.

```
# copy / symlink presets
ln -s cmake/CMakePresets.json .

cmake -S . --preset=nc-debug
cmake --build --preset=nc-debug
```

#### Shared Install / Import Package

Install / download the desired build configurations somewhere, say `~/install/dibs`.

```
cmake --install <binary_path> --prefix=~/install/dibs
```

Require `dibs` to be locatable in downstream projects.

```cmake
find_package(dibs REQUIRED)
add_executable(bar)
target_link_libraries(bar PRIVATE dibs::dibs)
```

Add the install path to `CMAKE_PREFIX_PATH` and pass it during configuration of downstream projects.

```
cmake -S . -DCMAKE_PREFIX_PATH=~/install/dibs
```
