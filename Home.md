Welcome to the EPP622-2026-Test3!

## EPP622 Test 3

Your Name: Alexandra Duckworth

Server: /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3

Repository URL: https://github.com/aduckwo4-boop/EPP622-2026-SNPCalling/wiki

## Setup
Create directory and copy the files with raw reads and the full Appalachian Spring assembly.
```bash
cd /lustre/isaac24/proj/UTK0505/aduckwo4
mkdir 622_test3
cd 622_test3
cp -r ../../test3_option1 .
cp /lustre/isaac24/proj/UTK0505/module3_data/analyses/01_fastplong/*trimmed.fq.gz .
#cd: changes to specified directory
#mkdir: creates new directory
#cp -r: copies the test3_option1 directory
#cp: copies the previously trimmed files from lab
# .: places the copied files or directory in the current directory
```

