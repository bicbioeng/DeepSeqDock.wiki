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

![image1](https://github.com/user-attachments/assets/1be8ad63-bf51-4341-a2b9-6484fed558b4)


**Step 2. Search for RNA-seq Count Matrices**

* Once datasets are found, check their descriptions for mentions of:
  * RNA count matrices.
* Prioritize datasets that provide data split into train, validation, and test sets or can be manually split with more data.
* Click on “Download RNA-seq counts”.

![image2](https://github.com/user-attachments/assets/180c48a0-6446-4fbd-b2e4-c3a3430188fd)


**Step 3. Download RNA-seq Count Data**

* Navigate to the dataset of interest on NCBI.
* Right click on “Series RNA-seq raw counts matrix” - eg: GSE255982_raw_counts_GRCh38.p13_NCBI.tsv.gz and **Copy the link address**.
   _Typically, files are provided in TSV or CSV formats._
<img width="1429" alt="image3" src="https://github.com/user-attachments/assets/38db7120-3ab8-4178-92f1-61f186cf81a3" />

<img width="1426" alt="image_new" src="https://github.com/user-attachments/assets/b17de134-e0a9-46df-8769-93baba0211d8" />


From the above image, get the link address. 

Paste the link in the **Google Colab** below to generate the **train, test and valid datasets**. It will automatically generate the datasets after pasting the link and download the files. 

https://colab.research.google.com/drive/1NDlcsrmZRJ5qJrxms0MmJtbsg5U6S2JW?usp=sharing


**Step 4. Download SRA Run Selector for Metadata**
* On the main page, find the **SRA Run Selector** button in the bottom of the page.
* We need this to export metadata:
  * This file will contain details like sample names, source names, and pathology.

![image4](https://github.com/user-attachments/assets/9917d145-811c-48df-be69-758641ec0539)



After clicking the SRA Run Selector button, the below webpage opens and click on the **Metadata** to download the SRARunTable, which will be later used to generate the meta.csv file.


![image5](https://github.com/user-attachments/assets/ee2054ec-bd17-4568-b8f7-f11ca3bfa3db)




