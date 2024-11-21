## Project Settings

Project settings tailor the analysis and handling of hepatitis B virus (HBV) sequence data in HBV-GLUE by defining how sequences are processed, translated, and normalized within the project. The **HBV-GLUE Core Project** settings are defined **[here](https://github.com/giffordlabcvr/HBV-GLUE/blob/master/glue/hbvProjectSettings.glue)**.

Project settings used in HBV-GLUE:

#### **1\. Ignore Nucleotide Sequence Hyphens**

-   **Setting:** `ignore-nt-sequence-hyphens` = `true`
-   **Description:** This setting ensures that any hyphens (`-`) in nucleotide sequences are ignored during processing. Hyphens, often representing alignment gaps, do not interfere with analyses such as translation or sequence comparisons.

#### **2\. Translate Beyond Possible Stop Codons**

-   **Setting:** `translate-beyond-possible-stop` = `true`
-   **Description:** Enables translation of nucleotide sequences past ambiguous codons (e.g., `NNN`) that might represent a possible stop codon. This setting is useful for sequences with uncertain or incomplete data, ensuring continuity in protein translations.

#### **3\. Translate Beyond Definite Stop Codons**a

-   **Setting:** `translate-beyond-definite-stop` = `true`
-   **Description:** Allows translation of nucleotide sequences beyond known stop codons. This feature is essential for exploring downstream open reading frames (ORFs) and non-standard translation scenarios in HBV.

#### **4\. Sequence Reverse Complement Tracking**

-   **Setting:** `sequence-reverse-complement-boolean-field` = `reverse_complement`
-   **Description:** Specifies a custom boolean field (`reverse_complement`) in the sequence table to track whether sequences should be reverse-complemented during processing. This ensures accurate handling of sequence orientation, particularly for viral genomes with reverse-strand transcription.

#### **5\. Sequence Rotation Normalization**

-   **Setting:** `sequence-rotation-integer-field` = `rotation`
-   **Description:** Defines a custom integer field (`rotation`) used to apply rotation transformations to circular HBV genomes. This normalizes sequence positions, aligning them to a defined reference point for consistent analysis.

#### **6\. Project Versioning**

-   **Setting:** `project-version` = `0.1.11`
-   **Description:** Identifies the version of the HBV-GLUE core project. Versioning is critical for ensuring reproducibility, compatibility, and clear documentation of updates to the project.


## Schema Extensions

Project specific schema extensions are defined **[here](https://github.com/giffordlabcvr/HBV-GLUE/blob/master/glue/hbvSchemaExtensions.glue)**.

## Reference Sequence Data

**HBV-GLUE** contains reference sequences for HBV subtypes and genotypes.

Sequences are in GenBank XML format and are contained in **[this directory](https://github.com/giffordlabcvr/HBV-GLUE/tree/master/sources)**.

Reference sequences are defined in **[this csv file](https://github.com/giffordlabcvr/HBV-GLUE/blob/master/tabular/hbvReferenceGenotypes.csv)**.

<br>

* * * * *

## Reference Phylogeny

A **reference phylogeny** was reconstructed to represent the evolutionary relationships between HBV reference sequences. The phylogeny was reconstructed using RAXML, via GLUE's **[raxmlPhylogenyGenerator](http://glue-tools.cvr.gla.ac.uk/#/moduleReference/moduleType/raxmlPhylogenyGenerator)** module. 

Phylogenies are [here](https://github.com/giffordlabcvr/HBV-GLUE/tree/master/trees), a pdf version of the tree can be obtained/viewed [here](https://github.com/giffordlabcvr/HBV-GLUE/tree/master/trees/referencePhylogenyRerooted.tree.pdf).

* * * * *