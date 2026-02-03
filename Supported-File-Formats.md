### Sequence file formatting

Delphy accepts FASTA and MAPLE files. They need to be aligned, and the metadata line (after the ">") should be "|" delimited. The unique identifier for the sequence should be first. The metadata requires a date in YYYY-MM-DD format. Ideally dates have precision down to the day, but delphy can handle dates with only the year specified (e.g. `2023`) or with the year and month (e.g. `2023-12`); you can also use an arbitrary date range (e.g., `2024-01-13/2025-05-22`). The date should be in the last position.

For example, if the sequence has an id of "12345" and was taken July 13, 2024, and there is no other metadata, the line should read:
```
>12345|2024-07-13
```
and if the sample was taken in Boston, MA, USA the line might read:
```
>12345|USA|MA|Boston|2024-07-13
```
which keeps the id in the first position and the date in the last position. However, this other metadata will be ignored. The means to add this metadata to a Delphy run is by loading a metadata file on the `Customize` tab.  

### Metadata file formatting 
Metadata can be loaded via a .csv or .tsv file. It should have one header row with column names. After the header, there should be one row per sequence. There must be one column named "id", and it should contain the unique identifier for the sequence to match the first part of the fasta file metadata row (e.g., `12345` in the example above).

An example metadata file (compatible with Delphy's [demo FASTA file](https://delphy.fathom.info/ma_sars_cov_2.fasta)) is available at: https://delphy.fathom.info/ma_sars_cov_2.csv 