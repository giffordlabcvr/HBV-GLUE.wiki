### Genotyping in HBV-GLUE

HBV-GLUE provides functionality for genotyping hepatitis B virus (HBV) sequences via **maximum likelihood clade assignment (MLCA)**. This method can classify any HBV sequence of adequate length (typically >300 nucleotides) into species, genotypes, and subgenotypes based on phylogenetic analysis.

* * * * *

### Maximum Likelihood Clade Assignment (MLCA) in HBV-GLUE

HBV-GLUE uses MLCA, a robust and efficient method integrated into the GLUE framework, to assign sequences to predefined clades. MLCA is built on the Evolutionary Placement Algorithm (EPA) implemented in [RAxML](https://cme.h-its.org/exelixis/web/software/raxml/). The EPA places new sequences onto a fixed reference tree, eliminating the need to recalculate the entire phylogeny, making it highly efficient for virus sequence classification.

In HBV-GLUE, MLCA is implemented using the **`hbvMaxLikelihoodGenotyper`** module, which handles the alignment, placement, and clade assignment of query sequences.

* * * * *

### Example Usage in HBV-GLUE

The MLCA-based genotyping process can be executed via the GLUE command-line interface. Below is an example command for genotyping an HBV sequence:

```
Mode path: /project/hbv
Option load-save-path: /opt/gluetools/projects/exampleProject
GLUE> module hbvMaxLikelihoodGenotyper genotype sequence -w "sequenceID = 'FJ692557'"
```

This command processes the sequence with the ID `FJ692557` and assigns it to the appropriate HBV species, genotype, and subgenotype:


```
+=======================+===================+====================+=======================+
|       queryName       | speciesFinalClade | genotypeFinalClade | subgenotypeFinalClade |
+=======================+===================+====================+=======================+
| ncbi-refseqs/FJ692557 | AL_MASTER         | AL_A               | AL_A1_2               |
+=======================+===================+====================+=======================+
```

* * * * *

### Genotyping Workflow

The MLCA algorithm follows a structured workflow to ensure accurate clade assignment:

1.  **Alignment Stage**:\
    Query sequences are aligned to a reference set of HBV sequences using MAFFT, ensuring integration into the existing multiple sequence alignment without disrupting its structure. This process is critical for consistent downstream analyses.

2.  **Placement Stage**:\
    The aligned query sequence is placed onto a fixed reference tree using the EPA feature of RAxML. The algorithm evaluates potential placements by optimizing branch lengths and positions, retaining high-likelihood placements for further evaluation.

3.  **Clade Assignment**:\
    The query sequence is assigned to a clade based on the proximity of its placement to neighboring reference sequences in the phylogenetic tree. The algorithm uses predefined thresholds to determine the most likely clade assignment, ensuring robust classification.

* * * * *

### Benefits of MLCA for HBV Genotyping

-   **Accuracy**: The MLCA method leverages phylogenetic context to provide highly accurate genotyping results.
-   **Efficiency**: By reusing a fixed reference tree, MLCA minimizes computational overhead while maintaining precision.
-   **Comprehensive Classification**: HBV-GLUE assigns sequences at multiple taxonomic levels, from species to subgenotype, based on robust phylogenetic relationships.
-   **Scalability**: The streamlined MLCA process supports high-throughput genotyping, making it suitable for research and public health applications.

HBV-GLUE's integration of MLCA ensures efficient and reliable genotyping of HBV sequences, supporting both exploratory research and operational genomic analyses.

* * * * *


