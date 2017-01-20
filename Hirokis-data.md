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