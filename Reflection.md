## Reflection

The minimap2 mapping stats showed several red flags when comparing the lab analysis to the whole genome. The mapping rate increased from 89.62% to 99.91%, while unmapped reads decreased from 225,603 to 2,030. The error rate also decreased from 12.35% to 4.92%. Additionally, non-primary alignments decreased from 6,204,293 to 1,255,712, and supplementary alignments decreased from 4,331,364 to 734,111. These differences suggest that mapping whole-genome reads to only chromosome 9 resulted in incorrect or fragmented alignments because the complete reference was unavailable.

|  | Lab Results with Chromosome 9 | Whole Genome Chromosome 9 | 
| --- | --- | --- | 
| Total | 30095 | 6038 | 
| DEL | 15608 | 3349 |
| DUP | 529 | 13 |
| INS | 13754 | 2573 |
| INV | 204 | 19 |
| TRA | 0 | 84 |

In lab, we identified 30,095 structural variants on chromosome 9, compared to only 6,038 when mapping to the whole genome. Deletions decreased from 15,608 to 3,349, duplications from 529 to 13, insertions from 13,754 to 2,573, and inversions from 204 to 19. However, translocations increased from 0 to 84. This suggests that many variants identified using only chromosome 9 may have resulted from mismapping.

A partial reference might be used when studying a species without a complete genome assembly. I think this level of mismapping could lead to incorrect conclusions because researchers might identify structural variants that are actually caused by reads aligning to the wrong regions of an incomplete reference. This could overstate genetic variation and lead to incorrect conclusions about differences between individuals or populations. However, if a partial reference were the only option available, the results could still be useful as long as they were interpreted cautiously.