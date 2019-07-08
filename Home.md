# InserTag

 InserTag is devised to discover non-reference insertion structural variants in human genomes. As the long non-reference sequences are generally not captured in a single short-read and are not straightforward to be assembled, we used strand-specific local de novo assembly to assemble partial boundary sequences and then to infer the insertion segments in-between the two boundary sequences from other assembled genomes, such as non-human primate genomes and other human genomes. InserTag is composed of three steps, including discovery, tracing and genotyping. 

## Three steps 
 ### (1) Discovery step
A set of discordant paired-end reads is collected and then clustered into a local set, separately for each strand. From each local set, contigs are generated, called "insertion-tags", using de novo assembly, Velvet. Insertion-tags consist of local reference sequences, breakpoints and partial insertion sequences. Two insertion-tags from opposite strands are paired within two standard deviation of the mean insert length. Putative insertion segments are in-between these paired insertion-tags.

 ### (2) Tracing step 
Full sequences of insertion segments within the paired insertion-tags are traced in non-human primate genomes or other human genome assemblies. 

 ### (3) Genotyping step 
Genotypes of catalogued insertion variants are computed from other sample genomes. 