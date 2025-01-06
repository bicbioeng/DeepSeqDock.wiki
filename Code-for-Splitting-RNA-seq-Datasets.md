The following Python code splits RNA count matrices into train, validation, and test sets in google colab.
`https://colab.research.google.com/drive/1bGoGW1E55PTRaNJwtCSXvCsAf_0EhORn?usp=sharing`
  - Upload the .tsv RNA count matrix file in the google colab that was downloaded from the NCBI portal.  


***



Here is the sample code for splitting the datasets: 

from sklearn.model_selection import train_test_split
import os
from pathlib import Path
import pandas as pd
def split_train_test(data, dir):
   try:
       # Split the data into train, validation, and test sets
       train_data, temp_data = train_test_split(data, test_size=0.4, random_state=42)  # 60% train, 40% temp
       valid_data, test_data = train_test_split(temp_data, test_size=0.5, random_state=42)  # 20% valid, 20% test


       # Save the splits to CSV files
       train_data.to_csv(f"{dir}/train.csv")
       valid_data.to_csv(f"{dir}/valid.csv")
       test_data.to_csv(f"{dir}/test.csv")


       return True
   except:
       return False


def transpose_header_with_first_column(df):
   """
   Transpose the header row with the first column in a Pandas DataFrame.


   Parameters:
   df (pd.DataFrame): Input DataFrame with the first column to be transposed as the header.


   Returns:
   pd.DataFrame: Transposed DataFrame.
   """
   # Step 1: Set the first column as the index
   df = df.set_index(df.columns[0])


   # Step 2: Transpose the DataFrame
   df = df.transpose()


   # Step 3: Reset the index (optional)
   # df = df.reset_index()


   return df




def create_dir_from_filename(file_path):
   """
   Extract the filename from a file path and create a directory with the filename.


   Parameters:
   file_path (str): The full file path.


   Returns:
   str: The path of the created directory.
   """
   # Extract the filename without extension
   filename = Path(file_path).stem  # Extract the name without the file extension


   # Define the new directory path
   dir_path = Path(file_path).parent / filename


   # Create the directory
   try:
       os.makedirs(dir_path, exist_ok=True)  # Will not raise an error if the directory already exists
       print(f"Directory '{dir_path}' created successfully!")
   except Exception as e:
       print(f"Error creating directory: {e}")


   return str(dir_path)


def process_tsv_file(file_path):
   file_dir = create_dir_from_filename(file_path)
   data =  pd.read_csv(file_path, sep="\t")
   transposed_data = transpose_header_with_first_column(data)
   data_splitted = split_train_test(transposed_data, file_dir)
   return data_splitted




def process_tsv_files(file_paths):
   for file_path in file_paths:
       data_processed = process_tsv_file(file_path)
       if data_processed:
           print(f"Data processed for file{file_path}")
       else:
           print(f"Data not processed for file{file_path}")

***



Example Usage:
After running the code below, it will generate train.csv, test.csv, meta.csv files.


process_tsv_files(["/content/GSE226901_raw_counts_GRCh38.p13_NCBI.tsv"])