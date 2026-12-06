# Noxen

<div align="center">

[![CI](https://github.com/mburakmmm/noxen/actions/workflows/ci.yml/badge.svg)](https://github.com/mburakmmm/noxen/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/mburakmmm/noxen?color=007ec6&label=release)](https://github.com/mburakmmm/noxen/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Nox Toolchain](https://img.shields.io/badge/noxc-2.2.194+-00bcd4.svg)](https://noxlang.com)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows%20%7C%20WASM-success.svg)](https://github.com/mburakmmm/noxen/actions)
[![JSON Schema](https://img.shields.io/badge/JSON%20Schema-Draft%202020--12-792ee5.svg)](https://json-schema.org)

**Statically typed data modeling, parsing, validation, and high-performance serialization for the [Nox programming language](https://noxlang.com).**

*The idiomatic, statically typed Pydantic counterpart for the Nox ecosystem with automatic schema derivation (`auto_schema`), JSON Schema Draft 2020-12 compliance, and Aether / Nyx adapters.*

[Quick Start](#quickstart) • [Features](#highlights) • [Model Mapping Architecture](#design-boundary-automatic-schema-vs-explicit-model-mapping) • [Benchmarks](#benchmarks) • [Real-World Architecture](#real-world-service-architecture) • [Documentation](#documentation--license) • [Releases](https://github.com/mburakmmm/noxen/releases)

</div>

---

## Overview

**Noxen** brings the useful core of Pydantic to the Nox ecosystem — designed from the ground up as an idiomatic, ahead-of-time compiled, statically typed library with automatic schema derivation via `nox.reflect`, strict static typing, and high-performance serialization.

```text
       JSON String / Database Row / HTTP Body
                         │
                         ▼
        ┌───────────────────────────────────┐
        │       Noxen Schema Validation     │
        │  • Strict Type Enforcement        │
        │  • Bounds, Regex, Enums & Formats │
        │  • Extra Key & Nullability Policy │
        └───────────────────────────────────┘
                         │
                         ▼
               ValidatedData (Flat)
                         │
        ┌────────────────┴────────────────┐
        ▼                                 ▼
   Typed Domain Model                 JSON Output
   (Pure Nox Classes)             (O(1) Strict Stream)
        │                                 ▲
        │                                 │
        ▼                                 │
   Nyx SQLite DB /               Aether HTTP Response
   DbAdapter[T]                  (json_200 / json_201 / json_422)
```

### Highlights

* **Automatic Schema Derivation (`auto_schema`)**: Construct schemas automatically from class declarations using Nox's standard library reflection (`nox.reflect`). Recursively resolves nested classes, nullable optionals (`T | None`), and lists (`list[T]`), with built-in recursive cycle protection and strict unsupported type rejection.
* **Native Multi-Format Serialization (JSON, TOML & YAML)**: Parse and serialize data seamlessly across JSON (`validate_json`/`to_json`), TOML (`validate_toml`/`to_toml`), and YAML (`validate_yaml`/`to_yaml`) using Nox standard libraries `nox.toml` and `nox.yaml`.
* **Full Engine `nox.regex` Integration**: Standardized pattern validation with full-string matching (`nox.regex.is_full_match`) and fail-fast syntax verification via `RegexError` at schema definition time.
* **Reusable Model Mixins (Phase 4)**: Out-of-the-box multiple-inheritance mixins (`TimestampMixin`, `UUIDMixin`, `SoftDeleteMixin`) for automatic entity tracking, auditing, and soft deletes.
* **Statically Typed Models**: Bind incoming JSON directly into strongly typed Nox classes with compile-time safety via monomorphised generic `ModelSchema[T]` and explicit, type-safe factory closures.
* **Strict by Default**: Extra fields are rejected by default (`POLICY_FORBID`), and implicit type coercions are disallowed in strict mode.
* **Non-Finite Float Rejection**: Strict RFC 8259 compliance rejecting `NaN`, `Infinity`, and `-Infinity` across both JSON parsing and serializer dump paths (`Serializer.float` raises `ValueError`). Preserves exact IEEE 754 negative zero (`-0.0`) signs.
* **O(1) Serializer Key Collision Protection**: `Serializer` tracks written property keys using a hash set, ensuring $O(N)$ total complexity and preventing duplicate JSON keys.
* **Output Re-validation**: Separate high-speed direct dump path (1.25M ops/sec) from verified output re-validation (`dump_validated()`) with IEEE 754 precision boundary checks.
* **Nested Models & Multi-Level Arrays**: Validate deeply nested objects and array hierarchies (`Company -> employees[] -> addresses[]`) with pinpoint dot-and-index error paths (`employees[1].addresses[0].city`).
* **Precise Nullability vs Optionality**: Clean distinction between missing keys, explicit nulls, and default fallbacks across 4 distinct presence modes.
* **Format Validators**: Out-of-the-box email, URL (via `nox.url`), and UUID validation.
* **Allowed Choices & Enumerations**: `in_choices` for strings and `in_choices_int` for numeric literals.
* **Field Aliasing**: Support `camelCase` or reserved JSON keys mapped to snake_case model attributes with `.alias("jsonKey")`.
* **Resource & Recursion Limits**: Defend against adversarial payloads with configurable `max_depth` (default 32) and `max_errors` (default 50).
* **Cross-Field Custom Validators**: Register custom callback functions for domain business logic validation.
* **JSON Serialization**: High-performance serialization from typed model instances back to JSON with `Serializer`.
* **JSON Schema Generation**: Export schemas directly to standard JSON Schema Draft 2020-12 specifications with 100% agreement across currently implemented differential test scenarios against Python's official Draft 2020-12 validator.
* **Native Aether & Nyx Adapters**: Ready-to-use HTTP response generators (`json_422`, `json_200`, `json_201`) and database row hydration (`DbAdapter[T]`, `row_to_validated_data`).
* **Dual-Backend Parity (LLVM & QBE)**: Automated verification script with dedicated `--mode semantic` (structured `NOXEN_RESULT_JSON` validation) and `--mode strict` (byte-for-byte stdout equivalence).

---

## Minimum Requirements

* **Compiler**: `noxc 2.2.194` or newer
* **Backend**: LLVM (default) or QBE (`wasm32-wasi` supported for core `noxen`)
* **Platform**: macOS (ARM64/x64), Linux (x64/ARM64), Windows (x64), WebAssembly (`wasm32-wasi` for core)

### Highlights (v0.10.0 – v0.12.0 Additions)

* **Zero-Allocation Tape Validation (`nox.json.pos_*`)**: Validates parsed JSON trees via `Schema._validate_pos_ext` and `UnionSchema.validate_pos_at` without allocating intermediate `JsonValue` wrappers across objects and arrays.
* **IPv4 / IPv6 & SSRF-Safe Global IP Validation (`nox.ip`)**: `.ip()`, `.ipv4()`, `.ipv6()`, `.ip_global()`, and `@field_format` equivalents reject private/loopback/metadata/ambiguous IP bypasses while keeping core 100% WASM-compatible.
* **Compile-Time `__all__` API Hygiene & Concurrency**: Explicit `__all__` public export boundaries across every Noxen core, adapter, constant, and facade module (`v2.2.63+`), plus verified concurrent `spawn`/`Channel` validation safety.
* **Zero-Allocation Flat Enums & Fluent Ergonomics (`noxc 2.2.194`)**: `UnknownPolicy`, `CoercionMode`, and `PresenceMode` scalar enums (`Schema.with_policy`, `Schema.with_coercion`, `Field.with_presence`), `CODE_RECURSION_LIMIT` classification for >32-level `nox.json.parse` nesting rejections, and `BigInt.cmp` / `Decimal` / `Unicode` fast paths.

* **Full 64-Bit Integers + `.safe_int53()`**: Lossless `int64` JSON integer decoding (`nox.json.as_int`) with opt-in IEEE-754 53-bit JavaScript interoperability check.
* **Exact `Decimal` & `BigInt` Support**: Fixed-decimal arithmetic (`decimal_places`, `max_digits`, exact bounds) and arbitrary-precision `BigInt` fields across validation, serialization, and Draft 2020-12 schema generation.
* **`@dataclass` & Decorator Metadata**: Annotate standard `@dataclass` models with `@schema_policy`, `@field_bounds`, `@field_format`, `@field_strip`, `@field_regex`, `@field_alias`, `@field_secret`, `@field_decimal_scale`, etc., read automatically via `nox.reflect`.
* **Discriminated Unions & `enum ValidationOutcome[T]`**: Tagged `UnionSchema` (`oneOf` + `discriminator`) and pattern-matched `ValidationOutcome.Ok` / `ValidationOutcome.Err` responses.
* **Unicode & Domain Formats**: `nox.unicode` normalization (`NFC`/`NFD`/`NFKC`/`NFKD`), trimming/Turkish case helpers, `uuid7()`, and `timezone()` IANA checks.
* **Lazy NDJSON & CSV / Protobuf / HTTP**: `yield`-based `stream_ndjson()`, RFC 4180 `csv_adapter.nox`, enhanced `nox.web` `HttpModelAdapter[T]`, and binary `protobuf_adapter.nox`.
* **Optional Desktop High-Speed Adapters (Standalone)**: `yyjson_adapter.nox` (RFC 8259 / relaxed comments / JSON5; note: `yyjson` does not reject duplicate object keys — keep core `nox.json` for strict duplicate-key security) and `pcre2_adapter.nox` (JIT PCRE2 lookarounds, backreferences, named captures). Both are kept out of core `noxen.nox` to keep core WASM/mobile builds dependency-free.

---

## Installation

Add Noxen to your project's `nox.json`:

```json
{
  "name": "myapp",
  "entry": "main.nox",
  "requires": [
    {
      "alias": "noxen",
      "repo": "github.com/mburakmmm/noxen",
      "ref": "v0.9.0"
    }
  ]
}
```

Then fetch the dependency:

```sh
noxc fetch
```

Or install via `noxc`:

```sh
noxc add noxen github.com/mburakmmm/noxen --ref v0.8.3
```

---

## Quickstart

### 1. Automatic Schema Derivation (Zero Boilerplate)

```nox
import noxen
import models
import core
from noxen import Schema, auto_schema
from models import ModelSchema, BidirectionalModel
from core import ValidatedData, Result

class Address:
    city: str
    country: str
    def __init__(self: Address, city: str, country: str) -> None:
        self.city = city
        self.country = country

class User:
    name: str
    age: int
    email: str
    bio: str | None
    addr: Address
    tags: list[str]

    def __init__(self: User, name: str, age: int, email: str, bio: str | None, addr: Address, tags: list[str]) -> None:
        self.name = name
        self.age = age
        self.email = email
        self.bio = bio
        self.addr = addr
        self.tags = tags

# In 1 line, auto_schema inspects User's signature, resolves Address, bio (nullable), and tags (list)
user_schema: Schema = auto_schema("User")

# Optionally attach fluent constraints
user_schema.require_field("name").min_length(2).max_length(50)
user_schema.require_field("age").min_i(18).max_i(120)
user_schema.require_field("email").email()

# Bind typed factory
def make_user(d: ValidatedData) -> User:
    sub_addr: ValidatedData = d.get_object("addr")
    return User(
        d.get_str("name"),
        d.get_int("age"),
        d.get_str("email"),
        d.get_opt_str("bio"),
        Address(sub_addr.get_str("city"), sub_addr.get_str("country")),
        d.get_list_str("tags")
    )

model: ModelSchema[User] = ModelSchema[User](user_schema, make_user)

# Parse & validate incoming JSON
json_input: str = "{\"name\":\"Ada Lovelace\",\"age\":36,\"email\":\"ada@example.com\",\"bio\":null,\"addr\":{\"city\":\"London\",\"country\":\"UK\"},\"tags\":[\"math\",\"cs\"]}"
res: Result[User] = model.parse_json(json_input)

if res.is_ok:
    user: User = res.unwrap()
    print("Welcome,", user.name, "- City:", user.addr.city)
else:
    print("Validation failed:", res.errors[0].message)
```

---

### 2. Zero-Boilerplate Dynamic Model (`auto_model`)

For rapid service development or generic handlers without writing manual factory closures:

```nox
import models
from models import Model, auto_model
from core import ValidationResult

# Derives schema from reflection and wraps it in a fluent Model instance
model: Model = auto_model("DeviceConfig")

res: ValidationResult = model.parse_json("{\"device_id\": 42, \"hostname\": \"edge-gw\"}")
if res.is_valid:
    print("Device ID:", model.get_int("device_id"))
    print("Hostname:", model.get_str("hostname"))

    # Fluent mutation and verified output
    model.set_str("hostname", "edge-gw-updated")
    if model.is_valid():
        print("Updated JSON:", model.to_json_validated())
```

---

## Architecture: Dynamic Validation Model (`Model`) vs. Static Typed Mapping (`ModelSchema[T]`)

Noxen provides two complementary, first-class modeling approaches tailored to different safety and ergonomics needs:

| Capability | Dynamic Validation Model (`Model`) | Static Typed Mapping (`ModelSchema[T]`) |
|---|---|---|
| **Instantiation** | `auto_model("ClassName")` | `ModelSchema[T](schema, factory)` |
| **Factory / Unparser** | **None (Zero Boilerplate)** | Explicit compiled closures |
| **Return Value** | `Model` with fluent accessors | Real typed Nox class instance `T` |
| **Field Access** | `model.get_str("name")` | Direct dot access `user.name` |
| **Compile-Time Type Safety** | Validated at runtime | Checked at compile-time by `noxc` |
| **JSON Round-Trip** | Built-in (`to_json`, `to_json_validated`) | `BidirectionalModel[T]` |
| **Ideal For** | Dynamic endpoints, prototyping, web middleware | Core domain logic, strict compile-time types |

### Model Operation Guarantees & Contracts

| Method | Guarantee | Timing / Safety |
|---|---|---|
| `set_*()` | Updates field in memory without executing schema checks | O(1) / Instant |
| `validate_data()` | In-memory schema constraint evaluation on `ValidatedData` (zero JSON overhead) | O(fields) / Zero allocations |
| `validate_current()` | Evaluates current in-memory data against schema constraints | Explicit verification check |
| `is_valid()` | Returns `True` only if current data satisfies all schema rules (via in-memory `validate_data`) | Boolean helper |
| `to_json()` | High-speed direct serialization of current state | Maximum throughput |
| `to_json_validated()` | Re-validates against schema before emitting JSON (raises `ValidationError` on mismatch) | Enforced correctness |
| `parse_json()` | Validates incoming JSON; **on failure, existing valid model state is preserved intact** | Atomic state update |

---

## Design Boundary: Automatic Schema Derivation vs. Explicit Model Mapping

Noxen makes an explicit, intentional distinction between **Schema Derivation** and **Model Mapping**:

| Operation | Mechanism in Noxen | Description |
|---|---|---|
| **Class → Schema** | **Automatic (`auto_schema`)** | Reads class constructor parameters via standard library `nox.reflect`, deriving fields, types, nullables, lists, and nested objects with 0 manual declarations. |
| **JSON → Class** | **Explicit Type-Safe Factory (`make_user`)** | A compiled closure `(ValidatedData) -> T` constructing the concrete class instance from validated fields. |
| **Class → JSON** | **Explicit Type-Safe Unparser (`unparse_user`)** | A compiled closure `(T) -> ValidatedData` populating validated fields for serialization. |

### Why Model Factories & Unparsers Are Explicit in Nox

In dynamic interpreted languages (like Python/Pydantic), libraries use runtime `getattr`, `setattr`, metaclasses, and dynamic bytecode generation.

In contrast, **Nox is a statically typed, ahead-of-time compiled language** (compiled directly to native machine code via LLVM or QBE). In accordance with the binding **AGENTS.md** invariants:
1. **Static Typing & Predictable Memory**: Objects are instantiated via real, typed constructor calls with zero dynamic casting or fake `Any`.
2. **Zero Runtime Reflection Overhead**: Reflection is used strictly to infer schema constraints at initialization time; parsing and serializing millions of requests in production executes via optimized, monomorphised native code without reflection lookups.
3. **Ergonomic Convenience**: `ValidatedData` provides fluent helpers (`set_opt_str`, `get_opt_int`, `set_object`, `get_list_str`) to make writing factories and unparsers trivial and declarative.

---

## Ecosystem Integrations

### 1. Aether Web Framework Integration

Noxen provides built-in HTTP adapters in `http_adapter.nox` to validate incoming requests and return standard HTTP 422 Unprocessable Entity responses with structured JSON error details:

```nox
import nox.http
from nox.http import HttpRequest, HttpResponse
import models
from models import ModelSchema
import http_adapter
from http_adapter import json_422, json_201

def handle_user_signup(req: HttpRequest, user_model: ModelSchema[UserDto]) -> HttpResponse:
    parsed = user_model.parse_json(req.body)
    if not parsed.is_ok:
        # Returns HTTP 422 with { error, error_count, errors: [...] }
        return json_422(parsed.errors)

    dto = parsed.unwrap()
    # Save user, create response
    return json_201("{\"status\":\"created\"}")
```

### 2. Nyx Database Integration

Noxen includes `db_adapter.nox` for transforming standard `nox.db.Row` instances (from SQLite, PostgreSQL, or MySQL) into strongly typed models:

```nox
import nox.sqlite
from nox.sqlite import Connection
import nox.db
from nox.db import Row
import db_adapter
from db_adapter import DbAdapter

conn: Connection = nox.sqlite.open("production.db")
adapter: DbAdapter[Book] = DbAdapter[Book](book_model)

rows: list[Row] = conn.query("SELECT id, title, author, pages, rating, available FROM books")
books: list[Book] = adapter.parse_rows(rows)

for b in books:
    print(b.title, "by", b.author)
```

---

## Strict Validation & Unknown Fields

By default, Noxen enforces `POLICY_FORBID`. Any unexpected keys in JSON payloads are rejected immediately with machine-readable error code `extra_field`:

```nox
import schema
from schema import Schema, POLICY_FORBID
import core
from core import ValidationResult

s: Schema = Schema("StrictUser")
s.field_str("username")
s.field_int("age")
s.set_policy(POLICY_FORBID)

# Payload containing unexpected field 'isAdmin'
payload: str = "{\"username\":\"ada\",\"age\":30,\"isAdmin\":true}"
res: ValidationResult = s.validate_json(payload)

if not res.is_valid:
    print("Errors:", res.error_summary())
    # Output: Unexpected unknown field: 'isAdmin'
```

---

## Nested Models

```nox
import schema
import models
import core
from schema import Schema
from models import ModelSchema
from core import ValidatedData, Result

class Address:
    city: str
    country: str
    def __init__(self: Address, city: str, country: str) -> None:
        self.city = city
        self.country = country

class Company:
    name: str
    address: Address
    def __init__(self: Company, name: str, address: Address) -> None:
        self.name = name
        self.address = address

addr_schema: Schema = Schema("Address")
addr_schema.field_str("city").min_length(2)
addr_schema.field_str("country").min_length(2)

def make_addr(d: ValidatedData) -> Address:
    return Address(d.get_str("city"), d.get_str("country"))

comp_schema: Schema = Schema("Company")
comp_schema.field_str("name").min_length(1)
comp_schema.field_object("address", addr_schema)

def make_comp(d: ValidatedData) -> Company:
    return Company(d.get_str("name"), make_addr(d.get_object("address")))

comp_model: ModelSchema[Company] = ModelSchema[Company](comp_schema, make_comp)

res: Result[Company] = comp_model.parse_json(
    "{\"name\":\"Acme Corp\",\"address\":{\"city\":\"San Francisco\",\"country\":\"USA\"}}"
)
company: Company = res.unwrap()
print(company.name, "is in", company.address.city)
```

---

## JSON Round-Trip & Automated Serialization

### Automated Schema-Driven Serialization

With `v0.3.2`, you can automatically dump validated data without handwriting manual serializers or using runtime reflection:

```nox
# Dump directly via Schema or ModelSchema
dumped_json: str = user_schema.dump(res.data)
# Or through model:
dumped_json: str = model.dump(res.data)
```

`Schema.dump()` automatically handles:
* Field aliases (wire format matching `.alias("jsonKey")`)
* Nullable fields (`null`) and absent optional fields (omitted)
* Recursively serialized nested models and lists of objects
* Extra attributes under `POLICY_ALLOW` without key collisions

### Programmatic Serialization with Collision Avoidance

For custom control, use `Serializer` to build compact, deterministic JSON:

```nox
import serialization
from serialization import Serializer

s: Serializer = Serializer()
s.str("name", "Ada")
s.int("age", 36)
s.opt_str("bio", None) # Produces "bio": null
# Automatically pass through allowed extras without duplicate keys:
s.include_extras(res.data)
print(s.build())
# Output: {"name":"Ada","age":36,"bio":null}
```

---

## JSON Schema Generation

Export schemas adhering to JSON Schema Draft 2020-12:

```nox
import schema
from schema import Schema

s: Schema = Schema("Product")
s.field_str("name").min_length(2)
s.field_float("price").min(0.01)

schema_json: str = s.to_json_schema()
print(schema_json)
```

---

## Benchmarks

Benchmarked on Apple Silicon (macOS, M-series ARM64) with **`noxc 2.0.27`** using 5,000 operations per benchmark, a 500-iteration warmup phase, 3 trials with median calculation (`median3`), and checksum accumulators to prevent compiler dead code elimination:

| Operation | Iterations | LLVM Throughput | QBE Throughput | LLVM Latency |
|---|---|---|---|---|
| **Flat Model Parsing** | 5,000 | **1,000,000 ops/sec** (5 ms) | **833,333 ops/sec** (6 ms) | ~1.0 µs/op |
| **Nested Model Parsing** | 5,000 | **714,285 ops/sec** (7 ms) | **625,000 ops/sec** (8 ms) | ~1.4 µs/op |
| **Invalid Payload Rejection** | 5,000 | **1,000,000 ops/sec** (5 ms) | **1,000,000 ops/sec** (5 ms) | ~1.0 µs/op |
| **Full JSON Round-Trip** | 5,000 | **714,285 ops/sec** (7 ms) | **714,285 ops/sec** (7 ms) | ~1.4 µs/op |
| **Deep Hierarchy Parsing (3-Level)** | 5,000 | **416,666 ops/sec** (12 ms) | **384,615 ops/sec** (13 ms) | ~2.4 µs/op |
| **Fast Model Dump (`dump`)** | 5,000 | **1,666,666 ops/sec** (3 ms) | **1,250,000 ops/sec** (4 ms) | ~0.6 µs/op |
| **Checked Model Dump (`dump_checked`)** | 5,000 | **714,285 ops/sec** (7 ms) | **625,000 ops/sec** (8 ms) | ~1.4 µs/op |
| **Validated Model Dump (`dump_validated`)** | 5,000 | **625,000 ops/sec** (8 ms) | **555,555 ops/sec** (9 ms) | ~1.6 µs/op |

Run the benchmarks yourself with either compiler backend:
```sh
# LLVM backend (default)
noxc run --backend llvm benchmarks/run_benchmarks.nox

# QBE backend
noxc run --backend qbe benchmarks/run_benchmarks.nox
```

---

## Feature Support Matrix

| Feature | Status | Notes |
|---|---|---|
| Primitive types (`string`, `int`, `float`, `bool`) | Supported | Strict validation, int precision checks, adaptive relative float epsilon |
| Optional vs Nullable fields | Supported | 4 presence modes (`REQUIRED`, `REQUIRED_NULLABLE`, `OPTIONAL`, `OPTIONAL_NULLABLE`) |
| Default values | Supported | Applied only on missing fields |
| Format validation | Supported | Email, URL (`nox.url`), UUID, Date, Time, Datetime |
| ISO 8601 Date & Time | Supported | `.date()`, `.time()`, `.datetime()` with leap year checks |
| Sensitive Data Redaction | Supported | `.secret()` masks credentials as `[REDACTED]` in errors |
| String length & regex bounds | Supported | `min_length`, `max_length`, `regex` |
| Numeric bounds | Supported | `min`, `max`, `ge`, `le`, `gt`, `lt` |
| Choices & Enums | Supported | `in_choices` (strings), `in_choices_int` (integers) |
| Multi-Format TOML | Supported | `validate_toml`, `parse_toml`, `to_toml`, `dump_toml` via native `nox.toml` |
| Multi-Format YAML | Supported | `validate_yaml`, `parse_yaml`, `to_yaml`, `dump_yaml` via native `nox.yaml` |
| Native Regex Engine | Supported | Full-match validation (`Regex.is_full_match`) and fail-fast syntax checking with `RegexError` |
| Reusable Model Mixins | Supported | `TimestampMixin`, `UUIDMixin`, and `SoftDeleteMixin` for multiple inheritance |
| Field Aliases | Supported | `.alias("json_key")` |
| Nested Objects | Supported | `.field_object("address", addr_schema)` |
| Multi-Level Nested Arrays | Supported | `.field_list_schema("employees", emp_schema)` with deep dot-and-index error paths |
| Dual-Backend Parity | Supported | 100% structured semantic parity and byte-for-byte stdout verified across all 14 targets on LLVM and QBE |
| Direct In-Memory Validation Parity | Supported | Full constraint parity between JSON and in-memory paths (`validate_data`, `top_level_keys`, `POLICY_FORBID`, type checks) |
| Fast Checked Dump (`dump_checked`) | Supported | In-memory constraint-checked serialization (zero JSON parsing overhead, raises `ValueError` on violation) |
| Automatic Models (`auto_model`) | Supported | Zero-boilerplate `auto_model("ClassName")` and fluent `Model` wrapper via reflection |
| Mutation Testing | Supported | Automated mutation test suite (`scripts/run_mutation_tests.py`) with 100% mutation kill score |
| Performance Regression Gate | Supported | Automated throughput floor enforcement (`scripts/check_performance_regression.py`) |
| Non-Finite Float Safety | Supported | Strict RFC 8259 rejection (`NaN`, `Infinity`, `-Infinity`) in parsing and serialization |
| Serializer State Invariant | Supported | Pre-validation check guarantees serializer key state is never corrupted on failed validations |
| Negative Zero (`-0.0`) Round-Trip | Supported | Preserves exact IEEE 754 sign (`1.0 / -0.0 == -inf`) across serialization and re-parsing |
| Array Bounds | Supported | `min_items`, `max_items` |
| Nested models (`object`) | Supported | Full recursive path validation with `max_depth` caps |
| Arrays / Collections | Supported | Lists of primitives and lists of objects |
| Coercion Modes | Supported | `COERCION_STRICT` (default) & `COERCION_LAX` |
| Unknown fields policy | Supported | `POLICY_FORBID` (default), `POLICY_IGNORE`, `POLICY_ALLOW` |
| Resource Limits | Supported | `max_depth = 32`, `max_errors = 50` caps |
| Custom validator hooks | Supported | Cross-field callbacks via `add_validator` |
| Typed Model Binding | Supported | Zero-cost monomorphised `ModelSchema[T]` |
| JSON Serialization | Supported | Streaming `Serializer` builder |
| JSON Schema Draft 2020-12 | Supported | Standard generator with `$defs` and `$ref` |
| Aether Web Adapter | Supported | `json_422`, `json_200`, `json_201` for `nox.http` |
| Nyx Database Adapter | Supported | `DbAdapter[T]`, `row_to_validated_data` for `nox.db.Row` |

---

## Testing & CI

Run the full test suite with:

```sh
noxc test
```

All 35 unit, integration, and fuzz test suites pass cleanly across Linux, macOS, and Windows CI:

```text
alias_test passed
api_compatibility_test passed
auto_dump_test passed
auto_model_test passed
auto_schema_test passed
bidirectional_model_test passed
choices_test passed
coercion_test passed
custom_validator_test passed
datetime_test passed
db_adapter_test passed
dump_validated_test passed
errors_test passed
fields_test passed
float_edge_cases_test passed
fuzz_test passed
http_adapter_test passed
integer_precision_test passed
json_schema_defs_test passed
json_schema_test passed
limits_test passed
mixin_model_test passed
nested_array_test passed
nested_profile_test passed
policy_allow_test passed
property_test passed
regex_engine_test passed
secret_redaction_test passed
serialization_test passed
serializer_strict_test passed
toml_yaml_test passed
unknown_fields_test passed
user_model_test passed
validate_data_parity_test passed
validators_test passed

35 passed, 0 failed (35 total)
```

---

## Documentation & License

* Contributing & Invariants: See [AGENTS.md](AGENTS.md).
* API Reference: See [docs/api.md](docs/api.md).
* Architecture: See [docs/architecture.md](docs/architecture.md).
* Validation Specs: See [docs/validation.md](docs/validation.md).
* Serialization Guide: See [docs/serialization.md](docs/serialization.md).
* Security & Robustness: See [docs/security.md](docs/security.md).
* Compatibility Matrix: See [docs/compatibility.md](docs/compatibility.md).
* Integrations Guide: See [docs/integrations.md](docs/integrations.md).
* Roadmap: See [docs/roadmap.md](docs/roadmap.md).
* Migration Guide: See [docs/migration.md](docs/migration.md).
* License: [MIT](LICENSE)
