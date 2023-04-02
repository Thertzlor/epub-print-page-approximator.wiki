# Introduction

# Selectors
**tag.class[attribute=value]#id**

a.pg[epub:type=pagebreak]#pg_*


* The `class` selector matches the class of the element, even if other classes are applied on the same node.
* The `id` selector supports wildcards with `*` to match id patterns. Multiple `*` wildcards may be used.
* The `=value` part of the `[attribute=value]` selector is optional. A selector with `[epub:type]` will select any tag in which an `epub:type` attribute of any value is defined.
* Any part of the selector may be omitted. For example `a#pg_*`, `a.pg` and  `[epub:type=pagebreak]#pg_*` are all valid selectors.
* The order of the selectors needs to be kept the same, even with omissions. A selector like `#pg_*[epub:type=pagebreak]` is **not** valid.
* Selecting more than one tag, class or attribute/value pair is not supported.

## Examples

# Deriving Page Numbers

## Fetching values from other attributes

### raw count