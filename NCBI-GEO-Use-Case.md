**Step 1 : Searching Data in NCBI**

Website: [NCBI Gene Expression Omnibus (GEO) DataSets](https://www.ncbi.nlm.nih.gov/gds/)
* Access the NCBI GEO DataSets portal.
* Perform a keyword search:
  * Use terms like ALS, Alzheimer, Monkeypox, or brain tumor.
  * Filter for species: Homo Sapiens (human).
* Identify datasets with RNA count matrices:
  * Look for datasets that include RNA-seq count matrices or raw RNA-seq data.
* Select relevant datasets for download.

Here is the image for searching the **Alzheimer** from the NCBI Geo Datasets portal for **Homo sapiens**.
![image1](https://github.com/user-attachments/assets/537f060f-f353-4afd-ac03-313c3ef24377)


**2. Search for RNA-seq Count Matrices**

* Once datasets are found, check their descriptions for mentions of:
  * RNA count matrices.
* Prioritize datasets that provide data split into train, validation, and test sets or can be manually split with more data.
* Click on “Download RNA-seq counts”.

![image2](https://github.com/user-attachments/assets/c71dfe45-8f52-4fb4-8140-54dab40d7bf2)


**3. Download RNA-seq Count Data**

* Navigate to the dataset of interest on NCBI.
* Right click on “Series RNA-seq raw counts matrix” - eg: GSE255982_raw_counts_GRCh38.p13_NCBI.tsv.gz and **Copy the link address**.
   _Typically, files are provided in TSV or CSV formats._

![image3](https://github.com/user-attachments/assets/df779e13-3724-4607-8b0a-1f9218aefe4b)

From the above image, get the link address. 

Paste the link in the **Google Colab** below to generate the **train, test and valid datasets**.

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


# Example Usage
if __name__ == "__main__":
    # List of URLs to process
    urls = [
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE190187&format=file&file=GSE190187_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE190185&format=file&file=GSE190185_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE203019&format=file&file=GSE203019_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE193386&format=file&file=GSE193386_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE199724&format=file&file=GSE199724_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE199715&format=file&file=GSE199715_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE188847&format=file&file=GSE188847_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE197725&format=file&file=GSE197725_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE180793&format=file&file=GSE180793_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE95673&format=file&file=GSE95673_raw_counts_GRCh38.p13_NCBI.tsv.gz",
        "https://www.ncbi.nlm.nih.gov/geo/download/?type=rnaseq_counts&acc=GSE199258&format=file&file=GSE199258_raw_counts_GRCh38.p13_NCBI.tsv.gz"
    ]

    # Define the output directory
    output_directory = "/content/output_files"

    # Process all URLs
    process_multiple_urls(urls, output_directory)
    compress_and_download(output_directory)


```






