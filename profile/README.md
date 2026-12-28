<div align="center">
  <img src="https://githubusercontent.com" alt="RT+ Logo" width="260" />

  <h3>Statically typed, functional web language compiling directly to WebAssembly 3.0 (WasmGC)</h3>

  <p>
    <a href="https://rtplus.dev"><strong>Website</strong></a> ·
    <a href="https://github.com"><strong>Compiler & Stdlib</strong></a> ·
    <a href="https://github.com"><strong>Documentation</strong></a> ·
    <a href="https://github.com"><strong>Examples</strong></a> ·
    <a href="https://rtplus.dev"><strong>Community & Sponsoring</strong></a>
  </p>
</div>

---

### What is RT+?

**RT+** (*Rufus & Tito Improved*) is a statically typed, functional programming language designed for building reliable business web applications.

* **WebAssembly-first:** Compiles to compact WasmGC binaries (with linear-memory Wasm and Component Model / WIT support).
* **Zero-dependency Rust compiler:** Includes the compiler, dev server with live reload, test runner, formatter, prerenderer, and LSP in a single toolchain.
* **Built-in business standard library:** Ships with modules for UI components, forms, tables, routing, permissions, i18n, decimals, and reporting (`std/app`, `std/ui`, `std/form`, `std/table`, `std/auth`).
* **Bilingual toolchain:** Supports both **English** and **Spanish** out of the box (`--lang en|es`).

---

### Ecosystem & Repositories

| Repository | Description |
| :--- | :--- |
| **[rtplus-lang/rtplus](https://github.com)** | Core compiler, standard library, CLI toolchain, LSP, and documentation. |

---

### Quick Start

```bash
# Install from source
git clone https://github.com
cd rtplus && cargo install --path .

# Create and run a new project
rtplus new my_app --lang en
cd my_app && rtplus dev
```

---

### Governance & Licensing

Created and maintained by **[RFJ Software](https://rtplus.dev)**. Dual-licensed under **Apache-2.0** or **MIT**.
