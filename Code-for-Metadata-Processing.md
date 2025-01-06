The following code processes the metadata CSV file to extract key columns and remove duplicates:
- Upload the SraRunTable that was downloaded from NCBI portal. After running this code, it will generate a meta.csv file.

`data = pd.read_csv("/content/SraRunTable.csv")
metadata = data[['Sample Name', 'source_name', 'pathology']]
metadata_deduplicated = metadata.drop_duplicates(subset='Sample Name', keep='first')
metadata_deduplicated.to_csv("/content/meta.csv", index=False)`

- After splitting the datasets and generating the metadata, download the files.
