# Merging my Lane 1 and Lane 2 reads

Because these samples were run on separate lanes and I have determined that all my sequences are usable, I am going to merge my lanes. I found a script on the internet that I've modified (barely) for my samples. I just wanted it to tell me which sample it was on, so I added that into the `echo` output.

```

#!/bin/bash
#SBATCH -J combine_r1_r2
#SBATCH -A <ISAAC-ACCOUNT-NAME-HERE>
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=48
#SBATCH --partition=<ISAAC-PARTITION-HERE>
#SBATCH --time=0-01:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --qos=<CONDO-DETAIL-HERE>

for i in $(find ./ -type f -name "*.fastq.gz" | while read F; do basename $F | rev | cut -c 22- | rev; done | sort | uniq)
        do echo "MERGING R1 READS FOR $i"
        cat "$i"_L00*_R1_001.fastq.gz > "$i"_ME_L001_R1_001.fastq.gz
        echo "MERGING R2 READS FOR $i"
        cat "$i"_L00*_R2_001.fastq.gz > "$i"_ME_L001_R2_001.fastq.gz
done;

```

Once this is complete for individual forward and reverse reads, we can move on to filtering and trimming sequences.