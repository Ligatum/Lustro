# Repositories

The project is intentionally split into dedicated repositories:

* **Lustro** — this main repository with documentation, specifications, policies, and test results.
* **[Lustro_API](https://github.com/Ligatum/Lustro_API)** — repository containing the API implementation.
* **[Lustro_Audit](https://github.com/Ligatum/Lustro_Audit)** — repository with internal audit code and analysis.

The API is also available via **[crates.io](https://crates.io/crates/lustro_api)** and **[pypi.org](https://pypi.org/project/lustro-api/)**.

---

**Lustro V1** is a 256-bit deterministic, single-pass diffusion engine where transformation parameters are derived dynamically from the evolving state itself. Lustro relies on two complementary mechanisms: ERD generates control parameters through a multi-stage, co-evolving internal state and applies them to the shared state, which then feeds into IDM's next round of the main transformation.

Implemented in **Rust**, it provides a unified API with **streaming, batching, live-state forking, library level hierarchical stream management** and **automatic parallel stream dispatch**. The API provides **Python** and **C/C++** extensions.

The engine is evaluated as a core mechanism for:

* **Hash**
* **PRNG**
* **XOF**

The AVX2 implementation reaches **27 GB/s** aggregate throughput with batch processing, tested on an Intel i5-11600K (6C/12T @ 4.5 GHz).

Please note that the core mechanism and the API implementation are currently considered non-cryptographic. All results presented here are empirical observations of the system's behavior. They do not constitute a formal proof of cryptographic security.

---

**<p align="center">Overview of Lustro V1 capabilities.</p>**

<img width="1535" height="1024" alt="presentation" src="https://github.com/user-attachments/assets/dadd17d8-3601-4a6a-a645-b7e53df3b050" />

---

# Documentation

Detailed documentation for the project is available below:

1. **[Technical Concept](DOCS/TECHNICAL_CONCEPT.md)** – Core theoretical concept, description and observations. Lustro mathematical notation can be found under this **[link](DOCS/LUSTRO_MATH.md)**. Test results with source files are provided under this **[link](TESTS)**.
2. **[Ecosystem Policy](DOCS/ECOSYSTEM_POLICY.md)** – Guidelines and policies concerning the ecosystem.
3. **[FAQ](DOCS/FAQ.md)** – Frequently asked questions.
4. **[API Architecture](https://github.com/Ligatum/Lustro_API/blob/main/ARCHITECTURE.md)** – Technical breakdown and bindings for Lustro V1 API.
5. **[Philosophy & Origins](DOCS/ORIGINS.md)** – Why Lustro...?

---

**<p align="center">Conceptual diagram of Lustro ERD mechanism.</p>**

<p align="center"><img width="500" height="750" alt="conceptual diagram" src="https://github.com/user-attachments/assets/6c223b2b-c775-4bc7-be8e-047764bcd6fb" /></p>
