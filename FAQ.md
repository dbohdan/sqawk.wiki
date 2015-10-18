# Sqawk trims leading zeros in my input. How can I preserve them?

Trimming leading zeros is an artifact of how Sqawk works by default (each column's datatype defaults to `INTEGER`). Which solution to use depends on whether your column data consists exclusively of integers or whether it mixes numbers with leading zeros in some rows with nonnumerical data in others. In the former case you can use SQLite's formatting function [`printf()`](https://sqlite.org/lang_corefunc.html#printf) to restore the zeros in the output. In the latter case you should instead set the column's datatype to `TEXT`. See below for an example of each.

## Examples
### Problem: leading zeros are trimmed
#### Command
    echo "001 foo\n002 bar\nc baz" | sqawk 'select a1,a2 from a'
#### Output
```
1 foo
2 bar
c baz
```
### Solution #1: restoring leading zeros with `printf`
#### Command
    echo "001 foo\n002 bar\c baz" | sqawk 'select printf("%03d",a1),a2 from a'
### Output
```
001 foo
002 bar
000 baz
```
### Solution #2: Preserve data as text
#### Command
    echo "001 foo\n002 bar\nc baz" | sqawk 'select a1,a2 from a' datatypes=text
#### Output
```
001 foo
002 bar
c baz
```

# How do I correctly process the output of `find -print0`

Use `-RS '\0'`. You can also have Sqawk **output** null-separated strings by using `-ORS '\0'`.


