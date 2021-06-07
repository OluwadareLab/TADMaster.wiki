**The full TADMaster suite allows you to upload your chromosome contact data in a variety of input formats, select normalization methods to apply to your data, select methods to identify TADs, and visualize the results.**

<h3>
Step 1: Input
</h3>

**Complete the fields with the required information to get your job submission started:** You can follow the example below

| Field	|  Description	| Exmaple |
| --- | --- | --- |
| Hi-C Format |	Select the format that your input contact Hi-C data is in. We have provided 5 formats which are .hic, .cool, .h5, Square matrix (NxN), Sparse matrix (three-column) | Select N * N Matrix |
|Title | Provide a title for your job submission | Chr 19 Nature Dixon et al, 2012 mESC Data |
|Chromosome| Our tool can only extract TAD per chromosome. Hence specify the chromosome number for this job. **Number only** | 19 |
|Description|	Provide a brief description for this on. This will be helpful in case you make multiple submission| Chromosome 19 Datasets for the mouse Embrayonic Stem Cell Data from Nature Dixon et al, 2012 under the GEO accession number GSE35156 |
|Email|	Provide the email address where we would send you a notification when your job is completed. Please confirm that the email address you provide is correct| "your email address" |
|Resolution |	Resolution for the input contact matrix  in basepairs. For example 40kb = 40000, 10kb = 10000  | 40000 |

Click on the **_Next Button_** to continue
*An example screenshot is provided below:*

![image summary](http://biomlearn.uccs.edu/static/image/input.png)

<h3>
Step 2: Normalization
</h3>

Select the Normalization Methods you want to be applied to the input data or Alternatively, you can skip normalization if your data is already normalized. For this example, we select the 5 normalization methods Vanilla Coverage (VC) and Iterative correction, and Eigenvector Decomposition (ICE)
Click on the **_Next Button_** to continue

*An example screenshot is provided below:*
![image summary](http://biomlearn.uccs.edu/static/image/normalization.png)

<h3>
Step 3: Method
</h3>

Select the TAD Methods to use for the TAD extraction out of the 12 provided. **Select Atleast 2 methods** 
**Please note:**

Arrowhead: Arrowhead is only compatible with .hic input data type. 
HiCExplorer: HiC Explorer is not compatible with sparse or NxN input data types.

We selected four methods: Armatus, Catch, DI, and Topdom
![image summary](http://biomlearn.uccs.edu/static/image/methods.jpg)

<h3>
Step 4: Review
</h3>

_Instructions_:

* Review all the information and make sure they are correct.
+ Upload your input dataset.
+ Press the Back Button to Go back and make changes to your settings.
+ The form will be automatically submitted once you submit the input data.  

For this example we use [mESC Chromosome 19](http://biomlearn.uccs.edu/static/image/uij.chr19)
![image summary](http://biomlearn.uccs.edu/static/image/review.png)


Finally, you get th submission report:
 ![image summary](http://biomlearn.uccs.edu/static/image/success.png)