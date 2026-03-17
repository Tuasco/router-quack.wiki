# Introduction

## Why YAML?

[YAML](https://yaml.org/) is a human-friendly data serialisation language. Thanks to its lack of tags (unlike *XML* or *HTML*) and braces (unlike *JSON*), it has a **minimal syntax**, which is why it has been chosen to power router-quack's intent files.

By **reducing clutter and unnecessary verbosity**, it helps one focus on what actually matters: the **configuration**

## How to write YAML?

> [!NOTE]
> Skip this section if you're already familiar with YAML.

### Keys and values

At its core, YAML is about **key-value pairs**, like dictionaries.

```yaml
key1: Hello
key2: World
```

### Types

Unlike keys (which are always of type `string`), values can be of **different types**. YAML supports types like `string`, `integer`, `decimal` and even `list` (officially *Sequences*).

If you want to define a list, here is how you would typically do it:

```yaml
mylist1: [Hello, World, ...]

mylist2:
  - Hello
  - World
  # And so on
```

### Nested mappings

Often, you would find yourself with a complex piece of information that requires many keys. Instead of writing:

```yaml
# Info 1
info1_key1: I
info1_key2: Am

# Info 2
info2_key1: An
info2_key2: Animal
```

A cleaner way would involves nesting `key1` and `key2` into their respective `info`. This separates concerns and visually highlights composition. You would then write:

```yaml
info1:
  key1: value1
  key2: value2

info2:
  key1: value3
  key2: value4
```

### Go wild!

Using these simple concepts, you can serialise virtually anything you can think of.

```yaml
client:
  surname: "John"
  lastname: "Doe"
  job_title: "Batman"
  orders:
    - id: 1
      ordered_at: "2025/12/12"
      received_at: "2025/12/13"
    - id: 2
      ordered_at: "2035/08/17"
      received_at: "2035/08/21"
```

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
  &nbsp; 🦆  &nbsp;
  <a href="Documentation_YAML_AS">Next: AS configuration ▶️</a>
</p>