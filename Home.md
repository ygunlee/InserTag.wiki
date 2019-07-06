# InserTag

## Introduction 
 InserTag is devised to generate non-reference insertion structural variants in human genomes. As the long non-reference sequences are not captured in a single short-read and are not straightforward to be assembled, we used strand-specific local de novo assembly primarily to assemble partial boundary sequences including the breakpoints and then to trace the insertion segments in-between the two boundary sequences from other assembled genomes, such as non-human primate genomes and other human genomes. 

## Three steps 
 ### (1) Discovery step

 ### (2) Tracing step 

 ### (3) Genotyping step 

## Installation 
 InserTag is written in Perl and consists of number of scripts, requiring BioPerl modules, external tools, or InserTag modules. To install and run InserTag completely, one needs to download all the files and they should be available to script files. 

 ### (1) Install external dependencies 
  #### (1)-1 BLAT
  #### (1)-2 Samtools
  #### (1)-3 Bedtools 
  #### (1)-4 Velvet 
  #### (1)-5 VCFtools 

 ### (2) Install InserTag moudles 
  #### (2)-1 BLAT.pm
  #### (2)-2 TOOLS.pm
  #### (2)-3 INSERTAG.pm 

 ### (3) Install Perl/BioPerl modules 
  #### (3)-1 Pod::Usage
  #### (3)-2 Getopt::Long
  #### (3)-3 Time::Piece
  #### (3)-4 Bio::Seq
  #### (3)-5 Bio::SeqIO
  #### (3)-6 Bio::DB::Sam 

 ### (4) External files 
  #### (4)-1 Reference sequences 
  #### (4)-2 Tracing sequences 
