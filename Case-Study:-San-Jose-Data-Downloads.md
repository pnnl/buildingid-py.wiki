The [City of San Jose](http://www.sanjoseca.gov) hosts datasets that include building footprints and land parcels in San Jose, CA, which are available in the ESRI Shapefile and Google Earth file formats.

The web page for data downloads is http://www.sanjoseca.gov/index.aspx?NID=3308.

The zip archive for the "Basemap_2" dataset that includes the building footprints as an ESRI Shapefile is http://www.sanjoseca.gov/DocumentCenter/View/44895.

The coordinate system for the ESRI Shapefile is NAD 1983 StatePlane California III FIPS 0403 Feet (see [esri:102643](http://www.spatialreference.org/ref/esri/102643/) for details).

### Using the `append2shp` command

To assign UBIDs to the records in the ESRI Shapefile:

1. Install the `pnnl-buildingid` package by following the [installation guide](https://github.com/pnnl/buildingid#install).
2. Run the `append2shp` command:
```bash
buildingid append2shp --reader-projection="esri:102643" --reader-projection-preserve-units Basemap2_201901091618587491/BuildingFootprint Basemap2_201901091618587491/BuildingFootprintWithUBID
```

The above command reads the `Basemap2_201901091618587491/BuildingFootprint` ESRI Shapefile as input, viz., `BuildingFootprint.dbf`, `BuildingFootprint.shp`, etc., and then writes the `BuildingFootprintWithUBID` ESRI Shapefile as output, viz., `BuildingFootprintWithUBID.dbf`, `BuildingFootprintWithUBID.shp`, etc.

For more information, see the wiki page for the [`append2shp`](https://github.com/pnnl/buildingid/wiki/append2shp) command.

### Using the `shp2csv` and `append2csv` commands

1. Install the `pnnl-buildingid` package by following the [installation guide](https://github.com/pnnl/buildingid#install).
2. Run the `shp2csv` and `append2csv` commands:
```bash
buildingid shp2csv --reader-projection="esri:102643" --reader-projection-preserve-units Basemap2_201901091618587491/BuildingFootprint | buildingid append2csv > BuildingFootprint.out.csv 2> BuildingFootprint.err.csv
```

The above command reads the `Basemap2_201901091618587491/BuildingFootprint` ESRI Shapefile as input, viz., `BuildingFootprint.dbf`, `BuildingFootprint.shp`, etc., and then writes the `BuildingFootprint.out.csv` and `BuildingFootprint.err.csv` CSV files as output.

For more information, see the wiki pages for the [`shp2csv`](https://github.com/pnnl/buildingid/wiki/shp2csv) and [`append2csv`](https://github.com/pnnl/buildingid/wiki/append2csv) commands.
