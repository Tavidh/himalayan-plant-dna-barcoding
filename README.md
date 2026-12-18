# DNA Barcode Phylogeny of Himalayan Medicinal Plants

## Question
How are well-known Himalayan medicinal plants related according to the rbcL barcode gene, and does the tree match known plant families?

## Data
rbcL gene sequences for 10 species downloaded from NCBI GenBank (accessions in `sequence_table.csv`): Taxus wallichiana (conifer, used as the outgroup), Sinopodophyllum hexandrum, Picrorhiza kurroa, Aconitum heterophyllum, Rheum emodi, Valeriana jatamansi, Swertia chirayita, Saussurea costus, Nardostachys jatamansi and Berberis aristata. The rbcL gene was extracted from each GenBank record (591-1,428 bp).

## Methods
Python and Biopython in Google Colab. Multiple alignment with MAFFT ([1428] columns), trimming of poorly covered columns ([660 of 1428] columns kept), pairwise identity over shared positions, and a neighbour-joining tree with 100 bootstrap replicates, rooted on Taxus.

## Results
- Pairwise identity ranged from 85% to 98%. The closest pair was Valeriana jatamansi and Nardostachys jatamansi (98%).
- Valeriana and Nardostachys grouped together with 100% bootstrap support, matching their shared family (Caprifoliaceae).
- Picrorhiza and Swertia grouped together (100%).
- Aconitum, Berberis and Sinopodophyllum grouped together (95%), matching their shared order (Ranunculales); the Berberis-Sinopodophyllum pairing had low support (50%).
- Saussurea and Rheum were placed in a poorly supported region of the tree (bootstrap below 50%), so their relationships are unresolved.

## Limitations
- One gene (rbcL) is highly conserved and has limited power to resolve species relationships.
- One sequence per species, and sequence lengths differ between GenBank records.
- Neighbour-joining is a quick distance method; several deeper branches have low bootstrap support.
- Results show similarity of one barcode region and are not a full phylogeny.

## Files
Notebook, sequences, alignment, tables and figures (`tree.png`, `identity_heatmap.png`).
