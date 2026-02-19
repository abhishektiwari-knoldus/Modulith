# Modulith

## Overview

This project demonstrates a **modular monolith using Spring Modulith** with two modules:

* **orders** – contains business logic and exposes public API
* **inventory** – depends only on the public API of orders

Internal implementation is kept inside the **internal** package and is not accessed directly.

---

## Modularity Verification

The project includes `ModularityTests` using:

ApplicationModules.verify()

This ensures proper module boundaries and encapsulation.

---

## Run the Project

```bash
mvn clean test
```

Build should complete with **BUILD SUCCESS**.

