## 1: Minimap
Map the previously trimmed Cher Brave reads to the whole Appalachian Spring reference genome using minimap2.

```bash
mkdir 01_minimap2
cd 01_minimap2
nano minimap2.qsh

#nano: opens text editor to create the SLURM script
```

Created the SLURM script based off of the lab script but edited to map against the whole genome. 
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
    /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
    "$FASTQ" \
    | samtools sort -@ 7 -m 6G -O BAM \
      -o "$SAMPLE.bam"

  samtools index "$SAMPLE.bam"
  samtools stats "$SAMPLE.bam" > "$SAMPLE.stats.txt"
  samtools coverage "$SAMPLE.bam" > "$SAMPLE.coverage.txt"

done

#conda activate svs: activates the environment containing the required software
#FASTQ: specifies the previously trimmed Cher Brave reads
#REF: specifies the complete reference genome instead of chromosome 9 alone
#-a: produces SAM alignments
#-x map-hifi: uses minimap2 settings for PacBio HiFi reads
#-t 7: uses seven threads for mapping
#samtools sort: sorts alignments and creates the BAM file
#samtools index: creates the BAM index
#samtools stats: generates mapping statistics
#samtools coverage: generates reference coverage statistics
```

Submitted the job. 
```bash
sbatch minimap2.qsh
grep '^SN' CherBrave3.stats.txt
#sbatch: submits the SLURM script
#minimap2.qsh: runs the whole genome alignment and generates BAM statistics
#grep '^SN': look at minimap stats
```
The job completed and generated the sorted BAM, BAM index, mapping statistics, and coverage file.

```bash
#OUTPUT
01_minimap2/
├── CherBrave3.bam
├── CherBrave3.bam.bai
├── CherBrave3.stats.txt
├── CherBrave3.coverage.txt
├── minimap2.qsh
└── slurm-6588237.out
```
Full path to BAM and stats: 
```bash
/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2/CherBrave3.bam
/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2/CherBrave3.stats.txt
```

| Total Sequences | Reads Mapped | Reads Unmapped | Mapping Rate | Error Rate |
| --- | --- | --- | --- | --- |
| 2172689 | 2170659 | 2030 | 99.91% | 4.92% |

