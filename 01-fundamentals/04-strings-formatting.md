# Strings & Formatting

## String literals

```python
s1 = "single line"
s2 = """multi
line"""
raw = r"C:/path/file"   # raw string: fewer backslash escapes
```

## Concatenation and repetition

```python
"ab" + "cd"
"ha" * 3
```

## Slicing

```python
s = "Python"
s[0]      # 'P'
s[-1]     # 'n'
s[1:4]    # 'yth'
s[::-1]   # reverse
```

## Common methods

```python
"  hello  ".strip()
"a,b,c".split(",")
",".join(["a", "b", "c"])
"hello".upper()
"HELLO".lower()
"abc".startswith("a")
```

## f-strings

```python
name = "Ada"
f"Hello, {name!r}, {2 + 2}"
```

## `str.format` and `%` (legacy)

```python
"{} {}".format("a", "b")
"%s %d" % ("x", 1)
```

---
**<-** [Previous: Operators](03-operators.md) | [Index](../README.md) | [Next: Conditionals ->](../02-control-flow/01-conditionals.md)
