## Project Settings

Project settings tailor the analysis and handling of hepatitis B virus (HBV) sequence data in HBV-GLUE by defining how sequences are processed, translated, and normalized within the project.

The **HBV-GLUE** settings are defined **[in this project build file](https://github.com/giffordlabcvr/HBV-GLUE/blob/master/glue/hbvProjectSettings.glue)**, as follows:

#### **1\. Ignore Nucleotide Sequence Hyphens**

-   **Setting:** `ignore-nt-sequence-hyphens` = `true`
-   **Description:** This setting ensures that any hyphens (`-`) in nucleotide sequences are ignored during processing. Hyphens, often representing alignment gaps, do not interfere with analyses such as translation or sequence comparisons.

#### **2\. Translate Beyond Possible Stop Codons**

-   **Setting:** `translate-beyond-possible-stop` = `true`
-   **Description:** Enables translation of nucleotide sequences past ambiguous codons (e.g., `NNN`) that might represent a possible stop codon. This setting is useful for sequences with uncertain or incomplete data, ensuring continuity in protein translations.

#### **3\. Translate Beyond Definite Stop Codons**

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
-   **Description:** Identifies the version of the HBV-GLUE core project. 

<br>

* * * * *

## Schema Extensions

The **HBV-GLUE Core Project** includes schema extensions to tailor the GLUE data model for hepatitis B virus (HBV) genomic analysis, defined **[in this project build file](https://github.com/giffordlabcvr/HBV-GLUE/blob/master/glue/hbvSchemaExtensions.glue)**.

These extensions expand the standard GLUE schema by introducing new fields and relationships, enhancing the ability to store, analyze, and interpret HBV-specific sequence and metadata. Below is an overview of the key extensions:

* * * * *

#### **1\. Sequence Table Extensions**

The `sequence` table has been extended with a range of fields to capture both GenBank-derived metadata and analysis-specific annotations. Key additions include:

-   **GenBank Metadata Fields:** Fields like `gb_gi_number`, `gb_primary_accession`, `gb_country`, and `gb_create_date` enable rich metadata storage, providing a direct link between sequences and their original GenBank records.
-   **HBV-Specific Annotations:** Fields such as `is_hbv`, `species`, `genotype`, and `subgenotype` store results from automated genotyping and species recognition processes, ensuring consistent identification and classification of sequences.
-   **Collection Data:** Fields like `collection_year`, `collection_month`, and `earliest_collection_year` support temporal analyses of HBV sequences.
-   **Sequence Transformations:** The `rotation` and `reverse_complement` fields document transformations (e.g., rotation for circular genomes and reverse-complementing sequences) applied during preprocessing.
-   **Custom Attributes:** Fields like `patent_related` and `exclude_from_almt_tree` allow for project-specific curation of sequences.

* * * * *

#### **2\. Alignment Table Extensions**

The `alignment` table is extended with fields to support phylogenetic and hierarchical organization of HBV sequences:

-   **`clade_category` and `minimal_name`:** Capture hierarchical clade information for phylogenetic analysis.
-   **`phylogeny`:** Stores phylogenetic trees directly within the database for alignment-based analyses.

* * * * *

#### **3\. Member Feature Location Notes**

The `member_floc_note` table includes the following:

-   **`ref_nt_coverage_pct`:** Tracks the percentage coverage of reference nucleotides for specific feature locations in member sequences.

* * * * *

#### **4\. Country Schema Integration**

A standardized schema extension for country and region information (`m49SchemaExtension`) is included, linking sequences to standardized country codes through a `MANY_TO_ONE` relationship. This enables geographic metadata to be incorporated into analyses with consistency and interoperability.

* * * * *

These schema extensions allow **HBV-GLUE** to manage a wide range of HBV sequence data and metadata, supporting in-depth analyses such as genotyping, phylogenetics, and temporal and geographic mapping. By incorporating these customizations, the project ensures that HBV-specific requirements are fully addressed while leveraging GLUE's powerful data management framework.

<br>

* * * * *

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