## BAM
After mapping the Cher Brave reads to the whole reference genome, I used samtools for mapping statistics.

```bash
cd /lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2
grep '^SN' CherBrave3.stats.txt
#grep '^SN': displays summary statistics
```

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | R1:804650 R2:804650 | R1:120697500 R2:120697500 | Problem Free |
| B | R1:160930 R2:160930 | R1:24139500 R2:24139500 | Low Coverage |
| C | R1:804650 R2:804650 | R1:120697500 R2:120697500 | Adapter Contamination and polyG issues |
| D | R1:804650 R2:804650 | R1:120697500 R2:120697500 | Low Quality |

File path to full BAM:
```bash
/lustre/isaac24/proj/UTK0505/aduckwo4/622_test3/01_minimap2/CherBrave3.bam
```
