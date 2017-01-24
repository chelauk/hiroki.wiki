Welcome to the hiroki wiki!
# RNAseq

## Here we wish to compare gene expression in “full” and “low” arginine conditions. 
There are two experiments, each with triplicate full and low.
 
* Experiment 327 is samples HO1-6 
* Experiment 337 is samples HO7-12

## PCA and DGE
Establish the similarity or otherwise between the samples and the genes responding to arginine deprivation.

## With regards to PCA 

* group 1 had greater cell
    - absolute arginine depletion rather than deprivation was causing differential gene expression

* group 2 similar in PCA
    - could be a good thing with regards to finding pluripotency markers

## GO-term type analysis 
Hiroki has already looked at some of this but very superficially

 GSEA with gene lists that I will try to find from MSigDB or elsewhere.

## Second group has 16 significantly differentially expressed genes

GSEA
 I then created a ranked list by multiplying the log2Fc by the inverse of
the probability

http://genomespot.blogspot.co.uk/2014/09/data-analysis-step-8-pathway-analysis.html
 

# ChIP-seq

This is the same comparison but for levels of histone 3, lysine 27 acetylation. Initially, it would be good to have a track (UCSC browser) that we can compare to published H3K27ac tracks (eg Encode). If it looks useable we’ll be trying to compare the samples to see if levels of H3K27ac have changed globally and/or at specific locations more than others.

If you remember, there’s a normalisation built in here that requires you to map the reads against both the human and drosophila genomes and then to use the number of drosophila reads to normalise. This is a first for me so I don’t know exactly how to do this but we can work through it. See: http://www.activemotif.com/catalog/1091/chip-normalization https://www.activemotif.com/catalog/1063/chip-seq-spike-in We’ll be looking to produce normalized .wig files for the genome browser and obviously normalized read counts so we can compare the two samples. Does that make sense?

 ## Electronic protocol
cat multiple fastqs to single 
qsub to align to dros and human

'''
 qsub -wd $(pwd -P)/log ~/job_scripts/qsub_scripts/sge_bwa_mem_sambamba_samblaster_4_core.job ~/Scratch/reference/grch38/Homo_sapiens.GRCh38.primary_assembly_fa_and_bwa_index.tar.gz Homo_sapiens.GRCh38.dna.primary_assembly.fa 326-M3-Full-K27ac_R1.fastq.gz 326-M3-Full-K27ac_R2.fastq.gz 326-M3-Full-K27ac $(pwd -P)
'''

'''
qsub -wd $(pwd -P)/log ~/job_scripts/qsub_scripts/sge_bwa_mem_sambamba_samblaster_4_core.job ~/Scratch/reference/dros/dros_ref.tar.gz Drosophila_melanogaster.BDGP6.dna.toplevel.fa 326-M3-Full-K27ac_R1.fastq.gz 326-M3-Full-K27ac_R2.fastq.gz 326-dros $(pwd -P)
'''

'''
qsub -wd $(pwd -P)/log ~/job_scripts/qsub_scripts/sge_sambamba_sort.job 326-M3-Full-K27ac.bam $(pwd -P)
qsub -wd $(pwd -P)/log ~/job_scripts/qsub_scripts/sge_sambamba_filter.job 326-M3-Full-K27ac.sorted.bam $(pwd -P)
'''

'''
picard MarkDuplicates INPUT=326-M3-Full-K27ac.sorted.filtered.bam OUTPUT=326-M3-Full-K27ac.sorted.filtered.rmdup.bam REMOVE_DUPLICATES=true M=Dedup_metrics.txt

'''
### prob should be added to queue

'''
 bedtools genomecov -bg -ibam 326-M3-Full-K27ac.sorted.filtered.rmdup.bam -g ~/Scratch/reference/grch38/Homo_sapiens.GRCh38.dna.primary_assembly.bedtools.genome > 326-M3-Full-K27ac.sorted.filtered.rmdup.cov
'''


## Downsampling

'''
samtools view -h -s 9147.879493 HO13.sorted.filtered.rmdup.bam | samtools view -Sb - > 326-M3-Low-K27ac.sorted.filtered.rmdub.downsample.bam


'''

Basic ChIP-Seq Low Level Data Analysis

Two types of chIP-seq analysis are supported by USeq, static and dynamic. In a static analysis, a chIP sample is compared to an input sample to map your factor of interest's occupancy across the genome under one condition. In a dynamic analysis, one chIP sample is directly compared to another chIP sample. Here one is asking where factor binding has changed. It is a much more biologically meaningful analysis and identifies likely sites of activity rather than simple occupancy. The samples are also better matched and the statistics more accurate.
Align your sequences to a reference genome using your aligner of choice. We recommend using the Novoaligner because of its posterior probability statistics, gapped alignments, and adapter trimming. Include a fasta file containing a fake chromosome called 'chrAdapter' with adapter sequences in all orientations. Reads aligning to the chrAdapter will be removed.
(Optional but recommended) If you are using a non primate sample, align your sequences to human using Bowtie to estimate the level of contaminating human DNA. This should be < 4% of high quality reads.
Run the ChIPSeq application. It parses raw alignment files, removes duplicate reads with the PointDataManipulator, generates ReadCoverage tracks, estimates the peak shift using the PeakShiftFinder, and lastly, runs the MultipleReplicaScanSeqs and the EnrichedRegionMaker to identify ChIP-Seq peaks.
If you need to customize your ChIP-Seq analysis then run the following manually after completing the prior:
Remove duplicate alignments by selecting the best for each start position using the FilterDuplicateAlignments application. A good dataset will contain > 90% unique reads. One with < 50% unique reads likely went through a PCR bottleneck due to insufficient properly sized chIP DNA. In such cases, it is typically better to remake the library using a scaled up chIP prep than to perform additional sequencing. No, a whole genome amplification prior to making your sequencing library is not recommended.
Convert your alignments into binary PointData using the SamParser, ElandParser, NovoalignParser, or the Tag2Point (bed files) application. PointData is used by USeq for subsequent manipulation.
Remove reads that intersect known false positive regions (e.g. satellite repeats) with the FilterPointData application. Satellite repeats can be parsed from UCSC's RepeatMasker tracks.
For visualization purposes, build ReadCoverage hit tracks. These graphs plot the number of reads per million mapped reads that cover every base and are good to examine when evaluating likely binding peaks.
(Optional) If you have replica data, compare the replicas using QCSeqs to calculate a correlation coefficient. These correlation coefficients tend to be on the low side (0.5-0.75 r^2) compared to what is seen with microarrays where probe effect often drives the r^2 values.
Determine the average peak shift, the distance between the plus and minus strand peaks for your chIP-seq data using the PeakShiftFinder application. Remember, you are sequencing the ends of fragments that are centered about a binding region. Thus a bimodal distribution of mapped reads must be corrected by shifting their locations 3' by 1/2 the fragment length. The PeakShiftFinder application works best with full 10 million read datasets with > 50 strong positives. If you are running a preliminary/ low read dataset or the PeakShiftFinder fails, use a peak shift of 75bp and a window size of 200bp in ScanSeqs. Note, given the small insert size sequencing bias, estimating your peak shift based on the size selected DNA is difficult. If you size selected your DNA at 200-400bp, the majority of your library will actually be 200bp. This varies by experiment and is best estimated empirically from the data.
Run MultipleReplicaScanSeqs to window scan your data and calculate a negative binomial p-value using Anders and Huber's DESeq statistics that controls for overdispersion in your data. The Benjamini and Hochberg p-value -> FDR conversion is applied to control for multiple testing. Both FDR and normalized log2 ratio window/ track graph files are created as well as a binary window data file (xxx.swi) for subsequent use by the EnrichedRegionMaker. With some no replica datasets, if the MultipleReplicaScanSeqs fails to return any enriched/ reduced windows try using the old ScanSeqs with it's binomial p-value statistics.
Merge overlapping windows into enriched (or reduced) regions and print several reports using the EnrichedRegionMaker. A good start is to use two thresholds to produce a list of regions with a 1% FDR and a minimal 2x enrichment/ reduction. Use a cutoff of 20 (a -10Log10(0.01) conversion) for the FDR estimation, and 1 for the Log2(Ratio)). If no regions are produced, either relax the thresholds or ask the application to generate the top 10, 100, and 1000 regions using the FDR index.