VirGenA is a reference guided assembler of highly variable viral genomes, based on iterative mapping and de novo reassembling of highly variable regions, which can handle with distant reference sequence due to specially designed read mapper. VirGenA can separate mixtures of strains of different intraspecies genetic groups (genotypes, subtypes, clades, etc.) and assemble a separate consensus sequence for each group in a mixture.  

If provided with multiple sequence alignment (MSA) of target references VirGenA selects optimal reference set, sorts reads to selected references and outputs consensus sequences corresponding to these references. For each consensus sequence the multiple sequence alignment of its constituent reads is printed in BAM format. 

If no MSA provided, VirGenA works in single-reference mode and use user-provided reference. 

Multi-fragment references are supported in single-reference mode.

You can use VirGenA for full genome assembly or just to find optimal reference set for given fastq files with Illumina paired end reads. 

# Assembly

To run the assembler type java -cp "path to VirGenA.jar" RefBasedAssembler "path to config file".  
Configuration is explained [here](https://github.com/gFedonin/VirGenA/wiki/Configuration).

If you need to process multiple files (several clinical samples) with same algorithm parameters you can use a convenience script:
java -cp "path to VirGenA.jar" MassRefBasedAssembler [Options]  
For options explanation run it with no parameters.

# Reference selection (genotyping)

You can genotype your sample(s) by performing reference selection procedure with siutable MSA of reference set, containing sequences of different intraspecies genetic groups (genotypes, subtypes, clades, etc.).

To run the reference selector type java -cp "path to VirGenA.jar" ReferenceFinder "path to config file".  
Configuration is explained [here](https://github.com/gFedonin/VirGenA/wiki/Configuration).

If you need to process multiple files (several samples) with same algorithm parameters you can use a convenience script:
java -cp "path to VirGenA.jar" MassReferenceFinder [Options]  
For options explanation run it with no parameters.

# Random model creation
Both for reference selection and reference based assembly you will need to provide random k-mer score model for read localization on given or selected referece sequence(s) and/or multiple sequence alignment (MSA) of multiple references (reference dictionary).

Valid random models for HIV are provided in the distribution. You can generate your own models using RandomModelBuilder class of VirGenA.jar. Along with the path to your reference sequence (or MSA), you will need to set _k_ value, _order_ of Markov model and _hit ratio_, desired number of random reads to generate with Markov model, read length range and interpolation step. To estimate k-mer score distribution we need to generate many random reads of all possible lengths and compute k-mer scores. Since such computations are time consuming, linear interpolation is used: given number of reads are generated with minimal length then with mininmal length + step etc., up to maximal length.

To run RandomModelBuilder type: java -cp "path to VirGenA.jar" RandomModelBuilder [Options]
For options explanation run it with no parameters.

Random models for one sequence and for MSA are different models! You need both for reference selection. Strictly speaking model depends from the reference sequence, so you need new model for every new reference, but k-mer frequences in different references of one species are very similar, so you can use model built using one sequence for all samples (model for HIV which built using HXB2 sequence is provided in the distribution).

See our paper to understand k-mer score computation algorithm or use default values for _k_, _order_ and _hit ratio_. 

# Scaffolding using SSPACE

To run SSPACE on some VieGenA assembly you need:
1) download https://github.com/nsoranzo/sspace_basic
2) download https://github.com/gFedonin/VirGenA/blob/master/bin/GenerateTabFile.class and place it in the directory with VirGenA.jar
3) run "java -cp ./VirGenA.jar:. GenerateTabFile" and follow the usage instructions. You'll need to provide path to VirGenA assembly folder and path the valid VirGenA config file. In the output folder you should expect 3 files: a TAB file, a LIB file containing absolute path to the TAB file and a FASTA file with all contigs produced by VirGenA having name ending with "_contig.fasta".
4) run SSPACE using generated LIB file with contig extension option switched off: "perl pathToSSPACE/SSPACE_Basic_v2.0.pl -l pathToLibFile.lib -s pathToContigs.fasta -x 0"


