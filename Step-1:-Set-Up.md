# Loading in our Reads

Now that I have my test directory, I need to create a soft link for our read files. To do this, I am going to create a `reads` directory
```
mkdir reads
cd reads
```
Now that this is made and I am in my new directory, I want to soft link over my files
```
#First the PacBio reads
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_pacbio.4.fastq
#Now the Oxford Nanopore reads
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq
```

Now I want to navigate back on directory to create a `reference_genome` directory. 
```
cd ..
mkdir reference_genome
cd reference_genome
```

Once I am in this directory, I am going to soft link over my reference genome.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/Maustralasica_genome.4.fasta 
```

Now that I have my reference genome where I need it, I'm going to go ahead and index it with `samtools`.
```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R Maustralasica_genome.4.fasta

#Load samtools
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9

samtools faidx Maustralasica_genome.4.fasta
```

Now that this is indexed, I am done with it for now. Now, I want navigate back to my home directory to download conda and get it installed if I don't already have it. Here's how to do that.

```
cd #putting nothing after cd will navigate me to my home directory

wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh

conda install h5py
conda install -c bioconda pysam
conda install -c bioconda edlib
conda install -c bioconda python-edlib
```









