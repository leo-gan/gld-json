# mojo-json

>[Serialization](https://leo-gan.github.io/serialization/) is the hub for the theory, the history, and the benchmarks.

mojo-json is a [JSON](https://en.wikipedia.org/wiki/JSON) serializer written in
[Mojo](https://www.modular.com/mojo). The runtime and the code generator are
Mojo. They do not wrap simdjson or any other C, C++, or Rust JSON library.

<div class="grid cards" markdown="1">

-   __Why JSON__

    ---

    What JSON is, how objects, arrays, strings, and numbers work, and how
    pretty-print, JSON Lines, Pointer, and Patch fit together.

    [:octicons-arrow-right-24: Read Why JSON](why-json.md)

-   __Instructions__

    ---

    Install Mojo 1.1.0 with pixi, write a JSON Schema, generate Mojo, run the
    tests, and publish this site.

    [:octicons-arrow-right-24: Open Instructions](instructions.md)

-   __Examples__

    ---

    Encode and decode generated types, `JsonValue`, JSON Lines, pretty-print,
    Pointer, and Patch.

    [:octicons-arrow-right-24: See Examples](examples.md)

-   __Techniques__

    ---

    How encode and decode work: pre-sized writes, SIMD scan, SWAR digits,
    one-pass floats, and which ideas were measured and dropped.

    [:octicons-arrow-right-24: Read Techniques](techniques.md)

-   __Test data__

    ---

    What lives under `testdata/` (schemas, oracle text, JSON Lines, Pointer
    samples) and why each file is there.

    [:octicons-arrow-right-24: Read Test data](test-data.md)

</div>
