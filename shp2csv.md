# Summary

The `shp2csv` command reads an ESRI Shapefile and writes a new CSV file to the standard output stream, where the geometries of the shapes in the  ESRI Shapefile are encoded as Well-known Text (WKT) strings.

**Note:** The coordinate system for WKT is WGS-84 (see [epsg:4326](http://www.spatialreference.org/ref/epsg/4326/) for details).

**Note:** Currently, only the `POLYGON` shape type is supported.

**Note:** Data conversion causes the "OBJECTID" field to be rewritten (see https://support.esri.com/en/technical-article/000010834 for details).

The `shp2csv` command is designed to be used in conjunction with the `append2csv` command, e.g., using Unix pipes:
```bash
buildingid shp2csv /path/to/in/file | buildingid append2csv > out.csv
```

# Example usage

In this section, all examples are given in [Bash](https://www.gnu.org/software/bash/) syntax.

## Default behavior

```bash
buildingid shp2csv /path/to/in/file > out.csv
```

The input ESRI Shapefile is located in the `/path/to/in` directory and consists of multiple files: `file.dbf`, `file.shp`, etc.

The coordinate system for the input ESRI Shapefile is WGS-84 (see [epsg:4326](http://www.spatialreference.org/ref/epsg/4326/) for details).

The coordinate system for WKT in the output CSV file is WGS-84 (see [epsg:4326](http://www.spatialreference.org/ref/epsg/4326/) for details).

The output file `out.csv` retains all of the fields of the input file `/path/to/in/file` and also has a new field for the geometries of the shapes, called "the_geom".

## Customize the names of the output field

```bash
buildingid shp2csv --writer-fieldname="other_the_geom" /path/to/in/file > out.csv
```

## Specify a non-WGS-84 coordinate system

```bash
buildingid shp2csv --reader-projection="esri:102643" --reader-projection-preserve-units /path/to/in/file > out.csv
```

The coordinate system for the input ESRI Shapefile is NAD 1983 StatePlane California III FIPS 0403 Feet (see [esri:102643](http://www.spatialreference.org/ref/esri/102643/) for details).

## Write Tab-separated Values (TSV) files

```bash
buildingid shp2csv --writer-delimiter=$'\t' /path/to/in/file > out.tsv
```

# Options

```bash
buildingid shp2csv [OPTIONS] SRC
```

* `--reader-projection` The name of the projection for the points in the input ESRI Shapefile (default: `epsg:4326`, viz., WGS-84)

* `--reader-projection-preserve-units/--no-reader-projection-preserve-units` If set, then the units of the projection are not forced to be meters (default: `--reader-projection-preserve-units` is set; see https://jswhit.github.io/pyproj/pyproj.Proj-class.html for details)

* `--writer-delimiter` The delimiter that is used to separate the fields of the output file (default: `,`)

* `--writer-fieldname` The field (of the output file) for the geometries of the shapes (default: `the_geom`)

* `--writer-quotechar` The character that is used to quote fields (of the output file) that contain special characters (default: `"`)

* `--writer-exceed-field-size-limit/--no-writer-exceed-field-size-limit` If set, then CSV rows that contain fields whose string length is larger than the size limit are excluded from the output file (default: `--writer-exceed-field-size-limit` is set; see https://stackoverflow.com/questions/15063936/csv-error-field-larger-than-field-limit-131072 for details).
