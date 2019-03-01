All algorithm parameters are set in xml configuration file. An example of configuration file "config.xml" is provided in distribution. All parameters are described below.

Some elements contain **"Debug"** flag which switches on and off debug logs of corresponding algorithm parts. Default is false.

In **"OutPath"** element please set path to output directory. All resulting files (assemblies in fasta format, bam files and logs) will be stored there.

**"Reference"** element contains path the reference sequence, which will be used in single reference mode, or as default reference in case no references are selected by reference selection module. Please provide path to the file with your reference sequence in fasta format. Reference can be fragmented.

VirGenA is highly parallel. To use it in multithreaded fashion set **"ThreadNumber"** parameter to desired number of threads. Most time consuming part of computations is read mapping. Reads are mapped in parallel by given number of threads. Each thread maps **"BatchSize"** (default 1000) of reads and terminates. If there are more unmapped reads then new thread is created to map next batch.

## Data description
Paths to two fastq files with Illumina paired reads should be set in **"Data"** xml element of configuration file. You should also provide insertion length of your libriry in the **"InsertionLength"** element. This value will be used for read pair mapping to the reference sequence: mappings in which given reads are mapped father than **"InsertionLength"** from each other will not be considered valid. If you don't know the insertion length, you can set arbitrary large value.

## Reference selection
**"ReferenceSelector"** block corresponds to the reference selection module. You can switch it on and off setting **"Enabled"** element to true or false. In the last case, VirGenA will work in single reference mode, using provided reference sequence. Below all subelements of **"ReferenceSelector"** are described:

* **"UseMajor"** flag tells VirGenA if you wish it to use only the best selected reference (true) or all of them (false). In the last case, in general, you'll get multiple assembly sequences and multiple bam files.

* **"ReferenceMSA"** element contains path to the reference dictionary, from which optimal subset of references will be selected. You should provide path to the multiple sequence alignment of your reference set in fasta format.

* **"PathToVsearch"** should contain valid path to _Vsearch_ binary.

* **"UclustIdentity"** is the threshold used for read clusterization by _Vsearch_. We recomend not to change it. Default 0.95.

* **"MinReadLength"** is the threshold on the length of reads used for reference selection. Shorter reads will be ignored. Default 50.

* **"MinContigLength"** is the minimal length of the contig which can contribute to reference selection. Default 1000.

* **"Delta"** is the threshold on the minimal distance between two references in the selected reference set. Default 0.05.

* **"MaxNongreedyComponentNumber"** is the maximal number of components _N_ for which VirGenA will try to find optimal reference set by full enumeration of all sets of size _N_ from the reference dictionary. If more components are detected, the greedy algorithm will be used to select references.

* **"MapperToMSA"** block cofigures read mapper which is used to quickly localize reads on multiple sequence alignment of reference sequences. To be localized on MSA k-mer based score of read is computed and corresponding p-value is compared with the thresold provided in **"pValue"** element. Here you need to provide **"K"** and **"IndelToleranceThreshold"**, which controls the relative length of indels allowed during the alignment. To convert k-mer scores to p-values VirGenA needs random model, which is generated every time you run VirGenA. You need to provide the model parameters in **"RandomModelParameters"** element: **"Order"** is the model's order, **"ReadNum"** is the number of reads to generate for the model (you need more than 1/**"pValue"**). Random reads with length starting from minimal read length in given fastq files and up to maximal read length will be generated with the increment equalt to **"Step"**.

* **"Graph"** block configurates overlap graph creation and path finding algorithms, which are used during reference selection process. **"MinReadNumber"** is the minimal number of reads needed to form new graph vertex. Increasing  this number will lead to decrease of sensitivity to low frequency admixtures in the sample. Lower values may lead to overprediction of low frequent components. Default is 5. **"VertexWeight"** is the weight assigned to each vertex used for path finding algorithm. Higher values may potentially lead to increase of sensitivity, but don't change it if don't understand the algorithm. Default is 10. **"SimilarityThreshold"** is the threshold used during vertex filtering process during graph creation. We recomend not to change it. Default is 0.5.

## Mapping of reads to the reference sequence
**"Mapper"** element describes read mapping algorithm used to presicely align reads to given reference. This happends in different parts of assembly process: during feature selection for creating of small contigs from clustered reads, during genome wide consensus building with selected refrence, during reassembly of highly variable regions and for final bam file building. 

Read mapping contains two steps: localization and aligning. Localization is based on computation of k-mer scores, converting it to p-values using random model and compairing obtained p-values with threshold. Localization paramenters have the same meaning as in **"MapperToMSA"** block. Aligning is performed by Smith-Waterman algorithm with linear gaps. Parameters of the alignment algorithm are set in corresponding elements of **"Aligner"** block.

## Consensus sequence building
**"ConsensusBuilder"** block configures algorithm of consensus creation, two iteration of which take place with each selected reference right after references are selected or with user provided reference in single reference mode. Below all subelements of **"ConsensusBuilder"** are described:

* **"IdentityThreshold"** is the threshold on average identity of mapped reads. Consensus regions having average identity lower than the threshold are marked as "having bad alignment quality". Such regions a futher reassembled by greedy algorithm. Default 0.9.

* **"CoverageThreshold"** is the minimal number or reads which should cover consensus position. Regions with lower coverage are also marked as "having bad alignment quality" and reassembled. Default is zero. Increasing this parameter will make consensus positions more relible, but may lead to loosing some low covered regions and short (about read length) highly covered regions flanked by low covered regions. This in turn may lead to breaking longer contigs to smaller ones.

* **"MinTerminationReadsNumber"** is the minimal number of reads meeting reassembling algorithm termination conditions which should be found on current iteration of reasssembling algorithm to treminate it. Default 1. We recomend not to change it.

* **"MinIntersectionLength"** is used only in case when not enough reads were found which meet reassembling algorithm termination conditions. In this case greedely constructed sequences from both sides of the cut are aligned to each other (see supplimentary material for the paper). This value is the minimal length of the sequences covered by the alignment. Default 10.

* **"Reassembler"** block configures greedy reassembling algorithm used for regions having bad alignment quality. Only reads having length greater or equal to **"MinReadLength"** are used to _de novo_ assemble these regions. During assembly reads are mapped to anchor sequences flanking the region. Only reads having identity **"IdentityThreshold"** (default 0.9) or greater are used to greedily grow anchor sequences. When **"MinTerminationReadsNumber"** (default 1) reads mapped to both anchors simultaneously are found, the proportion of active read pairs localized to the region and having only one read mapped yet to the total number of active read pairs is computed. The process terminates if this proportion is less than **"PairReadTerminationThreshold"** (default 0.1) and the most frequent insert sequence from terminating reads is contained in at least **"MinTerminatingSequenceCoverage"** (default 0) terminating reads. We recomend not change defaults.

## Postprocessing

If multiple references are selected by VirGenA, when reference based assemblies are built, but before final bam files are generated, obtained references can be postprocessed to delete multiple copies of the same region in different assemblies. This stage is configured in the **"Postprocessor"** element. It can be switched on and off with **"Enabled"** element. **"MinFragmentLength"** sets minimal length of similar fragments to be considered duplicates while **"MinIdentity"** and **"MinFragmentCoverage"** sets minimal blast identity and coverage of these fragments. One of two fragments, which are long and similar enough, in different assemblies is deleted if corresponding fragments in references used for assembly have identity lower than **"MinIdentity"** to each other.