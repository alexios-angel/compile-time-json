<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/banner.png">
    <img src=".github/banner.gif" width="100%" alt='ctjson: JSON that your compiler reads. At ["ctjson",] the build stops: error at line 1, column 11. Then the bracket shuts, squeezes the comma out, and the build goes on.'>
  </picture>
</h1>

**Put JSON into your C++ code, and the compiler reads it. A mistake stops the build. Without one, your program starts with
the values in place.**

[![Tests](../../actions/workflows/tests.yml/badge.svg)](../../actions/workflows/tests.yml)
[![C++17 and later](https://img.shields.io/badge/C%2B%2B-17%20and%20later-blue)](#compilers)
[![One header](https://img.shields.io/badge/one-header-blue)](#start-in-a-minute)
[![License](https://img.shields.io/badge/license-Apache--2.0%20with%20LLVM%20exception-blue)](LICENSE)

ctjson is for JSON that you know before the program runs: settings, tables, translations, test data. It is one header, and you
can [try it in a minute](#start-in-a-minute). Here are some settings with a comma too many:

```c++
#include "ctjson.hpp"

constexpr ctll::fixed_string text = R"({
    "name": "printer",
    "workers": 4,
    "hosts": ["alpha", "beta",]
})";

static_assert(ctjson::is_valid<text>, ctjson::error_message<text>());
```

And this is what GCC 14 says, instead of building the program:

```text
printer.cpp:9:23: error: static assertion failed: ctlark: lexical error at line 4, column 31: no expected terminal matches
      "hosts": ["alpha", "beta",]
                                ^
expected: STRING, NUMBER, 'true', 'false', 'null', '{', '['
```

Take the comma out, and C++ can compute with the values before the program exists:

```c++
constexpr auto config = ctjson::parse<text>();

// the 4 in the JSON is the size of this array
std::array<int, config.get<"workers">().to<int>()> jobs;
static_assert(config.get<"hosts">().size() == 2);
```

For JSON that arrives later, while the program runs, ctjson has [a second reader](#json-while-the-program-runs). It works like
Python's `json`.

## Why you may like it

- **A wrong comma never reaches your users.** Nor does a typo in a key: `config.get<"wrokers">()` doesn't compile.
- **Nothing is left to do when the program starts.** There is no file to find, no text to parse and no error to handle.
  `constexpr int workers = config.get<"workers">().to<int>();` is a 4 in the program, as if you had typed a 4.
- **It is strict.** It takes what the standard of JSON ([RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)) allows, and nothing
  else. The compiler was given 280 texts of [JSONTestSuite](https://github.com/nst/JSONTestSuite), good ones and bad ones, and
  was right about [every one](#what-it-does-with-unusual-json).
- **It writes what Python writes.** For 100,000 random numbers, `ctjson::dumps` gave the same text as Python's `json.dumps`.
- **It is one header.** It needs no other library, no tool that runs before the build, and no exceptions.

It isn't for large texts, because a compiler is a slow reader: 8 KB take GCC 20 seconds ([table](#speed-and-cost)). Let the
program read those when it runs.

**Contents:** [Start](#start-in-a-minute) | [A file of its own](#keep-the-json-in-a-file-of-its-own) |
[Read the values](#read-the-values) | [While the program runs](#json-while-the-program-runs) |
[Examples](#learn-it-by-example) | [Trouble](#when-something-is-wrong) | [Speed](#speed-and-cost) | [Install](#install) |
[Reference](#reference) | [For experts](#for-experts) | [Contributing](#contributing)

## Start in a minute

1. Put the header beside your code. That is the whole library:

   ```sh
   curl -LO https://raw.githubusercontent.com/alexios-angel/compile-time-json/main/single-header/ctjson.hpp
   ```

2. Save this as `printer.cpp`:

   ```c++
   #include "ctjson.hpp"
   #include <iostream>

   constexpr auto config = ctjson::parse<R"({
       "name": "printer",
       "workers": 4,
       "hosts": ["alpha", "beta"]
   })">();

   int main() {
       std::cout << config.get<"name">().view() << " has "
                 << config.get<"workers">().to<int>() << " workers\n";
       for (const auto & host : config.get<"hosts">()) {
           std::cout << "  " << host.view() << '\n';
       }
   }
   ```

3. Build it and run it:

   ```sh
   g++ -std=c++20 printer.cpp -o printer && ./printer
   ```

   ```text
   printer has 4 workers
     alpha
     beta
   ```

Now put a comma behind `"beta"` and build it again. (`R"(` and `)"` are C++'s quotes for a text that has lines and quotes of its
own.)

With Clang, write `clang++ -std=c++20 -fbracket-depth=2048 -fconstexpr-steps=500000000`. With CMake you don't have to, because
ctjson [brings these options along](#install).

## Keep the JSON in a file of its own

With GCC 15 or Clang 19, `#embed` puts a file into the program. Then your editor knows that it is JSON, other programs can read
it too, and the line that the compiler names is a line of that file:

```c++
constexpr char file[] = {
#embed "config.json"
    , 0
};
constexpr ctll::fixed_string text{file};

static_assert(ctjson::is_valid<text>, ctjson::error_message<text>());
constexpr auto config = ctjson::parse<text>();
```

Change the file, and the next build reads it again.

## Read the values

| You want | You write |
| --- | --- |
| a text | `config.get<"name">().view()` |
| a number | `config.get<"workers">().to<int>()` |
| one item of a list | `config.get<"hosts">().get<1>().view()` |
| to know how many there are | `config.get<"hosts">().size()` |
| to know whether a key is there | `config.contains<"color">()` |
| all items of a list | `for (const auto & host : config.get<"hosts">())`, and then `host.view()` |
| all keys and values | `for (const auto & [key, value] : config)`, and then `key` and `value.view()` |

All of that works in a `static_assert`, so the build can check more than commas:

```c++
static_assert(config.get<"workers">().to<int>() > 0, "a printer without workers prints nothing");
static_assert(config.get<"hosts">().size() <= 16);
```

**A list of objects** works the same way:

```c++
constexpr auto team = ctjson::parse<R"([
    {"name": "Ada", "born": 1815},
    {"name": "Alan", "born": 1912}
])">();

for (const auto & person : team) {
    std::cout << person["name"].view() << " was born in " << person["born"].to<int>() << '\n';
}
```

[tables.cpp](examples/tables.cpp) makes an array of structs out of such a list.

**The short way** is `config["hosts"][1]`. It doesn't stop the build when a key is missing. It gives you `null` instead, and
`null` again for everything that you ask of that, so it is good for what may be missing: `config["paper"]["sizes"][3]`. Today
it has a hole: if there is a list with objects in it anywhere in `config`, then `config["..."]`, `config.contains("...")` and
`serialize(config)` don't compile. `config.get<"...">()` always does.

## JSON while the program runs

`loads` reads a text that comes from a file, a server or a person, and `dumps` writes your values as JSON. They have the names
and the habits of Python's `json`:

```c++
#include "ctjson.hpp"
#include <iostream>
#include <map>
#include <string>
#include <vector>

int main() {
    std::string answer = R"({"users": [{"name": "Ada", "born": 1815}]})";

    ctjson::load_error error;
    auto document = ctjson::loads(answer, error);
    if (!document) {
        std::cerr << to_string(error) << '\n'; // such as: line 1, column 11: a value was expected
        return 1;
    }
    std::cout << (*document)["users"][0]["name"].view() << '\n';

    std::map<std::string, std::vector<double>> prices{{"tea", {2.5, 3}}, {"cake", {4.25}}};
    std::cout << ctjson::dumps(prices) << '\n';
    std::cout << ctjson::dumps(prices, 2) << '\n'; // indented by 2
}
```

```text
Ada
{"cake": [4.25], "tea": [2.5, 3.0]}
{
  "cake": [
    4.25
  ],
  "tea": [
    2.5,
    3.0
  ]
}
```

`dumps` takes numbers, texts, `bool`, `nullptr`, and every container, map, pair, tuple, `std::optional` and `std::variant` of
them. For a type of your own, write a `to_json` beside it:

```c++
struct point { double x, y; };
auto to_json(const point & p) { return std::map<std::string, double>{{"x", p.x}, {"y", p.y}}; }

std::cout << ctjson::dumps(std::vector<point>{{1, 2}}); // [{"x": 1.0, "y": 2.0}]
```

## Learn it by example

Each of these is one small program. `make run` in [`examples/`](examples) builds and runs them all.

| Program | What it shows |
| --- | --- |
| [config.cpp](examples/config.cpp) | settings that the build checks, and a number from the JSON as the size of an array |
| [tables.cpp](examples/tables.cpp) | a table of materials as an array of structs, and the densest one, found while compiling |
| [localization.cpp](examples/localization.cpp) | translations. What isn't translated falls back to English, and the compiler decides that |
| [validation.cpp](examples/validation.cpp) | what strict JSON refuses, and how to check the shape of a document |
| [iteration.cpp](examples/iteration.cpp) | loops and the standard algorithms over a document |
| [introspection.cpp](examples/introspection.cpp) | one function that walks through any document |
| [serialize.cpp](examples/serialize.cpp) | the same JSON in its shortest form |
| [python-style.cpp](examples/python-style.cpp) | `dumps` with its options, and a type of your own |
| [cxx17-syntax.cpp](examples/cxx17-syntax.cpp) | the same library in C++17 |

## When something is wrong

| You see | Do this |
| --- | --- |
| `the input is not valid JSON - print ctjson::error_message<input>()` | The JSON has a mistake, and this is the short message of `parse`. For the line and the column, put the `static_assert` from the top of this page before it. The errors after this one follow from it, such as `no member named 'get' in 'ctjson::null'` |
| `expected string-literal before 'ctjson'`, `expected string literal for diagnostic message in static_assert` | Your compiler can't compute messages. GCC 14 and Clang 20 can, and Clang 17 with `-std=c++2c`. With an older one, leave that line out and compile with `-DCTLARK_VERBOSE_ERRORS`. Then the error of `parse` ends with the line and the column |
| `'static_assert' with non-string message only available with '-std=c++2c'` | This is only a warning. The message is there. With `-std=c++2c` the warning goes away |
| `ctjson: no member with this key` | There is a typo in a key, or the key isn't there. Ask `contains` first |
| `no matching function for call to 'serialized_size(...)'`, `call to function 'serialized_size' that is neither visible ...` | The JSON has a list with objects in it. Ask with [`get<"...">()`](#read-the-values) instead of `["..."]` |
| `expected primary-expression before ')' token`, `missing 'template' keyword` | In a template, and in a lambda that takes `auto`, C++ wants one word more: `person.template get<"name">()` |
| `instantiating fold expression ... exceeded expression nesting limit of 256` | This is Clang 20 or older. Add `-fbracket-depth=2048` |
| `constexpr evaluation hit maximum step limit`, `'constexpr' evaluation operation count exceeds limit` | The text is too long for what the compiler allows by itself. Add [these options](#install) |
| `invalid preprocessing directive #embed` | It needs GCC 15 or Clang 19. Write the JSON between `R"(` and `)"` |
| every file takes seconds to compile | [Precompile the header](#speed-and-cost) |
| you want to write comments into the JSON | JSON has none. [compile-time-json5](https://github.com/alexios-angel/compile-time-json5) reads JSON5, which has |

## Speed and cost

This is what one file costs, with the header and one JSON text in it, on a machine of GitHub with Ubuntu 26.04:

| JSON | GCC 15 | Clang 22 |
| --- | --- | --- |
| `[]` | 3.4 s, 339 MB | 5.0 s, 297 MB |
| 765 bytes | 4.5 s, 323 MB | 7.5 s, 313 MB |
| 2.4 KB | 7.1 s, 395 MB | 13.2 s, 365 MB |
| 7.9 KB | 20.3 s, 867 MB | 37.4 s, 754 MB |
| 16.2 KB | 50.8 s, 2.2 GB | 82.5 s, 1.9 GB |

The seconds for `[]` are the library itself: it gets the rules of JSON as a text, and reads them in every file again. Precompile
the header, and that happens once. Then `printer.cpp` from above takes GCC 0.4 seconds instead of 3.5, and Clang 0.5 instead of
4.8. Making the precompiled header takes about 6 and 4 seconds.

```sh
g++ -std=c++20 -x c++-header ctjson.hpp   # makes ctjson.hpp.gch, and GCC finds it by itself
```

```cmake
target_precompile_headers(your-program PRIVATE <ctjson.hpp>)
```

While the program runs, `loads` reads 110 MB per second on that machine, and `dumps` writes as much. Python 3.14 reads 82 there
and writes 93. Measured with 8.6 MB of records, with GCC 15 and Clang 22 and `-O2`.

## Install

| You use | Do this |
| --- | --- |
| nothing | take [`ctjson.hpp`](single-header/ctjson.hpp) and put it beside your code |
| CMake | see below |
| CMake, installed | `cmake -B build && sudo cmake --install build` in a clone, then `find_package(ctjson 0.1 REQUIRED)` |
| pkg-config | `pkg-config --cflags ctjson`, after that installation |

```cmake
include(FetchContent)
FetchContent_Declare(ctjson
  GIT_REPOSITORY https://github.com/alexios-angel/compile-time-json.git
  GIT_TAG main)
FetchContent_MakeAvailable(ctjson)
target_link_libraries(your-program PRIVATE ctjson::ctjson)
```

CMake also gives your compiler the options that long texts need. Without them, a text of 765 bytes was fine for GCC and one of
1,560 was too long. For Clang, 229 bytes were fine and 459 were not. If you don't use CMake, add the options yourself:

```text
GCC:    -fconstexpr-ops-limit=3000000000 -fconstexpr-loop-limit=10000000 -fconstexpr-depth=1024
Clang:  -fconstexpr-steps=500000000 -fconstexpr-depth=1024 -fbracket-depth=2048
```

### Compilers

GCC 10 and Clang 14, and all that came after them, as C++17 and as C++20. CI runs the tests with GCC 10, 12 and 14 and with
Clang 14, 16 and 18. The programs on this page were tried on Ubuntu with each GCC up to 15 and each Clang up to 22, and on a
Mac with Apple's Clang 21. On Windows, take the GCC of MinGW. Visual Studio can't compile ctjson yet.

An old GCC asks for patience: for `printer.cpp`, GCC 10 needed 24 seconds, GCC 12 needed 10, and GCC 15 needs 3.4. Clang 14
needed 5.

## Reference

### While compiling

| You write | You get |
| --- | --- |
| `ctjson::is_valid<"...">` | `true` or `false`. It never stops the build |
| `ctjson::parse<"...">()` | the document. A text that isn't JSON stops the build |
| `ctjson::error_message<"...">()` | the place, the line with a caret, and what was expected there. Nothing, if the text is JSON |
| `ctjson::error_info<"...">()` | the same in parts: `position`, `line`, `column`, `expected` |
| `ctjson::serialize(document)` | its shortest JSON |
| `ctjson::for_each(document, f)` | calls `f(value)` for each item of an array, or `f(key, value)` for each member of an object |

A document is made of these, all in the namespace `ctjson`:

| Type | What it can do |
| --- | --- |
| `object` | `get<"key">()`, `["key"]`, `contains<"key">()`, `contains("key")`, `size()`, `empty()`, `key<0>()`, `value<0>()`, and loops |
| `array` | `get<0>()`, `[0]`, `size()`, `empty()`, and loops |
| `string` | `view()`, `c_str()`, `size()`, `empty()`, and `==` with any text |
| `number` | `to<int>()`, `to<double>()` and so on, `is_integer()`, and `view()`, which is the number as it was written |
| `boolean` | it is a `bool` |
| `null` | nothing |

Each of them says what it is with `type`: `ctjson::kind::object`, `array`, `string`, `number`, `boolean` or `null`.

`[...]` and loops give you a `value_view`, which is the same type for everything. It has `type`, `view()`, `to<int>()` and so on,
`size()`, `contains("key")`, `items()` for the members of an object, and `[...]` again.

### While the program runs

| You write | You get |
| --- | --- |
| `ctjson::loads(text)`, `ctjson::load(stream)` | a `std::optional<ctjson::value>`, which is empty if the text isn't JSON |
| `ctjson::loads(text, error)`, `ctjson::load(stream, error)` | the same, and `error` has `line`, `column`, `position` and `message`. `to_string(error)` puts them together |
| `value["key"]`, `value[0]` | another `ctjson::value`, and `null` if there is none |
| `value.view()`, `value.to<int>()`, `value.size()`, `value.contains("key")`, `value.is_null()` and so on | what is in it |
| `ctjson::dumps(x)`, `ctjson::dumps(x, 2)` | a `std::string`, in one line or indented |
| `ctjson::dumps(x, {.indent = 2, .sort_keys = true, .ensure_ascii = true})` | the options of Python |
| `ctjson::dump(x, stream)` | the same, written to a stream |

From GCC 12 and Clang 16 on, `dumps` also works in a `static_assert`, as C++20.

### C++17

Before C++20, a text can't stand between `<` and `>`. Give the text and the keys a name first:

```c++
static constexpr ctll::fixed_string text = R"({"workers": 4})";
static constexpr ctll::fixed_string workers = "workers";

constexpr auto config = ctjson::parse<text>();
static_assert(config.get<workers>().to<int>() == 4);
```

## For experts

### How it works

The rules of JSON are [a text of 20 lines](include/ctjson/grammar.hpp), in the language of
[Lark](https://github.com/lark-parser/lark). While your code compiles, a
[parser](https://github.com/alexios-angel/compile-time-lark) made of `constexpr` functions reads these rules, and then your text.
What comes out is a type: `{"workers": 4}` becomes
`object<member<string<'w', 'o', 'r', 'k', 'e', 'r', 's'>, number<'4'>>>`.

That has some nice consequences:

- A document is empty. It takes no memory, and only the values that you use get into the program.
- Two texts that differ only in their spaces have the same type.

The reader for the time when the program runs is [a small one of its own](include/ctjson/load.hpp).

### What it does with unusual JSON

| JSON | While compiling | While the program runs |
| --- | --- | --- |
| the same key twice | both are there, and `get` finds the first | the same. (Python keeps the last) |
| `"\ud83d\ude00"`, two halves of one character | become the one character | the same |
| `"\ud83d"`, only one half | refused | refused. (Python takes it) |
| `NaN`, `Infinity`, `-Infinity` | refused | taken, as Python does |
| `12345678901234567890`, more than 64 bits | `view()` has all its digits | becomes a `double` |
| `2.50` | stays `2.50`, in `dumps` too | becomes `2.5` |
| lists in lists in lists | as deep as the compiler goes | 257 deep |

[JSONTestSuite](https://github.com/nst/JSONTestSuite) has 95 texts that every reader has to take, and 188 that it has to refuse.
`is_valid` was right about 280 of them. The other three weren't tried: one is empty, and two have 100,000 brackets and more.
`loads` was right about all but `[NaN]`, `[Infinity]` and `[-Infinity]`, which it takes on purpose.

### Limits

- `to<int>()` cuts off what doesn't fit, as a cast does: 5000000000 becomes 705032704. Ask for a `long long`, or check it with a
  `static_assert`.
- `to<double>()` is right for numbers with up to 19 digits. With more, it is wrong today. On a Mac, its last bit is often off:
  0.07 becomes 0.06999999999999999. On a PC, that happened to 3 of 100,000 random numbers, and to no price from 0.00 to 9999.99.
- While the program runs, a number that is too small for a `double`, such as `1e-400`, becomes `Infinity` with GCC's library, and
  0 on a Mac.

### When you want to see more

- `-DCTLARK_VERBOSE_ERRORS` puts the line and the column into the error of `parse`, as `parse_failed<..., 4, 31>`. It works with
  every compiler.
- When a text has only one half of a character in it, `error_message` is empty, and `ctjson::bind_error<"...">().where` is the
  string with that half.
- `ctjson::debug::dump_tokens<"...">()` is the text in pieces, with the place of each, `dump_grammar()` the rules of JSON as the
  parser understood them, and `traced_parse<"...">()` each step that it took.

## Contributing

```sh
git clone --recurse-submodules https://github.com/alexios-angel/compile-time-json.git
cd compile-time-json
make                               # all tests, as C++20
make CXX=clang++ CXX_STANDARD=17   # with another compiler, as C++17
```

Most of the tests are `static_assert`s: when they compile, they have passed. `cmake -B build && cmake --build build && ctest
--test-dir build` runs them together with the examples. `make single-header` writes the one header anew, and needs
[quom](https://pypi.org/project/quom/). [CLAUDE.md](CLAUDE.md) says where things are, for people and for machines.

## Credits and license

ctjson stands on the compile-time parser of [CTRE](https://github.com/hanickadot/compile-time-regular-expressions) by Hana
Dusíková, which it got by way of [notre](https://github.com/alexios-angel/notre). Its rules are written in the language of
[Lark](https://github.com/lark-parser/lark) by Erez Shinan and its contributors. `dumps` and `loads` follow Python's `json`.

Apache License 2.0 with LLVM Exceptions, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
