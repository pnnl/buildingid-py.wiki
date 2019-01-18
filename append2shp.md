# Summary

The `append2shp` command reads an ESRI Shapefile, appends a UBID field to each record, and writes a new ESRI Shapefile.

**Note:** The coordinate system for UBID is that of OLC, viz., WGS-84 (see [epsg:4326](http://www.spatialreference.org/ref/epsg/4326/) for details).

**Note:** Currently, only the `POLYGON` shape type is supported.

**Note:** Data conversion causes the "OBJECTID" field to be rewritten (see https://support.esri.com/en/technical-article/000010834 for details).

# Example usage

In this section, all examples are given in [Bash](https://www.gnu.org/software/bash/) syntax.

## Default behavior

```bash
buildingid append2shp /path/to/in/file /path/to/out/file
```

The input ESRI Shapefile is located in the `/path/to/in` directory and consists of multiple files: `file.dbf`, `file.shp`, etc.

The output ESRI Shapefile is located in the `/path/to/out` directory and consists of multiple files: `file.dbf`, `file.shp`, etc.

The coordinate system for the input ESRI Shapefile is WGS-84 (see [epsg:4326](http://www.spatialreference.org/ref/epsg/4326/) for details).

The coordinate system for the output ESRI Shapefile is that of the input ESRI Shapefile.

The output file `/path/to/out/file` retains all of the fields of the input file `/path/to/in/file` and also has a new field for the UBID, using the version 3 codec and OLC length 11, called "UBID".

## Customize the names of the output field

```bash
buildingid append2shp --writer-fieldname="other_UBID" /path/to/in/file /path/to/out/file
```

## Specify a non-WGS-84 coordinate system

```bash
buildingid append2shp --reader-projection="esri:102643" --reader-projection-preserve-units /path/to/in/file /path/to/out/file
```

The coordinate system for the input ESRI Shapefile is NAD 1983 StatePlane California III FIPS 0403 Feet (see [esri:102643](http://www.spatialreference.org/ref/esri/102643/) for details).

## Specify the length of the OLC component of the UBID

```bash
buildingid append2shp --code-length=8 /path/to/in/file /path/to/out/file
```

## Specify the UBID codec

```bash
buildingid append2shp --codec=2 /path/to/in/file /path/to/out/file
```

# Options

```bash
buildingid append2shp [OPTIONS] SRC DST
```

* `--code-length` The OLC length (default: `11`)

* `--codec` The UBID codec; either: `1`, `2` or `3` (default: `3`)

* `--reader-projection` The name of the projection for the points in the input ESRI Shapefile (default: `epsg:4326`, viz., WGS-84)

* `--reader-projection-preserve-units/--no-reader-projection-preserve-units` If set, then the units of the projection are not forced to be meters (default: `--reader-projection-preserve-units` is set; see https://jswhit.github.io/pyproj/pyproj.Proj-class.html for details)

* `--writer-fieldname` The field (of the output file) for the UBID (default: `UBID`)
