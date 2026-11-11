## BAM
After mapping the Cher Brave reads to the whole reference genome, I used samtools to examine the mapping statistics.

```bash
cd /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2
grep '^SN' CherBrave3.stats.txt
#grep '^SN': displays summary statistics
```
The whole-genome alignment had a mapping rate of about 99.91%, with 2,170,659 of 2,172,689 reads successfully mapped. 2,030 reads were unmapped.
The error rate was 4.92%, calculated from the number of mismatches divided by the number of bases mapped according to the CIGAR strings. There were also 1,255,712 non-primary alignments and 734,111 supplementary alignments.

```bash

mdkir 02_cutesv
cd 02_cutesv
nano cutesv.qsh
```


```bash
#!/bin/bash
#SBATCH --job-name=cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=aduckwo4@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Set file paths
BAM=/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2/CherBrave3.sorted.bam

REF=/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/test3_option1/genome_assembly/AppSpring_1.0.0_Hap1.Chr.fasta

# Move to cuteSV directory
cd /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/02_cutesv

# Create working directory
mkdir -p CherBrave3_workdir

# Run cuteSV
cuteSV \
  "$BAM" \
  "$REF" \
  CherBrave3.vcf \
  CherBrave3_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8
```
```bash
sbatch cutesv.qsh 
```
```bash
conda activate svs
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```

```bash
grep -c '0/0' CherBrave3.vcf
grep -c '0/1' CherBrave3.vcf
grep -c '1/1' CherBrave3.vcf
grep -c 'IMPRECISE' CherBrave3.vcf
```

```bash
awk '$1 == "AppSpring_1.0.0_Hap1_Chr09" && $0 !~ /^#/ {print}' CherBrave3.vcf | wc -l
```