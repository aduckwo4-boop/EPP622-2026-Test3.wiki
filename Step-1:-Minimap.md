## Minimap

```bash
mkdir 01_minimap2
cd 01_minimap2
nano minimap2.qsh
#nano: opens text editor to create the SLURM script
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

#SBATCH: specifies resources and settings for the job
#cpus-per-task: requests CPU cores
#time: sets maximum runtime
#mem: requests 60 GB of memory
#mail-type:sends notification when job begins, ends, or fails
#eval: initializes conda
#conda activate: activates the structural variants environment
#FASTQ: specifies the previously trimmed CherBrave3 reads.
#REF: specifies the reference genome
#SAMPLE: sets the name used for output files
#minimap2: aligns the trimmed reads to the reference genome
# -a: outputs alignments in SAM format
# -x map-hifi: uses settings for PacBio HiFi reads
# -t 7: uses 7 threads for alignment
# |: pipes the alignment output to samtools
# samtools sort: sorts the alignments
# -@ 7: uses 7 additional threads for sorting
# -m 6G: sets the approximate memory limit per sorting thread
# -O BAM: specifies BAM output format
# -o: names the output BAM file
#samtools index: creates an index for the sorted BAM file
#samtools stats: generates alignment statistics from the BAM file
# >: saves the statistics to a text file
#samtools coverage: calculates coverage statistics for the reference sequences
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
#sbatch: submits the SLURM script
#minimap2.qsh: runs the whole genome alignment and generates BAM statistics
```

