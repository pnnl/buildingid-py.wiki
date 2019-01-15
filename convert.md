# Summary

The `convert` command reads a plain text file from the standard input stream, where each line is a UBID, and writes a plain text file to the standard output stream, where each line is a UBID.

The purpose of the `convert` command is to convert UBIDs between codecs.

**Note:** Invalid UBIDs are written to the standard error stream.

# Example usage

In this section, all examples are given in [Bash](https://www.gnu.org/software/bash/) syntax.

## Default behavior

```bash
buildingid convert --source=2 --target=3 < in.txt > out.txt
```

The input file `in.txt` has one version-2 UBID per line; specified by the `--source` option (see `buildingid.v2` module for details).

The output file `out.txt` has one version-3 UBID per line; specified by the `--target` option (see `buildingid.v3` module for details).

## Default behavior with error capture

```bash
buildingid convert --source=2 --target=3 < in.txt > out.txt 2> err.txt
```

# Options

```bash
buildingid convert [OPTIONS]
```

* `--source` The UBID codec for the input file; either `1`, `2` or `3` (no default)

* `--target` The UBID codec for the output file; either `1`, `2` or `3` (no default)
