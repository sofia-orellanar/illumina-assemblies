# Novel genome assemblies for tem Eastern Pacific marine gastropods
This repository contains the scripts used to filter reads, estimate genome size and heterozygosity, assemble, and evaluate draft genomes of ten intertidal gastropod species from Pacific Panama. If you use this repository, please cite:

Rebolledo S.O, Alde N, Collin R, Cunha TJ. 2026. **Novel genome assemblies for ten Eastern Pacific marine gastropods**. *Scientific Data* (in prep). DOI: TBD

The assemblies were built from 150 bp Illumina paired-end whole-genome reads. Each species was assembled with three short-read assemblers (SPAdes, Platanus and MEGAHIT), each with and without redundancy reduction by Redundans, and one assembly per species was selected based on BUSCO completeness, with N50 used to break near-ties.

Species: *Acanthais brevidentata*, *Crepidula incurva*, *Diodora alta*, *Fissurella virescens*, *Lottia filosa*, *Nerita funiculata*, *Scurria stipulata*, *Siphonaria palmata*, *Tegula picta*, *Vasula melones*.

## Folders in repository:

[Assembly Pipeline](assembly_pipeline): instructions and scripts used to filter reads, estimate genome size, and assemble and evaluate genomes.

[Figures](figures): R code for Figures 1 (genomic characteristics) and Figure 2 (assembler comparison).

## Data availability
NCBI SRA, BioProject TBD.<br>
Loyola ecommons TBD.<br>

# Genome Assembly Pipeline

## 1. Read filtering

[fastp](https://github.com/OpenGene/fastp): `1_read_filtering/fastp.sh`

## 2. Genome estimates

[Jellyfish](https://github.com/gmarcais/Jellyfish): `2_genome_estimates/jellyfish.sh`<br>
[GenomeScope2](https://github.com/tbenavi1/genomescope2.0): `2_genome_estimates/genomescope2.sh`<br>
[GenomeScope v1](https://github.com/schatzlab/genomescope): `2_genome_estimates/genomescope.sh`

## 3. Assembly

[SPAdes](https://github.com/ablab/spades): `3_assembly/spades.sh`<br>
[MEGAHIT](https://github.com/voutcn/megahit): `3_assembly/megahit.sh`<br>
[Platanus](https://github.com/Gabaldonlab/redundans) (within Redundans): `3_assembly/platanus_redundans.sh`<br>
[Redundans](https://github.com/Gabaldonlab/redundans): `3_assembly/redundans.sh`

## 4. Evaluation

[QUAST](https://github.com/ablab/quast): `4_evaluation/QUAST.sh`<br>
[BUSCO](https://busco.ezlab.org) (metazoa_odb10): `4_evaluation/BUSCOs.sh`
