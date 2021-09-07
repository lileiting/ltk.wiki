# ltk

This is an image that built on [homebrew/brew](https://hub.docker.com/r/homebrew/brew).

**Installed packages**:

1. samtools
1. bcftools
1. vcftools
1. diamond
1. freebayes
1. lastz
1. minimap2
1. bcftools
1. muscle
1. prank
1. bowtie2
1. bwa
1. mummer
1. igvtools
1. mrbayes
1. raxml
1. pigz
1. pixz
1. p7zip
1. htop
1. glances
1. parallel
1. datamash
1. brewsci/bio/star-aligner
1. brewsci/bio/subread
1. brewsci/bio/last

Packages that are not included in the image

1. [seqkit](https://bioinf.shenwei.me/seqkit/) (Download the single binary file to avoid installing `go`)

Selected images

1. [broadinstitute/gatk](https://hub.docker.com/r/broadinstitute/gatk)
1. [broadinstitute/picard](https://hub.docker.com/r/broadinstitute/picard)
1. [dfam/tetools](https://hub.docker.com/r/dfam/tetools): RepeatMasker, RepeatModeler, LTR_retriever, RepeatScout, RECON, cd-hit, coseg, genometools, hmmer, mafft, rmblast, trf
1. [biocontainers/maker](https://quay.io/repository/biocontainers/maker?tab=tags)
1. [medicinalgenomics/ltr_finder](https://hub.docker.com/r/medicinalgenomics/ltr_finder)
1. [r-base](https://hub.docker.com/_/r-base)


Singularity commands to pull the above images

    singularity pull docker://ghcr.io/lileiting/ltk:main
    singularity pull docker://broadinstitute/gatk
    singularity pull docker://broadinstitute/picard
    singularity pull docker://dfam/tetools
    singularity pull docker://quay.io/biocontainers/maker:3.01.03--pl5262h8f1cd36_1
    singularity pull docker://medicinalgenomics/ltr_finder
    singularity pull docker://r-base:4.1.0