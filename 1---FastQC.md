# Running FastQC

FastQC is already on the ISAAC server (v0.11.9).

```
module load fastqc
```

In my directory, I made a folder called `rnaseq_analysis` that contains my `raw_sequences`. I'm first going to make a directory for my FastQC analysis, and then soft link my files over to it. My `pwd` looks something like `~/<username>/rnaseq_analysis/`.

```
mkdir 1_fastqc
cd 1_fastqc/
ln -s ../*.fastq.gz .
```

Once the files are soft-linked, checked by using `ls`, I will run FastQC using #SBATCH on ISAAC.

```
fastqc *.fastq.gz
```

Then, I `scp` the outputted .html files over to my Desktop. I then installed Miniconda to manage my packages to run `multiqc` to get an aggregated .html file. I use `multiqc .` on my personal computer where my html files are located to aggregate outputs for display. You could also run multiqc within ISAAC, and then scp the resultant multiqc html to your desktop.

Based on my visual analysis of the .html files, I think that we can easily quality filter for a Q25.

