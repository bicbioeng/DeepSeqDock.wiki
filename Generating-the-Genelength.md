**NOTE: This process of generating genelength is Optional. Necessary only if wish to run all, TPM, GeTMM, or GeVST preprocessing.**

**Step 1: Code to generate the EnsembleId files**

From the **NCBI Use Case** above, Step 4- After downloading the **"Human.GRCh38.p13.annot.tsv.gz"**, upload that file in the google colab. 

Google Colab: 
https://colab.research.google.com/drive/1jbvrAzUqD4CjPlsNshBU0Iydq1EKjpnF?usp=sharing

```python

import pandas as pd
from pybiomart import Server
import os
def get_file_type_by_extension(file_path):
    """
    Returns 'csv' if the file extension is .csv,
    'tsv' if the extension is .tsv, or None otherwise.
    """
    _, extension = os.path.splitext(file_path.lower())
    if extension == '.csv':
        return 'csv'
    elif extension == '.tsv':
        return 'tsv'
    else:
        return None

def extract_ensembl_ids(annotation_file_path):
    "Extract the ensembl ID (ensembl.org) by table annotation NCBI"
    # Replace this list with your ensembl Gene IDs of interest
    if get_file_type_by_extension(annotation_file_path) == 'tsv':
        df = pd.read_csv(annotation_file_path, delimiter="\t")
    elif get_file_type_by_extension(annotation_file_path) == 'csv':
        df = pd.read_csv(annotation_file_path)
    else:
        raise ValueError(f"File '{annotation_file_path}' is not recognized as CSV or TSV.")
    df_filtered_ensembl_ids = df[df['EnsemblGeneID'].notna()]
    return df_filtered_ensembl_ids

def gene_length(annotation_df):
    "Extract the gene length from ensembl.org by matching ensembl ID"
    ensembl_ids = list(annotation_df['EnsemblGeneID'].values)
    chunk_size = 100
    # 1. Connect to the Ensembl BioMart server
    server = Server(host='http://www.ensembl.org')

    # 2. Select the Ensembl Genes mart
    mart = server['ENSEMBL_MART_ENSEMBL']

    # 3. Choose the human gene dataset
    dataset = mart['hsapiens_gene_ensembl']

    results = []
    for start_idx in range(0, len(ensembl_ids), chunk_size):
        # Select the chunk of data
        chunk = ensembl_ids[start_idx:start_idx + chunk_size]
        result_df = dataset.query(
            attributes=[
                "ensembl_gene_id",
                "entrezgene_id",
                "ensembl_transcript_id",
                "transcript_length"
            ],
            filters={
                "link_ensembl_gene_id": chunk,
                "transcript_is_canonical": True
            }
        )
        results.append(result_df)
    results_df = pd.concat(results, ignore_index=True)
    results_df_dedup = results_df.drop_duplicates(subset=["Gene stable ID"], keep="first")
    return results_df_dedup.merge(annotation_df, how='inner', left_on="Gene stable ID", right_on="EnsemblGeneID")


annotation_df = extract_ensembl_ids("Human.GRCh38.p13.annot.tsv")
final_df = gene_length(annotation_df)


final_df.to_csv("final_df.csv", index=False)

```

The above code generates the files with Ensemble ids. The saved file is final_df. 


**Step 2: Code to generate Genelength and train, test, valid count matrix**

Google Colab: 
https://colab.research.google.com/drive/1beB_sdx2Z2-v84U3nXjxithx47CRPLAI?usp=sharing

After generating the final_df.csv file containing a list of EnsemblGeneID, it is necessary to check for any empty EnsemblGeneID entries and remove duplicates from the file.

```python

import pandas as pd

# Load the genelength file
genelength_file_path = '/content/final_df.csv'
genelength_df = pd.read_csv(genelength_file_path)

# Remove rows where EnsemblGeneID is missing
genelength_df_cleaned = genelength_df.dropna(subset=['EnsemblGeneID'])

# Remove duplicate EnsemblGeneID entries, keeping the first occurrence
genelength_df_unique = genelength_df_cleaned.drop_duplicates(subset=['EnsemblGeneID'], keep='first')

# Save the cleaned file with unique EnsemblGeneID
unique_file_path = '/content/genelength_unique.csv'
genelength_df_unique.to_csv(unique_file_path, index=False)

print(f"Cleaned and unique file saved at: {unique_file_path}")

```

* Change the **GeneID** of the count matrix row header with the **EnsembleGeneID**. 


```python

import os
import pandas as pd

# File paths for input
input_files = ['test.csv', 'train.csv', 'valid.csv']
genelength_file_path = '/content/genelength_unique.csv'

# New directory to save the output files
output_dir = 'filtered_files'
os.makedirs(output_dir, exist_ok=True)  # Create the directory if it doesn't exist

# Load genelength.csv
genelength_df = pd.read_csv(genelength_file_path)

# Rename columns for clarity
genelength_df.rename(columns={'GeneID': 'Gene_ID', 'EnsemblGeneID': 'Ensembl_Gene_ID'}, inplace=True)

# Ensure 'Gene_ID' in genelength_df is in the same format
genelength_df['Gene_ID'] = genelength_df['Gene_ID'].astype(str)

# Create a dictionary for faster lookup of Gene_ID to Ensembl_Gene_ID
gene_id_to_ensembl = dict(zip(genelength_df['Gene_ID'], genelength_df['Ensembl_Gene_ID']))

# Process each file
for input_file in input_files:
    # Load the input file
    df = pd.read_csv(input_file)

    # Separate the first column from the rest
    first_column_name = df.columns[0]
    first_column = df[first_column_name]

    # Filter the remaining columns: Keep only those present in the lookup dictionary
    filtered_columns = [col for col in df.columns[1:] if col in gene_id_to_ensembl]

    # Update the DataFrame to include only the first column and filtered columns
    df_filtered = df[[first_column_name] + filtered_columns]

    # Rename matching columns using the lookup dictionary
    updated_columns = [''] + [gene_id_to_ensembl.get(col, col) for col in filtered_columns]
    df_filtered.columns = updated_columns

    # Create the output file path
    output_file = os.path.join(output_dir, input_file)

    # Save the updated and filtered DataFrame to the new directory
    df_filtered.to_csv(output_file, index=False)
    print(f"Filtered and updated file saved at: {output_file}")

```


After completing the above process, new train, test, and valid CSV files will be generated, specifically for TPM, GeTMM or GeVST preprocessing. These new CSV files will also be used for other preprocessing methods.


Now, we only require the "gene" and "med" columns from the genelength table. Below is the code to generate the genelength.csv file with these selected columns.
```python

temp_csv_file = "/content/genelength_cleaned.csv"
final_output_file = "genelength.csv"

# Step 2: Read the CSV file
df = pd.read_csv(temp_csv_file, low_memory=False)

# Step 3: Extract 'GeneID' and 'Length' columns
if 'EnsemblGeneID' in df.columns and 'Length' in df.columns:
    filtered_df = df[['EnsemblGeneID', 'Length']].copy()

    # Ensure 'GeneID' is string and 'Length' remains numeric
    filtered_df['EnsemblGeneID'] = filtered_df['EnsemblGeneID'].astype(str).replace('nan', '')
    filtered_df['Length'] = pd.to_numeric(filtered_df['Length'], errors='coerce')

    # Rename the columns
    filtered_df = filtered_df.rename(columns={"EnsemblGeneID": "gene", "Length": "med"})

    # Step 4: Save to a new CSV file
    filtered_df.to_csv(final_output_file, index=False, quoting = 2)
    print(filtered_df.dtypes)
    print(len(filtered_df))
    print(f"Filtered file saved to '{final_output_file}' with 'gene' as string and 'med' as numeric.")
else:
    print("Error: 'GeneID' or 'Length' column not found in the input file.")

```
