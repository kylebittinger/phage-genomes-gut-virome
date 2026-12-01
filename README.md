# From Phage Genomes to the Gut Virome

[Workshop slides](https://docs.google.com/presentation/d/1HxKTMPlIdvpRNFtZUOihIjvhjxmO12Sxg5Uc-ucK_wo/edit?usp=sharing)

[Google Cloud Instructions](https://docs.google.com/presentation/d/1qVzn-xnHzUcfUSqcxrDEyWHAzq5GcjFEH5H0r3qz4Aw/edit?usp=sharing)

## Set up Miniconda enviornment

Installation instructions for [MacOS](https://www.anaconda.com/docs/getting-started/miniconda/install/mac-cli-install) or [Linux/WSL](https://www.anaconda.com/docs/getting-started/miniconda/install/linux-install)

```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
```

```bash
bash ~/Miniconda3-latest-MacOSX-arm64.sh
```

Agree to the license, the installation location, and to modifying your login
files.

**Close and re-open your terminal.** When you re-open the terminal, you should
see "(base)" on the left side of your prompt.

```bash
conda list
```

Now, we are going to make a conda environment for our workshop.

```bash
conda create --name phage-virome
```

You may have to agree to some license terms during the creation of your first
environment.

```bash
conda activate phage-virome
```

You should now see "(phage-virome)" on the left side of your prompt.

## Create project directory

INTRODUCE AUTOCOMPLETION WITH TAB

Let's make a project directory.

```bash
mkdir workshop-2026
```

Now, we're going to move into this directory and **stay there for the rest of
the workshop**.

```bash
cd workshop-2026
```

UNIX command-line tools:

  * rm to remove files
  * mv to move files
  * less to view files
  
Talk about flags, arguments, and help

## Presentation: HVP Overview

## Presentation: BV01 phage

## Example 1: Phage BV01 in P. vulgatus type strain

Install SRA Toolkit

```bash
conda install bioconda::sra-tools
```
Download BV01 phage sequencing

```bash
prefetch SRR12424157
fasterq-dump --split-files SRR12424157
```

Install Spades

```bash
conda install bioconda::spades
```

Assemble BV01 phage

```bash
spades.py --isolate -1 SRR12424157_1.fastq -2 SRR12424157_2.fastq -o bv01_spades_isolate
```

BLAST a portion of the top contig on the NCBI website
...this will lead to Bacteroides vulgatus

View P. vulgatus in NCBI taxonomy
Navigate from taxonomy search
https://www.ncbi.nlm.nih.gov/datasets/taxonomy/821/
Check out taxonomic details

View B. vulgatus type strain assembly on web
Click on reference genome link in taxonomy page
https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000012825.1/
Look at assembly characteristics, completeness and taxonomy check
View gene annotations
  - search for phage, capsid, and integrase
  - click on rRNA genes
View sequence record on RefSeq
  - show full GenBank format
  - show FASTA sequence

Install NCBI Datasets CLI

```bash
conda install conda-forge::ncbi-datasets-cli
```

Download assembly

```bash
datasets download genome accession GCF_000012825.1 --include gff3,rna,cds,protein,genome,seq-report,gbff
rm README.md
rm md5sum.txt
mv ncbi_dataset bvulgatus_dataset
```

Install PhiSpy

```bash
conda install bioconda::phispy
```

Run PhiSpy on B vulgatus
PhiSpy.py bvulgatus_dataset/data/GCF_000012825.1/genomic.gbff -o phispy_bvulgatus

```bash
less phispy_bvulgatus/prophage_coordinates.tsv

```

Identify prophage region corresponding to phage BV01
(actual coordinates 3,579,765 – 3,638,687)

View prophage region in RefSeq record on web

Install Bowtie2

```bash
conda install bioconda::bowtie2
```

Align BV01 reads to P. vulgatus genome

```bash
bowtie2-build bvulgatus_dataset/data/GCF_000012825.1/GCF_000012825.1_ASM1282v1_genomic.fna bvulgatus_dataset/data/GCF_000012825.1/GCF_000012825.1_ASM1282v1_genomic.fna
bowtie2 --very-sensitive -x bvulgatus_dataset/data/GCF_000012825.1/GCF_000012825.1_ASM1282v1_genomic.fna -1 SRR12424157_1.fastq -2 SRR12424157_2.fastq -S bv01_bvulgatus.sam
```

Examine position of matches and find a few sequences with mismatches

Install BLAST

```bash
conda install bioconda::blast
```

BLAST BV01 genome into B vulgatus

```bash
makeblastdb -dbtype nucl -in bvulgatus_dataset/data/GCF_000012825.1/GCF_000012825.1_ASM1282v1_genomic.fna
blastn -query bv01_spades_isolate/contigs.fasta -db bvulgatus_dataset/data/GCF_000012825.1/GCF_000012825.1_ASM1282v1_genomic.fna -outfmt 7 -out bv01_blast.txt
```

Go over GeNomad results:
  * Inspect pre-computed file from Naomi

Find tspO gene and bile salt hydrolase genes in B vulgatus genome

## Example 2: Lambda-like phage in E. coli

Start at taxonomy page for E coli phage 933W
https://www.ncbi.nlm.nih.gov/datasets/taxonomy/10730/

Look at phage 933W assembly on web
https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000837725.1/
Check out genes:
  * shiga toxin subunits
  * tRNA genes
  * attL and attR
  * replication protein O
  * repressor and transcription regulators cro, cI, cII

Download Escherichia phage 933W

```bash
datasets download genome accession GCF_000837725.1 --include gbff,gff3,rna,cds,protein,genome,seq-report
```

Look at E coli assembly on web
https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000732965.1/

Download assembly with NCBI datasets

```bash
datasets download genome accession GCF_000732965.1 --include gbff,gff3,rna,cds,protein,genome,seq-report
```

BLAST phage against bacteria

```bash
makeblastdb -dbtype nucl -in ecoli_dataset/data/GCF_000732965.1/GCF_000732965.1_ASM73296v1_genomic.fna
blastn -query phage_dataset/data/GCF_000837725.1/GCF_000837725.1_ViralProj14043_genomic.fna -db ecoli_dataset/data/GCF_000732965.1/GCF_000732965.1_ASM73296v1_genomic.fna -outfmt 7 -out phage_blast.txt
```

Run PhiSpy on command line

```bash
PhiSpy.py ecoli_dataset/data/GCF_000732965.1/genomic.gbff -o phispy_ecoli
```

Table of prophage coordinates in E coli genome

