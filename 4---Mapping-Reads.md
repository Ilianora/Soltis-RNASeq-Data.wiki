# Mapping reads with STAR

# Mapping reads with Salmon

To map reads with Salmon, we're going to first generate decoy sequences to use for the indexed sequences.

We will use the entire genome of the organism as the decoy sequence. This can be done by concatenating the genome to the end of the transcriptome you want to index and populating the decoys.txt file with the chromosome names. Detailed instructions on how to prepare this type of decoy sequence is available [here](https://combine-lab.github.io/alevin-tutorial/2019/selective-alignment/). This scheme provides a more comprehensive set of decoys, but, obviously, requires considerably more memory to build the index.

```
nano indexsalmon.sh
```

```
#!/bin/bash
#SBATCH -J indexsalmon_mh
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A XX
#SBATCH -p XX
#SBATCH -q XX
#SBATCH -t 08:00:00
#SBATCH --mem-per-cpu=16G

/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
index \
-t ARS-UCD1.3_rna.DECOY.fna \
-i salmon_transcripts_index \
--decoys decoy.txt \
-k 31
```

```
sbatch indexsalmon.sh
```

Then, we're going to map our reads. 

```
nano mapsalmon.sh
```

```
#!/bin/bash
#SBATCH -J mapsalmon_mh
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A XX
#SBATCH -p XX
#SBATCH -q XX
#SBATCH -t 10:00:00
#SBATCH --mem-per-cpu=4G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

for i in $(find -L ./ -type f -name "*_paired.fastq.gz" | while read F; do basename $F | rev | cut -c 20- | rev; done | sort | uniq)
do
echo $i
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i ./salmon_transcripts_index \
-l IU \
-1 ${i}_R1_paired.fastq.gz \
-2 ${i}_R2_paired.fastq.gz \
--validateMappings \
-o ${i}_quant \
--threads 8
done
```

```
sbatch mapsalmon.sh
```

# Mapping reads with HiSat2+StringTie2 Pipeline

Even when trying to recover reads in Salmon, I had relatively low mapping rates. In order to try to solve this, I'm going to try to do transcript assembly first before remapping to Salmon.

Download the appropriate software (I followed [this](https://davetang.org/muse/2017/10/25/getting-started-hisat-stringtie-ballgown/) tutorial).

```

```



