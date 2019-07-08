## Input file
* BAM formatted files of paired-end reads sequencing 

### [1] Sort BAM by the name of reads
* Most of BAM-formatted files are sorted by the genomic coordinates, including the 1000 genomes project. To efficiently run local de novo assembly in following steps, InserTag requires BAM files which are sorted by the name of the reads. We recommend to use name sorting function of Samtools. If users have name-sorted BAM files, this step could be skipped. 
* Run: samtools sort [input.bam] > [output.bam] 
* `samtools sort sample.bam > sample.bam.namesorted`

### [2] Convert name-sorted BAM to OABED
* Paired-end reads (PERs) could be anchored to the reference genome and existence of overhang reads within certain distance from the anchoring reads are guaranteed, regardless of mapping status of the overhang reads. To efficiently manipulate mapping information of PERs, we benchmarked BED format and generated one-end anchored BED (OABED) format. In OABED, mapping information of anchored reads are followed by those of overhang reads. Discordant or soft-clipped PERs are first extracted and converted to OABED. 
* Run: bamToOabed -b [name-sorted BAM] -m [length of unmapped portion of soft-clipping] -d [range threshold for discordancy] -q [minimum quality score of anchored reads] 
* `bamToOabed -b sample.bam.namesorted -m 30 -d 1000 -q 10 > sample.oabed`

### [3] Preprocess of OABED

### [4] Cluster OABED by the anchored reads

### [5] Local de-novo assembly of the OABED

### [6] Collect properly assembled contigs

### [7] Local reference masking of the contigs

### [8] Insertion-tags in VCF format

### [9] Paring insertion-tags

### [10] Tracing insertion-tags  

### [11] Genotyping paired insertion-tags

