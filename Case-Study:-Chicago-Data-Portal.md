The [City of Chicago's open data portal](https://data.cityofchicago.org) hosts a dataset of building footprints for buildings in Chicago, IL, which can be exported in a variety of data formats, including comma-separated values (CSV).

The web page for the "Building Footprints (current)" dataset is https://data.cityofchicago.org/Buildings/Building-Footprints-current-/hz9b-7nh8.

The CSV file for the "Building Footprints (current)" dataset is https://data.cityofchicago.org/api/views/syp8-uezg/rows.csv?accessType=DOWNLOAD.
The CSV file is downloaded by clicking the "EXPORT" button, followed by the "CSV" hyperlink.

To assign UBIDs to the records in the CSV file:

1. Install the `pnnl-buildingid` package by following the [installation guide](https://github.com/pnnl/buildingid#install).
2. Run the `append2csv` command:
```bash
buildingid append2csv < rows.csv > rows.out.csv 2> rows.err.csv
```

The above command reads the `rows.csv` file as input and then writes the `rows.out.csv` and `rows.err.csv` files as output.

For more information, see the wiki page for the [`append2csv`](https://github.com/pnnl/buildingid/wiki/append2csv) command.
