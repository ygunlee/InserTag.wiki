# InserTag

 InserTag is devised to generate non-reference insertion structural variants in human genomes. As the long non-reference sequences are not captured in a single short-read and are not straightforward to be assembled, we used strand-specific local de novo assembly primarily to assemble partial boundary sequences including the breakpoints and then to trace the insertion segments in-between the two boundary sequences from other assembled genomes, such as non-human primate genomes and other human genomes. 

## Three steps 
 ### (1) Discovery step
A set of discordant paired-end reads is collected and then clustered into a local set, separately for each strand. From each local set, contigs are generated, called "insertion-tags", using de novo assembly, Velvet. Insertion-tags consist of local reference sequences, breakpoints and partial insertion sequences. Two insertion-tags from opposite strands are paired within two standard deviation of the mean insert length. Putative insertion segments are in-between these paired insertion-tags.

 ### (2) Tracing step 

 ### (3) Genotyping step 