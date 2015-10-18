# Sqawk trims leading zeros in my input. How can I preserve them?

As of right now (version 0.15.0), there is nothing you can do to preserve the leading zeros in numerical fields. Trimming leading zeros is an artifact of how Sqawk works (more specifically, it's an artifact of [how it uses SQLite](https://github.com/dbohdan/sqawk/blob/v0.15.0/lib/classes/table.tcl#L37)). However, what you **can** do is use SQLite's formatting function [`printf()`](https://sqlite.org/lang_corefunc.html#printf) to restore the zeros in the output. See below for an example. Warning: this approach will **not** work if your column mixes numbers with leading zeros in some rows with nonnumerical data in others.

## Example
### Leading zeros trimmed
#### Command
    echo "001 foo\n002 bar" | sqawk 'select a1,a2 from a'
#### Output
```
1 foo
2 bar
```
### Leading zeros restored
#### Command
    echo "001 foo\n002 bar" | sqawk 'select printf("%03d",a1),a2 from a'
### Output
```
001 foo
002 bar
```
