## Installation 
 InserTag is written in Perl and consists of number of scripts. Each script depends on a number of BioPerl modules, external tools, or InserTag modules. To run InserTag completely, absolute or relative location of the modules should be suggested to the script files. 

 ### (1) Install external dependencies 
  #### (1)-1 BLAT (https://users.soe.ucsc.edu/~kent/src/)
  #### (1)-2 Samtools (http://www.htslib.org/) 
  #### (1)-3 Bedtools (https://bedtools.readthedocs.io/en/latest/)
  #### (1)-4 Velvet (https://www.ebi.ac.uk/~zerbino/velvet/)
  #### (1)-5 VCFtools (http://vcftools.sourceforge.net/)

 ### (2) Install InserTag modules
  These in-house modules are included in the InserTag pakage. 
  User should correct the location for the folders of these modules in each script. 
  From `use lib “$ENV{HOME}/insertag”` 
  To `use lib “your_location_of_insertag_package”`
 Scripts requiring corrections: bamToOabed, callVCF, collapseVCF, localAssembly2, localMask, properAssembly 
  #### (2)-1 BLAT.pm 
  #### (2)-2 TOOLS.pm 
  #### (2)-3 INSERTAG.pm 
 
 ### (3) Install Perl/BioPerl modules 
  We recommend to use “cpan” to install these modules. (https://www.cpan.org/modules/INSTALL.html)
  #### (3)-1 Pod::Usage (https://metacpan.org/pod/Pod::Usage)
  #### (3)-2 Getopt::Long (https://metacpan.org/pod/Getopt::Long)
  #### (3)-3 Time::Piece (https://metacpan.org/pod/Time::Piece) 
  #### (3)-4 Bio::Seq (https://metacpan.org/pod/Bio::Seq)
  #### (3)-5 Bio::SeqIO (https://metacpan.org/pod/Bio::SeqIO)
  #### (3)-6 Bio::DB::Sam (https://metacpan.org/pod/Bio::DB::Sam)
  Installation of Bio::DB::Sam requires modifications (https://stackoverflow.com/questions/25556178/installing-biodbsam-perl-module) 

 ### (4) External files 
  #### (4)-1 Reference sequences 
  Human reference genome : hg19 / GRCh38 
  #### (4)-2 Tracing sequences 
  Non-human primate genomes 
  Other human genome assemblies 
  
