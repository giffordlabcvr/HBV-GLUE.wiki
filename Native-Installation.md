## Installation

If you have not done so already, install the GLUE software framework by following the [installation instructions](http://glue-tools.cvr.gla.ac.uk/#/installation) on the GLUE web site: 

Note the HBV-GLUE project has a layered structure. This approach simplifies project management because it allows data items that are likely to be used across a wide range of analysis contexts to be maintained separately from those only required for more specialized purposes. The ‘base’ layer of HBV-GLUE contains only a minimal set of essential data items required for comparative analysis. This layer can be extended by adding the NCBI-HBV-GLUE extension, which incorporates all HBV sequences in NCBI GenBank and their metadata. 

**Prebuilt versions of HBV-GLUE can be downloaded [here](http://hbv-glue.cvr.gla.ac.uk/#/aboutGlueProject)**.

Alternatively, you can build the project locally. To do this, download the HBV-GLUE repository, navigate into the top-level directory, and start the GLUE command line interpreter, e.g.:

```
rob$ gluetools.sh

GLUE Version 1.1.107
Copyright (C) 2015-2020 The University of Glasgow
This program comes with ABSOLUTELY NO WARRANTY. This is free software, and you
are welcome to redistribute it under certain conditions. For details see
GNU Affero General Public License v3: http://www.gnu.org/licenses/

Mode path: /
GLUE>
```

At the GLUE command prompt, run the 'buildCoreProject.glue' file as follows:

`GLUE> run file hbvProject.glue`

* * * * *
