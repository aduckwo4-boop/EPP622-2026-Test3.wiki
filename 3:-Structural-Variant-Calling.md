## cuteSV
Use cuteSV to identify structural variants from the whole-genome BAM file. 

## Create working directory
```bash
cd /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3
mdkir 02_cutesv
cd 02_cutesv
nano cutesv.qsh
#mkdir: creates a directory
#nano: opens the text editor to create the SLURM script.
```

Created the SLURM script based on what we used in lab but edited.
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

#BAM: specifies the BAM file generated from whole-genome mapping
#REF: specifies the complete Appalachian Spring reference genome
#mkdir -p: creates a working directory for temporary cuteSV files
#cuteSV: identifies structural variants from the mapped reads
#--max_cluster_bias_INS 1000: sets the maximum positional clustering distance for insertions
#--diff_ratio_merging_INS 0.9: controls merging of insertion calls based on length differences
#--max_cluster_bias_DEL 1000: sets the maximum positional clustering distance for deletions
#--diff_ratio_merging_DEL 0.5: controls merging of deletion calls based on length differences
#--genotype: estimates the genotype of each structural variant
#--threads 8: uses eight threads
```

Submitted the job.
```bash
sbatch cutesv.qsh 
```

## Output Files
```bash
02_cutesv/
├── CherBrave3.vcf
├── CherBrave3_workdir/
├── cutesv.qsh
└── slurm-6588413.out
```
Full path:
```bash
/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/02_cutesv/CherBrave3.vcf
```