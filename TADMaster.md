The full TADMaster suite allows you to upload your chromosome contact data in a variety of input formats, select normalization methods to apply to your data, select methods to identify TADs, and visualize the results.

<h3>
Step 1: Input
</h3>
![image summary](http://biomlearn.uccs.edu/static/image/input.jpg)
<hr>
Complete the fields with the required information:
| Field	|  Description	| Default |
| --- | --- |--- |
| Input Reference Genome file |	A reference genome file having extension. fa, .mfa, .fna or similar. For example human genome(GRCh37/hg19) | NA |
|Output Directory |	The output directory path to output the script	| NA |
|Choose tool to use | Two options are made available for indexing. Select `bwa- Burrows-Wheeler alignment` or `Bowtie2`.|bwa |
|Binary file |	Browse and select the binary file for the chosen tool,<br> `bwa`: Select the `bwa` binary you compiled from bwa-* directory.<br> `Bowtie2`: Select the` bowtie2-build` indexer from the bowtie2-* directory|NA |
|Number of threads |	Specify the number of cores to use for multithreading. <br> This Option is available only for the bowtie2-build indexer. Specify the number of threads to use for this task. More threads means less processing time taken.|	3 |
|Execute |	This button generates a shell script (.sh) that is executed automatically for Linux/Mac OS users.. | |	

*See a Sc
<h3>
Normalization
</h3>

![image summary](http://biomlearn.uccs.edu/static/image/norm.jpg)

<h3>
Methods
</h3>

![image summary](http://biomlearn.uccs.edu/static/image/methods.jpg)

<h3>
Review
</h3>

![image summary](http://biomlearn.uccs.edu/static/image/review.jpg)
