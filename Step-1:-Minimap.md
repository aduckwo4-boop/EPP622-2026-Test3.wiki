## Minimap

```bash
mkdir 01_minimap2
cd 01_minimap2
nano minimap2.qsh
```


```bash
#!/bin/bash
#SBATCH --job-name=minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=aduckwo4@utk.edu

eval "$(conda shell.bash hook)"
conda activate svs

for FASTQ in /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/*trimmed.fq.gz
do

 SAMPLE="${FASTQ##*/}"
 SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  minimap2 \
    -a -x map-hifi \
    -t 7 \
    /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_$
    "$FASTQ" \
    | samtools sort -@ 7 -m 6G -O BAM \
      -o "$SAMPLE.bam"

  samtools index "$SAMPLE.bam"
  samtools stats "$SAMPLE.bam" > "$SAMPLE.stats.txt"
  samtools coverage "$SAMPLE.bam" > "$SAMPLE.coverage.txt"

done
```



#!/bin/bash
#SBATCH --job-name=minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=aduckwo4@utk.edu

eval "$(conda shell.bash hook)"
conda activate svs

FASTQ=/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/CherBrave3.trimmed.fq.gz

REF=/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta

SAMPLE=CherBrave3

minimap2 \
  -a -x map-hifi \
  -t 7 \
  "$REF" \
  "$FASTQ" \
  | samtools sort -@ 7 -m 6G -O BAM \
    -o "$SAMPLE.bam"

samtools index "$SAMPLE.bam"

samtools stats "$SAMPLE.bam" > "$SAMPLE.stats.txt"

samtools coverage "$SAMPLE.bam" > "$SAMPLE.coverage.txt"


```bash
sbatch minimap2.qsh
```

