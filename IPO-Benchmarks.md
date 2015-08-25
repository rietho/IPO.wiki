The following times were reported in  the original IPO paper for these three [data sets] (https://github.com/glibiseller/IPO/wiki/IPO-DataSets) taken from the papers supplement.


Details|	 Metabolite fingerprinting 	|Lipidomics 	|Central carbon metabolism
---|:---:|:---:|:---:		
training set (n)		|12 		|4 			|6
test set (n) 			|11 		|4 			|6
DoEs peakpicking (n) 		|4 		|3 			|2
DoEs retcor + grouping (n) 		|5 		|5 			|4
time for peakpicking opt	|3.8 h 		|1.5 h 			|0.9 h
time for retcor + grouping opt 	|0.8 h 		|0.7 h 			|0.6 h
overall time 			|4.6 h 		|2.2 h 			|1.5 h

Original paper computer specs:  
Intel(R) Core™ i5 CPU 760 @ 2.80GHz system with 4 GB RAM running Windows 7 32 Bit with R (v3.1.1)
  
Source (Supplement data sets 1,2,3): BMC Bioinformatics 2015, 16:118 doi:10.1186/s12859-015-0562-8 http://www.biomedcentral.com/1471-2105/16/118

----

**Considerations for parallel processing**

Under Windows each newly spawned process or parallel thread will invoke an rscript.exe slave that consumes
around 500 Mbytes memory, hence running 32 threads will require (32x0.5 GByte) or 16 Gbyte RAM total. The parallel efficiency for parts of IPO is quite high with 82%, assuming no read/write overhead. However not all processes within IPO are fully parallelized, the grouping and retention time correction can not be calculated in parallel by XCMS at the moment, see the table above.
