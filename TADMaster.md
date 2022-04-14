**This tool is for users to visualize their existing TAD bed files and chromosome contact data**

***
<h3>
Step 1: Decide Contact Matrix Upload or Not
</h3>

***

<kbd>![image summary](http://biomlearn.uccs.edu/static/image/tadmaster_prompt.png)<kbd>!

**Follow STEP 2A, if you choose No** <br>
**Follow STEP 2B, if choose Yes**

<br>

***
<h3>
Step 2A:  Data Upload with No Contact Matrix 
</h3>
***

| Field	|  Description	| Exmaple |
| --- | --- | --- |
|Title | Provide a title for your job submission |  Example Job Submission Chr4|
|Description|	Provide a brief description for this Submission. This will be helpful in case you make multiple submissions | Example Matrix dataset from 40-42.5Mb region of GM12878 dataset chromosome 4|
|Chromosome| Our tool can only extract TAD per chromosome. Hence specify the chromosome number for this job. **Number only** |4 |
|Email|	Provide the email address where we would send you a notification when your job is completed. Please confirm that the email address you provide is correct(**Optional**)| "your email address" or leave blank |
|Resolution |	Resolution for the input contact matrix in basepairs. For example 40kb = 40000, 10kb = 10000  | 10000 |

Click Next Button to Continue

*An example screenshot is provided below:*

<kbd>![image summary](http://biomlearn.uccs.edu/static/image/no_contact_matrix_upload.png)<kbd>!


***
<h3>
Step 2B: Data Upload with Contact Matrix 
</h3>

***

**Complete the fields with the required information to get your job submission started:** You can follow the example below

| Field	|  Description	| Exmaple |
| --- | --- | --- |
| Hi-C Format |	Select the format that your input contact Hi-C data is in. We have provided 5 formats which are .hic, .cool, .h5, Square matrix (NxN), Sparse matrix (three-column) | Select SPARSE MATRIX |
|Title | Provide a title for your job submission |  Example Job Submission Chr4|
|Description|	Provide a brief description for this Submission. This will be helpful in case you make multiple submissions | Example Matrix dataset from 40-42.5Mb region of GM12878 dataset chromosome 4|
|Chromosome| Our tool can only extract TAD per chromosome. Hence specify the chromosome number for this job. **Number only** |4 |
|Email|	Provide the email address where we would send you a notification when your job is completed. Please confirm that the email address you provide is correct(**Optional**)| "your email address" or leave blank |
|Resolution |	Resolution for the input contact matrix in basepairs. For example 40kb = 40000, 10kb = 10000  | 10000 |
|Contact Matrix| Upload the contact matrix in the format specified |[Download and Upload the Example Dataset provided Here](http://biomlearn.uccs.edu/static/image/GM12878_10kb_Chr4_40Mb_42.5Mb.txt)|

Once you upload the correct dataset, the **tool automatically continues** to the next page.

*An example screenshot is provided below:*

<kbd>![image summary](http://biomlearn.uccs.edu/static/image/analysis_inputpage.png)<kbd>!

***
<h3>
Step 2:  Upload BED file
</h3>

***

Here the user will upload two bed files.  Click on the **_Submit button_** to process the upload.<br>
**_Example Bed Files Upload:_** <br>
[Download Sample BED EXAMPLE1](http://biomlearn.uccs.edu/static/image/bedExample1.bed) |
[Download Sample BED EXAMPLE2](http://biomlearn.uccs.edu/static/image/bedExample2.bed)
<kbd>!![image summary](http://biomlearn.uccs.edu/static/image/bed.jpg)<kbd>!

***
<h3> BED File Formats Accepted </h3>

***

<h3> File Format 1:</h3>
The three fields in each feature line are tab-separated: <br>
1. chrom - name of the chromosome or scaffold. Any valid seq_region_name can be used, and chromosome names can be given with or without the 'chr' prefix. <br>
2. chromStart - Start position of the feature in standard chromosomal coordinates (i.e. first base is 0). <br>
3. chromEnd - End position of the feature in standard chromosomal coordinates <br>

````
chr7	50000	150000
chr7	150000	230000
chr7	230000	320000
chr7	320000	440000
chr7	440000	520000
chr7	520000	730000
chr7	730000	920000
````
***

<h3> File Format 2:</h3>
The first two fields in each feature line are comma-separated: <br>
1. chromStart - Start position of the feature in standard chromosomal coordinates (i.e. first base is 0). <br>
2. chromEnd - End position of the feature in standard chromosomal coordinates <br>

````
50000,150000
150000,230000
230000,320000
320000,440000
440000,520000
520000,730000
730000,920000
````

***

Finally, you get the submission report:
<kbd>!![image summary](http://biomlearn.uccs.edu/static/image/success.jpg?)<kbd>!

***
<h3>
View Result for Submitted Job
</h3>

***

[See the Result for this Submission](http://biomlearn.uccs.edu/TADMaster/visualize_example/505/)

