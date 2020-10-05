## Sequence Read Archive (SRA) Submission

The NCBI [Sequence Read Archive (SRA) ](https://www.ncbi.nlm.nih.gov/sra)is the largest publicly available repository of high throughput sequencing data. Here, I present my personal experience of uploading raw sequences on this repository. For more details, I encourage you to consult the [submission portal guide](https://www.ncbi.nlm.nih.gov/sra/docs/submitspfiles/), [quick start guide](https://www.ncbi.nlm.nih.gov/sra/docs/submit/), and [file upload](https://www.ncbi.nlm.nih.gov/sra/docs/submitfiles/) options. 

Before starting the submission, you can prepare your personal information, general information about the project and fundings, and the metadata and sample attribute tables. SRA autosaves everything you provide, so you may leave your submission at any step and come back later to complete it.

The submission steps are as follows:

### Step 1 - Submitter
![](https://github.com/memoll/SRA_upload/blob/main/1.Submitter.png)

### Step 2 - General info
![](https://github.com/memoll/SRA_upload/blob/main/2.GeneralInfo.png)

### Step 3 - Project info 
![](https://github.com/memoll/SRA_upload/blob/main/3a.ProjectInfo.png)
![](https://github.com/memoll/SRA_upload/blob/main/3b.ProjectInfo.png)

### Step 4 - Biosample type
![](https://github.com/memoll/SRA_upload/blob/main/4.BiosampleType.png)

### Step 5 - Biosample attributes
The column titles in this section change depending on the sample type. The fields marked with * are required (copy-paste or upload the .tsv file). If you have more measured attributes other than what is asked in the table or columns with different titles, you may add them to the end of the table. Here, I present examples of two types of samples, metagenome or environmental sample and human sample. 

#### 1. Metagenome or environmental sample:
![](https://github.com/memoll/SRA_upload/blob/main/5a.BiosampleAttributes_metagenome1.png)
![](https://github.com/memoll/SRA_upload/blob/main/5b.BiosampleAttributes_metagenome2.png)
#### 2. Human sample:
![](https://github.com/memoll/SRA_upload/blob/main/5c.BiosampleAttributes_human1.png)
![](https://github.com/memoll/SRA_upload/blob/main/5d.BiosampleAttributes_human2.png)

#### Note:
As requested by SRA, before depositing human data into the public SRA database, make sure that you have consent from the donating individual to make this data available in an unprotected database. For more information, please refer to [dbGaP submission Guide](https://www.ncbi.nlm.nih.gov/sra/docs/submitdbgap).

Human metagenomic studies may contain human sequences and require that the donor provide consent to archive their data in an unprotected database. If you intend to archive human metagenomic sequences in the public SRA database, you may contact [NCBI](sra@ncbi.nlm.nih.gov) prior to submission.

### Step 6 - SRA metadata
In this section, you provide the necessary information related to your metadata. The fields marked with * are required (copy-paste or upload the .tsv file). 

![](https://github.com/memoll/SRA_upload/blob/main/6.SRAMetadata.png)

### Step 7 - Files
There are different ways to upload raw read files. I chose the FTP upload using FileZilla (the free version) since it was the most straightforward. Files should be uploaded in one folder and can be compressed (gzip, bzip2 or in a tar archive), although it is not required. 

First, connect to NCBI through FileZilla:

Host: ftp-private.ncbi.nlm.nih.gov

Username: (_use provided username_)

Password: (_use provided password_)

In the “Remote site” bar, add this manually: uploads/user@email.com_xxxxx (_use provided address_)

Make a new folder in the “uploads” folder, which will be your submission directory where you will transfer all the raw sequences files.
Drag the files from the local site to the new folder on the Remote site (this will take some time, depending on the size of your files and your internet upload speed). It will then take about 10 minutes for uploaded files to become available on SRA.

![](https://github.com/memoll/SRA_upload/blob/main/7.Files.png)

Load the folder and then continue to the next (last) step to review your submission or simply auto-finish it.


Happy submission!

Mona :)

 
