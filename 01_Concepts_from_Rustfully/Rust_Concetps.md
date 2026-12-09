
---
# <center> *__🦀 Rust Concepts from [Rustfully](https://youtube.com/playlist?list=PLAscMa3kKhHjBYOTrT20kpYMNQX95KU6i&si=0VzkIxPAUDbdc9NN)__*
---



## <u>*__Amazing Tips !!!__*</u>

1. ### Windows troubleshooting: `link.exe` not found (recommended fix)

If compilation fails with ``error: linker `link.exe` not found``, your Rust MSVC
toolchain cannot find the Microsoft C++ linker. VS Code is an editor and does
not include this linker.

- Download and install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
- Select the **Desktop development with C++** workload, keeping the default
   MSVC build tools and Windows SDK selected. If Build Tools is already
   installed, modify the installation to add this workload.
- Note : 
    > Once you install the VS Build tools will sit here : `C:\Program Files (x86)\Microsoft Visual Studio`
- Restart VS Code. From the repository root, run these commands in a
   PowerShell terminal:

   ```powershell
   cd 01_Concepts_from_Rustfully\Project
   rustc main.rs
   .\main.exe
   ```

2. ### Using Rust on Windows without Visual Studio Build Tools

For simple programs, you can use the GNU toolchain instead of MSVC. Install it
in a PowerShell terminal:

```powershell
rustup toolchain install stable-x86_64-pc-windows-gnu
```

Then, from the repository root, compile and run the example:

```powershell
cd 01_Concepts_from_Rustfully\Project
rustc +stable-x86_64-pc-windows-gnu main.rs
.\main.exe
```

This leaves your default toolchain unchanged. Some libraries may still require
additional tools such as [MSYS2](https://www.msys2.org/). See the
[Rust Windows installation guide](https://rust-lang.github.io/rustup/installation/windows.html)
for details.

## <u>*__Contents__*</u>

1. [First Steps](#1-first-steps) <br>
    Topics : 
    ```

    ```


---

## <u> *__1. First Steps__* </u> 

- Installation procedure : rust-lang.org & install usig rustup.
- To make sure the installation is correct, in terminal type : 
    ```bash
    rustc --version

    ```
- Create a folder & create a file with an `.rs` extention.
- Unlike python you cannot run the [main.rs](./Project_1/main.rs) file directly. You need to first compile it. 
- To compile we do : 
    - In Windows : 
        ```pwsh
        rustc main.rs
        ```
    - Once you run this you will have the main.exe file which you can run again using the command : 
        ```pwsh
        .\main.exe
        ```
    - With the MSVC toolchain, compilation may also create `main.pdb`. This file
      contains debugging information that helps a debugger relate the program
      to its source code. 
    - It is not needed to run `main.exe` and can be deleted, if you are not debugging; it may be created again when you compile.


    - In Linux/Mac : 
        ```bash
        rustc main.rs
        ./main
        ```
- "!" mark in rust means that we are using a macro

- Compiling manually becomes cumbersome as a project grows. **Cargo** is
  Rust's build system and package manager: it organizes projects, builds code,
  manages dependencies, and runs tests.
- To create a new application, run this inside the [Project_2](./Project_2/)
  folder:
    ```pwsh
    cargo new hello_world
    ```
  This creates a `hello_world` folder containing a Cargo manifest and a
  starter Rust program:

    ```text
    hello_world
    ├── Cargo.toml
    └── src
        └── main.rs
    ```

  Cargo may also initialize Git files when the project is not already inside a
  Git repository. The command creates a new folder, so it will fail if
  `hello_world` already exists.

- **`Cargo.toml`** is the project's manifest, written in TOML format. The
  generated file contains:
    ```toml
    [package]
    name = "hello_world"
    version = "0.1.0"
    edition = "2024"

    [dependencies]
    ```
  `[package]` describes the package, including its name, version and Rust
  edition. `[dependencies]` is where you list external packages (called
  *crates*) that your project needs. It is empty for this example.
- From inside the `hello_world` folder, run:
    ```pwsh
    cargo run
    ```
    - Cargo compiles the program if needed and then runs it.
    - After you change the code, run `cargo run` again to rebuild and execute it.
    - Use `cargo build` to compile without running.
    - Cargo creates a `target` folder for build output and a `Cargo.lock` file
      recording resolved dependency versions.

- you can also run using the command (this runs much faster) : 
    - Windows : 
        ```pwsh
        .\target\debug\hello_world
        ```
    - Linux : 
        ```bash
        .target/debug/hello_world
        ```
- To do a syntax check we run the command 
    ```
    cargo check
    ```