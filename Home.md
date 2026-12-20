# User Guide

This guide covers every public feature of Vigil. Each module is self-contained, so you can read them in order or jump straight to the topic you need.

## Contents

- [Quickstart](quickstart)
- [Configuration](configuration)
- [Writing Messages](writing-messages)
- [Log Levels](levels)
- [Sinks & Flushing](sinks)
- [Lifecycle Hooks](hooks)
- [Assertions](assertions)
- [Scoped Logging](scoped-logging)
- [Stack Traces](stack-traces)
- [Crash Handling](crash-handling)
- [Utilities](utilities)

## Global Conventions

- **Language standard:** The library requires C++17. Designated initializers (`LogSystem::Init({ .LogDir = "logs" })`) need C++20; the docs use field-by-field assignment so every example builds on both.
- **Single header:** Include `<vigil/vigil.h>`. All public APIs live in the `vigil` namespace. _(Headers under `vigil/detail/` are internal and carry no stability guarantee)._
- **Logging forms:** The main logger can be written to with free functions (`vigil::Info(...)`) or macros (`VIGIL_LOG_INFO(...)`); both are equivalent at runtime, and only the macros can be stripped at compile time. See [Writing Messages](writing-messages).
- **Formatting:** Vigil uses [`fmt`](https://fmt.dev) syntax (`"{}"`, `"{:08d}"`, `"{1} {0}"`). With C++20 `consteval`, format strings are validated at compile time; in C++17 they are checked at runtime.
- **Thread safety:** Logging calls are thread-safe. Registry and configuration operations (`Create`, `Remove`, `SetMain`, level changes, hooks) are serialized internally.
