## BAM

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

REF=/lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta

# Move to cuteSV directory
cd /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/02_cuteSV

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
SURVIVOR stats AppSpring2.vcf -1 -1 -1 AppSpring2.vcf.stats.txt
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```

```bash
grep -c '0/0' *vcf 
grep -c '0/1' *vcf
grep -c '1/1' *vcf
```


```bash
grep '1/1' CherBrave3.vcf | head -n 1000 | tail -n 10
```

```bash

```