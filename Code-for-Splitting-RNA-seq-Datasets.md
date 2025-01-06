The following Python code splits RNA count matrices into train, validation, and test sets in google colab.
`https://colab.research.google.com/drive/1bGoGW1E55PTRaNJwtCSXvCsAf_0EhORn?usp=sharing`
  - Upload the .tsv RNA count matrix file in the google colab that was downloaded from the NCBI portal.  


_from sklearn.model_selection import train_test_split_
_import os_
_from pathlib import Path_
_import pandas as pd_
_def split_train_test(data, dir):_
   _try:_
       _# Split the data into train, validation, and test sets_
       _train_data, temp_data = train_test_split(data, test_size=0.4, random_state=42)  # 60% train, 40% temp_
       _valid_data, test_data = train_test_split(temp_data, test_size=0.5, random_state=42)  # 20% valid, 20% test_


       _# Save the splits to CSV files_
       _train_data.to_csv(f"{dir}/train.csv")_
       _valid_data.to_csv(f"{dir}/valid.csv")_
       _test_data.to_csv(f"{dir}/test.csv")_


       _return True_
   _except:_
       _return False_


_def transpose_header_with_first_column(df):_
   _"""_
   _Transpose the header row with the first column in a Pandas DataFrame._


   _Parameters:_
   _df (pd.DataFrame): Input DataFrame with the first column to be transposed as the header._


   _Returns:_
   _pd.DataFrame: Transposed DataFrame._
   _"""_
   _# Step 1: Set the first column as the index_
   _df = df.set_index(df.columns[0])_


   _# Step 2: Transpose the DataFrame_
   _df = df.transpose()_


   _# Step 3: Reset the index (optional)_
   _# df = df.reset_index()_


   _return df_




_def create_dir_from_filename(file_path):_
   _"""_
   _Extract the filename from a file path and create a directory with the filename._


   _Parameters:_
   _file_path (str): The full file path._


   _Returns:_
   _str: The path of the created directory._
   _"""_
   _# Extract the filename without extension_
   _filename = Path(file_path).stem  # Extract the name without the file extension_


   _# Define the new directory path_
   _dir_path = Path(file_path).parent / filename_


   _# Create the directory_
   _try:_
       _os.makedirs(dir_path, exist_ok=True)  # Will not raise an error if the directory already exists_
       _print(f"Directory '{dir_path}' created successfully!")_
   _except Exception as e:_
       _print(f"Error creating directory: {e}")_


   _return str(dir_path)_


_def process_tsv_file(file_path):_
   _file_dir = create_dir_from_filename(file_path)_
   _data =  pd.read_csv(file_path, sep="\t")_
   _transposed_data = transpose_header_with_first_column(data)_
   _data_splitted = split_train_test(transposed_data, file_dir)_
   _return data_splitted_




_def process_tsv_files(file_paths):_
   _for file_path in file_paths:_
       _data_processed = process_tsv_file(file_path)_
       _if data_processed:_
           _print(f"Data processed for file{file_path}")_
       _else:_
           _print(f"Data not processed for file{file_path}")_


Example Usage:
* After running the code below, it will generate train.csv, test.csv, meta.csv files.

_process_tsv_files(["/content/GSE226901_raw_counts_GRCh38.p13_NCBI.tsv"])_




