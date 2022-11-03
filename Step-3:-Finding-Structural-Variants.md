# Identifying Structural Variants
Like with the other steps, I want to navigate back to this directory `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett` and make a new directory. 
```
mkdir structural_variants
cd structural_variants
```


Once I am in this directory, I need to soft link over my .sam files from both reads.
```
ln -s ../pacbio_minimap/*.sam
ln -s ../nanopore_minimap/*.sam
```


Now that I have my files, I need to convery my .sam files to be .bam files so that I can actually use them.
```
spack load /r67sol
samtools view -b -@ 2 pacbio.sam > pacbio_sv.bam
samtools sort -@ 2 pacbio_sv.bam -o pacbio_sv.sorted.bam
samtools index pacbio_sv.sorted.bam

samtools view -b -@ 2 nanopore.sam > nanopore_sv.bam
samtools sort -@ 2 nanopore_sv.bam -o nanopore_sv.sorted.bam
samtools index nanopore_sv.sorted.bam
```

## Using Sniffles
For information about Sniffles, check [here](https://github.com/fritzsedlazeck/Sniffles)Sniffles will detect structural variants on germlie, somatic, and population-level for PacBio and Oxford Nanopore read data.

To be able to run `sniffles` on my .bam files to get .vcf files, I need to create a `conda` environment where I will install `sniffles` and run it on my files.
```
conda create -n sniffles
conda activate sniffles
conda install sniffles=2.0

sniffles --input pacbio_sv.sorted.bam --vcf pacbio_sv.vcf -t 8
sniffles --input nanopore_sv.sorted.bam --vcf nanopore_sv.vcf -t 8
conda deactivate
```


Now that I have my .vcf files for both types of reads, I want to pull out how many of each type of structural variants I have. To do this, I used a `grep` command for each variant individually.
```
grep -c '<DEL>' *pacbio_sv.vcf 
grep -c 'SVTYPE=INS' *nanopore_sv.vcf 
grep -c '<DUP>' *pacbio_sv.vcf
grep -c '<INV>' *pacbio_sv.vcf 
grep -c '<BND>' *pacbio_sv.vcf 

grep -c '<DEL>' *nanopore_sv.vcf 
grep -c 'SVTYPE=INS' *nanopore_sv.vcf 
grep -c '<DUP>' *nanopore_sv.vcf 
grep -c '<INV>' *nanopore_sv.vcf 
grep -c '<BND>' *nanopore_sv.vcf 
```
Definitions of abbreviations.
> * DEL: Deletion
> * SVTYPE=INS: Insertion
> * DUP: Duplication
> * INV: Inversion
> * BND: Translocation via break end

Below are the number variants I found for both reads.
PacBio
> * Deletions: 2000
> * Insertions: 1749
> * Duplications: 30
> * Inversions: 126
> * Translocations:0 

Oxford Nanopore
> * Deletions: 1781
> * Insertions: 1736
> * Duplications: 10
> * Inversions: 62
> * Translocations: 0


## Copying Files for IGV
Now that I have all the information I need, I can `scp` all these files to my device to look at the actual structural variants in IGV. Documentation for IGV can be found [here](https://software.broadinstitute.org/software/igv/home).

To copy my files over, I will do these commands after I open a new terminal that goes to my local device. Once in that terminal, I will navigate to my desired directory and run this.
```
scp ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett/structural_variants/'*sv.sorted.bam' .
scp ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett/structural_variants/'*sorted.bam.bai' .
scp ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett/structural_variants/'*.vcf' .
scp ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett/reference_genome/'*.fasta' .
scp ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett/reference_genome/'*.fai' .
```
