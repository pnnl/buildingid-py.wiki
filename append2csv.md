# Summary

The `append2csv` command reads a CSV file from the standard input stream, appends a UBID field, and writes a new CSV file to the standard output stream.

**Note:** Rows of the input CSV file that cannot be processed are written to the standard error stream.

**Note:** The string length of fields in the input CSV file must not exceed the size limit (see https://stackoverflow.com/questions/15063936/csv-error-field-larger-than-field-limit-131072 for details).

# Example usage

In this section, all examples are given in [Bash](https://www.gnu.org/software/bash/) syntax.

## Default behavior

```bash
buildingid append2csv < in.csv > out.csv
```

The input file `in.csv` has a field for the geometry in WKT format, called "the_geom".

The output file `out.csv` retains all of the fields of the input file and also has a new field for the UBID, using the version 3 codec and OLC length 11, called "UBID".

## Default behavior with error capture

```bash
buildingid append2csv < in.csv > out.csv 2> err.csv
```

## Customize the names of the input and output fields

```bash
buildingid append2csv --reader-fieldname="other_the_geom" --writer-fieldname="other_UBID" < in.csv > out.csv
```

## Customize the names of the WKT fields in the output file

```bash
buildingid append2csv --wkt --wkt-fieldname-bbox="other_UBID_bbox" --wkt-fieldname-centroid="other_UBID_centroid" < in.csv > out.csv
```

## Read and write Tab-separated Values (TSV) files

```bash
buildingid append2csv --reader-delimiter=$'\t' --writer-delimiter=$'\t' < in.tsv > out.tsv
```

## Specify the length of the OLC component of the UBID

```bash
buildingid append2csv --code-length=8 < in.csv > out.csv
```

## Specify the UBID codec

```bash
buildingid append2csv --codec=2 < in.csv > out.csv
```

# Options

```bash
buildingid append2csv [OPTIONS]
```

* `--code-length` The OLC length (default: `11`)

* `--codec` The UBID codec; either: `1`, `2` or `3` (default: `3`)

* `--reader-delimiter` and `--writer-delimiter` The delimiters that are used to separate the fields of the input and output files (default: `,`)

* `--reader-fieldname` and `--writer-fieldname` The field (of the input and output files) for the geometry in WKT format and the UBID, respectively (default: `the_geom` and `UBID`, respectively)

* `--reader-quotechar` and `--writer-quotechar` The characters that are used to quote fields (of the input and output files) that contain special characters (default: `"`) 

* `--wkt/--no-wkt` Include WKT for the UBID bounding box and centroid in the output file (default: `--wkt` is set)

* `--wkt-fieldname-bbox` The field (of the output file) for the bounding box of the UBID in WKT format (default: `UBID_bbox`)

* `--wkt-fieldname-centroid` The field (of the output file) for the centroid of the UBID in WKT format (default: `UBID_centroid`)
