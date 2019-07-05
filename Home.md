# InserTag

## Introduction 
 InserTag is devised to generate non-reference insertion structural variants in human genomes. As the long non-reference sequences are not captured in a single short-read and are not straightforward to be assembled, we used strand-specific local de novo assembly primarily to assemble partial boundary sequences including the breakpoints and then to trace the insertion segments in-between the two boundary sequences from other assembled genomes, such as non-human primate genomes and other human genomes. 

## Three steps 
 ### (1) Discovery step

 ### (2) Tracing step 

 ### (3) Genotyping step 

## External installations
- BLAT 
- Samtools
- Bedtools
-Velvet
-VCFtools

## BioPerl modules
- use lib “$ENV{HOME}/insertag”
- Pod::Usage
- Geopt::Long
- Bio::DB::Sam
- Bio::Seq
- Bio::SeqIO
- Time::Piece

## External files 
- Reference sequences
- Tracing sequences 
