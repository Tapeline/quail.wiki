### Cannot track when bug appeared
- NullPointerException when parsing `Fixed in v0.3-alpha`

### v0.1-alpha
- no operator priority. 2 + 2 * 2 = 8 (Yep, not 6)
- . symbol in string breaks everything `Fixed in v0.3-alpha`

### v0.2-alpha
- errors on functions without arguments `Fixed in v0.3-alpha`
- `break` stops entire program `Fixed in v0.3-alpha`

### v0.4-alpha
- It's necessary to put a whitespace between `file_write`, `file_append` and `(path, content)` `Fixed`
- every accepts only variables and literals. E.g. `every word in "hello, world!".split(" ")` won't work `Fixed`

## v0.5-alpha
- You cannot declare a function without args like this `func f() ...`, instead you should write `func f ...`