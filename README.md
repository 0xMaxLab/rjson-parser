[![npm Package Version](https://img.shields.io/npm/v/@rjson/parser.svg)](https://www.npmjs.com/package/@rjson/parser)
[![Minified Package Size](https://img.shields.io/bundlephobia/min/@rjson/parser)](https://bundlephobia.com/package/@rjson/parser)
[![npm Package Downloads](https://img.shields.io/npm/dm/@rjson/parser)](https://www.npmtrends.com/@rjson/parser)
![JS Test Coverage](./coverage/badge.svg)

# Welcome to RichJSON -- JSON with inheritances, references and commands

**RichJSON** is a powerful extension of the standard JSON format, meticulously designed to make your data highly modular, reusable, and significantly more compressed. By eliminating redundancy through intelligent referencing, it bridges the gap between human-readable configuration and machine-efficient data structures.

## AI Disclaimer
**RichJSON** was originally written without LLMs in GML (Game Maker Language) before it was then migrated to Java Script without using LLMs, however it was translated to Java, Python, C# and C++ by using LLMs, so keep that in mind when using these languages that there might occur bugs due to the used LLMs or limitation due to the language itself.

## 📦 Get Started ([You can find the Wiki here.](https://github.com/0xMaxLab/rjson-parser/wiki))

* 👉 [npm (javascript/typescript)](https://www.npmjs.com/package/@rjson/parser)
```
npm install @rjson/parser
```
* 👉 [pip (python)](https://pypi.org/project/rjson-parser/)
```
pip install rjson-parser
```
* 👉 [maven/gradle (java)](https://central.sonatype.com/artifact/io.github.0xmaxlab/rjson-parser/overview)
```
<dependency>
    <groupId>io.github.0xmaxlab</groupId>
    <artifactId>rjson-parser</artifactId>
    <version>1.3.0</version>
</dependency>
```
```
dependencies {
    implementation 'io.github.0xmaxlab:rjson-parser:1.3.0'
}
```
* 👉 [nuget (c#)](https://www.nuget.org/packages/rjson-parser/)
```
dotnet add package rjson-parser
```
* 👉 [conan (c++)](https://docs.conan.io/2/devops/git_requires.html): consumed straight from this Git repository (requires Conan ≥ 2.35)
```python
# conanfile.py of your project
def requirements(self):
    self.requires("rjson-parser/1.3.0", git="0xMaxLab/rjson-parser@v1.3.0-cpp")
```
```
conan install . --build=missing
```
```cmake
find_package(rjson_parser REQUIRED)
target_link_libraries(your_target rjson::parser)
```

<details><summary>Older Conan, or without the <code>git</code> trait</summary>
```
git clone --branch v1.3.0-cpp https://github.com/0xMaxLab/rjson-parser.git
conan create rjson-parser --build=missing
```
Then use `self.requires("rjson-parser/1.3.0")` or `rjson-parser/1.3.0` in `conanfile.txt`.
</details>

**TODOs:**
* Update Wiki due to new languages (python, java, c#, c++)

---

## 🌟 Why RichJSON?

RichJSON is optimized to store JSON data in a space-efficient manner. While standard JSON often suffers from "data bloat" due to repeated objects, RichJSON allows you to define data once and reference it everywhere. **Read more about in the [documentation](https://github.com/0xMaxLab/rjson-parser/wiki).**

> [!NOTE]
> This library is optimized for **compact storage and network bandwidth savings**. It is designed for scenarios where reducing IO and footprint is more critical than raw writing or querying throughput.

---

## ✨ Key Features

RichJSON maintains **100% compatibility** with standard JSON parsers while introducing a sophisticated layer of logic:
- **Zero-Violation Format:** Valid JSON syntax that any standard editor can read.
- **Smart Referencing (`$ref`):** Point to objects, files, or environment variables to avoid duplication.
- **Multi-Inheritance:** Build complex objects by inheriting from existing JSON structures.
- **Nested Interpolation:** Dynamic string resolution within your data fields.
- **Custom Commands:** Extend the logic with your own modules for specific business use cases.

---

## 🛠️ How It Works ([read more...](https://github.com/0xMaxLab/rjson-parser/wiki))

RichJSON transforms static files into dynamic structures. Here is the "magic" in action:

#### 1. Define your structure

```JSON
{ 
  "data_template": {
    "data0": "value",
    "data1": "value",
    "data2": "value"
  },
  "applied_reference": "$ref:data_template" 
}
```

#### 2. Resolve the data

```JS
import * as RichJson from "@rjson/parser"

let obj = RichJson.parse(data);
```

#### 3. The Result

The output is a fully resolved, standard JSON object where all references are hydrated:

```JSON
{
  "data_template": {
    "data0": "value",
    "data1": "value",
    "data2": "value"
  },
  "applied_reference": {
    "data0": "value",
    "data1": "value",
    "data2": "value"
  }
}
```

# Auther's recomendation: start reading the [Wiki](https://github.com/0xMaxLab/rjson-parser/wiki)
