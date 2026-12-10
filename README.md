# Sequence analysis tools

Two small Python tools for biological sequence data. Each folder has its own
README with details and usage.

| Folder | What it does |
|---|---|
| [`cai/`](cai/) | Implements the codon adaptation index (CAI) from scratch and examines how the definition and the choice of reference table change the result. Includes an analysis of the link between CAI and GC content across 1,600 random synonymous variants of firefly luciferase. |
| [`genbank2fasta/`](genbank2fasta/) | Extracts annotated genes from GenBank files into FASTA, handling both strands and checking the genome length against the LOCUS line. Based on an exercise from a biology Python course, with three added features. |

## Requirements

Python 3.10 or later. `cai.py` and `genbank2fasta.py` use only the standard
library. The notebook `cai/analysis.ipynb` also needs pandas, scipy and
matplotlib.

The notebook reads the human reference proteome, which is not included in this
repository because of its size. Download it from
[UniProt](https://www.uniprot.org/uniprotkb) with the query
`(proteome:up000005640) AND (reviewed:true)` and save it as
`cai/human-proteome.fasta` (FASTA format).

## Related project

A deep mutational scanning analysis of TEM-1 beta-lactamase (fitness landscape
and fitness prediction) is in its own repository:
https://github.com/melinekc/tem1-fitness-landscape

## License

MIT
