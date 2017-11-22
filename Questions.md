
Name: _______________________________________    Student Number: _____________________________________________


#16S Tutorial Questions

###Browsing Data
Question 1: Based on the _Source_ column of map.txt, how many samples are from each of the "BZ" and "CJS" source facilities?  (Change to Wild type vs KO)

&nbsp;

&nbsp;


Question 2: How many reads are in each fastq file in the fastq folder? Note that the raw reads are in FASTQ format.  
  
&nbsp;

&nbsp;
  
  
Question 3: Why isn't the number of FASTQ files in the fastq folder equal to the number of samples?  
  
&nbsp;

&nbsp;
  
### Stitching paired-end reads  
Question 4: What percent of reads were successfully stitched for sample 40CMK6WT?  (Change to 75CMK8KO)
  
&nbsp;

&nbsp;
  
#### Filtering reads by quality and length  
Question 5: How many of sample 36CMK6WT's reads were filtered out for not containing a match to the forward primer (which is the default setting in this case)?  (Change to 75CMK8KO)
  
&nbsp;

&nbsp;
  
#### Conversion to FASTA and removal of chimeric reads  
Question 6: Based on the output in "chimera\_filter\_log.txt", what is the mean number of chimera calls per sample? What is the mean percent of reads retained after this step ("nonChimeraCallsPercent" column)?
&nbsp;

&nbsp;
  
Question 7: What percent of stitched reads was retained for sample 75CMK8KO after **all** the filtering steps (HINT: you'll need to compare the original number of reads to the number of reads output by chimera_filter.pl)?  
  
&nbsp;

&nbsp;
  
### Run open-reference OTU picking pipeline  
  
#### Rarify reads  
Question 8: What is the read depth for sample "75CMK8KO"?  
  
&nbsp;

&nbsp; 
  
### Using STAMP to test for particular differences  
Question 9: Look at the barplot for "g__[Ruminococcus]" and save it to a file. 

&nbsp;

&nbsp; 
