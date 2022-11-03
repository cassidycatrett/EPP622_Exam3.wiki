# Minimap2 to Map Reads

For information about `minimap2`, check out this github repository [here](https://github.com/lh3/minimap2). Minimap2 is a program designed for alignment of DNA or mRNA sequences against a large reference database.


## PacBio Reads
To get set up for my analysis, I want to make a new directory from here `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett`.
Because I tend to get lost in all of my files, I am going to run `minimap2` on my reads in two different directories. This will ensure that nothing gets overwritten and I can see what files I have better. First though, lets make a directory for my PacBio reads.
```
mkdir pacbio_minimap
cd pacbio_minimap
```


Now I need to soft link over my PacBio reads and my reference genome/
```
ln -s ../reads/*pacbio.4.fastq .
ln -s ../reference_genome/*.fasta
```


Now that I have my files, I am going to go ahead and map them.
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
    -ax map-hifi \
    --eqx \
    -o pacbio.sam \
    -t 10 \
    Maustralasica_genome.4.fasta \
    microcitrus_australasica_pacbio.4.fastq 
```

Definition of each argument used
> * -ax: specifying sample type
> * -eqx: outputs =/X CIGAR operators for sequence match/mismatch
> * -o: name of our output .SAM file
> * -t: number of threads I specified; please change depending on availability and load within the server you are working from
> * input reference genome, which ends in .fasta for my reference 
> * my input sequence that I am trying to analyze.

My output here should be a .sam file that I will come back to shortly.

## Oxford Nanopore Reads
Now that I have mapped my PacBio reads, I want to do the same thing for my Oxford Nanopore reads. Like I did for PacBio, I want to navigate back to `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/ccatrett` and make a directory for my Nanopore mapping. 
```
mkdir nanopore_minimap
cd nanopore_minimap
```


Once I am in this directory, I need to soft link over my files and my reference genome. 
```
ln -s ../reads/*nanopore.4.fastq .
ln -s ../reference_genome/*.fasta
```


Once these files are in my directory, I am going to run my `minimap2` analysis. 
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
    -ax map-ont \
    --eqx \
    -o nanopore.sam \
    -t 10 \
    Maustralasica_genome.4.fasta \
    microcitrus_australasica_nanopore.4.fastq 
```

The arguments used here are the same as the ones for my PacBio minimap2 analysis. My output here should be a .sam file that I will come back to shortly.





