# subiv examples

Worked examples for subiv: each one shows a small input with a dnssec ds problem and the exact report it produces.

## Example 1

```
$ subiv sample1.txt
subiv: record 1: warn (dnssec ds)
```

Exit status: 1.

## Example 2

```
$ subiv sample2.txt
subiv: record 2: fix (dnssec ds)
```

Exit status: 1.

## Example 3

```
$ subiv sample3.txt
subiv: record 3: warn (dnssec ds)
```

Exit status: 1.

