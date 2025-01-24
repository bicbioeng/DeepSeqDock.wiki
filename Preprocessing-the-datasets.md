**Step 1: Code for Splitting RNA-seq Datasets**

In the NCBI Use Case, **Step 3**- After copying the link address, paste the link address in the google colab below to generate the train, test and valid datasets:
It will automatically download the files.

**NOTE: ENSURE THAT THE DOWNLOADED RNA-SEQ DATASETS CONTAINS ONLY ENTRIES WHERE THE COUNT VALUES ARE GREATER THAN 10. THIS FILTERING STEP IS ESSENTIAL BECAUSE WE NEED SUFFICIENT DATA TO GENERATE TRAIN, TEST, AND VALIDATION FILES FOR DOWNSTREAM ANALYSIS.**

Google Colab: 
https://colab.research.google.com/drive/1NDlcsrmZRJ5qJrxms0MmJtbsg5U6S2JW?usp=sharing

```python
import os
import pandas as pd
from pathlib import Path
from sklearn.model_selection import train_test_split
import gzip
import requests
import shutil
from google.colab import files


def download_file(url, output_dir):
    """
    Download a file from the given URL and clean the filename.
    """
    filename = url.split("/")[-1].split("&file=")[-1]
    filepath = os.path.join(output_dir, filename)

    # Download the file
    response = requests.get(url, stream=True)
    with open(filepath, "wb") as file:
        for chunk in response.iter_content(chunk_size=1024):
            file.write(chunk)
    print(f"Downloaded file: {filepath}")
    return filepath

def decompress_gz_file(gz_file):
    """
    Decompress a .gz file and save it with the original name without the .gz extension.
    """
    decompressed_file = gz_file[:-3]  # Remove .gz extension
    with gzip.open(gz_file, 'rb') as f_in:
        with open(decompressed_file, 'wb') as f_out:
            f_out.write(f_in.read())
    print(f"Decompressed file: {decompressed_file}")
    return decompressed_file

def split_train_test(data, output_dir):
    """
    Split data into train, validation, and test sets and save them as CSV files.
    """
    try:
        train_data, temp_data = train_test_split(data, test_size=0.4, random_state=42)  # 60% train, 40% temp
        valid_data, test_data = train_test_split(temp_data, test_size=0.5, random_state=42)  # 20% valid, 20% test

        # Save the datasets
        train_data.to_csv(f"{output_dir}/train.csv")
        valid_data.to_csv(f"{output_dir}/valid.csv")
        test_data.to_csv(f"{output_dir}/test.csv")

        print(f"Data split and saved in {output_dir}")
        return True
    except Exception as e:
        print(f"Error during data splitting: {e}")
        return False

def transpose_header_with_first_column(df):
    """
    Transpose the header row with the first column in a Pandas DataFrame.
    """
    try:
        df = df.set_index(df.columns[0])  # Set the first column as the index
        df = df.transpose()  # Transpose the DataFrame
        return df
    except Exception as e:
        print(f"Error during transposing: {e}")
        return None

def create_dir_from_filename(file_path):
    """
    Create a clean directory based on the filename (e.g., GSE254205_train_test_valid).
    """
    try:
        # Extract the base name (e.g., GSE254205)
        base_name = Path(file_path).stem.split("_")[0]
        dir_path = Path(file_path).parent / f"{base_name}_train_test_valid"  # Add suffix
        os.makedirs(dir_path, exist_ok=True)  # Create directory if it doesn't exist
        print(f"Directory created: {dir_path}")
        return str(dir_path)
    except Exception as e:
        print(f"Error creating directory: {e}")
        return None

def process_tsv_file(file_path):
    """
    Process a single TSV file: Transpose, split, and save datasets.
    """
    try:
        # Create output directory
        output_dir = create_dir_from_filename(file_path)
        if not output_dir:
            return False

        # Load and process the data
        data = pd.read_csv(file_path, sep="\t")
        transposed_data = transpose_header_with_first_column(data)
        if transposed_data is None:
            return False

        # Split and save datasets
        return split_train_test(transposed_data, output_dir)
    except Exception as e:
        print(f"Error processing file {file_path}: {e}")
        return False

def clean_up_files(files_to_delete):
    """
    Delete unwanted files from the system.
    """
    for file in files_to_delete:
        try:
            os.remove(file)
            print(f"Deleted file: {file}")
        except FileNotFoundError:
            print(f"File not found, could not delete: {file}")
        except Exception as e:
            print(f"Error deleting file {file}: {e}")

def process_multiple_urls(urls, output_directory):
    """
    Process multiple URLs: Download, decompress, process, and clean up.
    """
    os.makedirs(output_directory, exist_ok=True)

    for url in urls:
        print(f"Processing URL: {url}")

        # Step 1: Download the file
        downloaded_file = download_file(url, output_directory)

        # Step 2: Decompress the file
        if downloaded_file.endswith(".gz"):
            decompressed_file = decompress_gz_file(downloaded_file)
        else:
            decompressed_file = downloaded_file

        # Step 3: Process the TSV file
        process_tsv_file(decompressed_file)

        # Step 4: Clean up unwanted files
        clean_up_files([downloaded_file, decompressed_file])


def compress_and_download(output_directory):
    """
    Compress the entire output directory into a single ZIP file and download it.
    """
    try:
        # Path for the ZIP file
        zip_file = f"{output_directory}.zip"

        # Compress the directory
        shutil.make_archive(output_directory, 'zip', output_directory)
        print(f"Compressed output directory: {zip_file}")

        # Download the ZIP file
        files.download(zip_file)
        print(f"Downloaded zip file: {zip_file}")
    except Exception as e:
        print(f"Error during compression or download: {e}")


**Please paste your URLS here below :**

# Example Usage
if __name__ == "__main__":
    # List of URLs to process
    urls = [
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE190187&format=file&file=GSE190187_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE190185&format=file&file=GSE190185_raw_counts_GRCh38.p13_NCBI.tsv.gz",
    ]

    # Define the output directory
    output_directory = "/content/output_files"

    # Process all URLs
    process_multiple_urls(urls, output_directory)
    compress_and_download(output_directory)


```


**Step 2:  Code for Metadata Processing**

The following code processes the metadata CSV file to extract key columns and remove duplicates:
Upload the **SraRunTable** that was downloaded from NCBI portal in the colab. After running the code below, it will generate a meta.csv file.

**NOTE: "CATEGORIES" REFERS TO THE VALUES PRESENT IN THE HEADER ROW NAMES OF THE SRARunTable, such as tisse, cell_type, cell_line, treatment, and other similar attributes.**

**Categories should have multiple values and not similar value.**

```python

data = pd.read_csv("/content/SraRunTable.csv")
metadata = data[['Sample Name', 'source_name', 'CATEGORIES']]
metadata_deduplicated = metadata.drop_duplicates(subset='Sample Name', keep='first')
metadata_deduplicated.to_csv("/content/meta.csv", index=False)

```

Download the meta.csv file. 