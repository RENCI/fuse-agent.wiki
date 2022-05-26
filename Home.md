# Portal
The ImmCellFIE portal to conduct CellFIE and PCA analysis can be accessed [here](http://immcellfie.renci.org/).

# Architecture

The ImmCellFIE suite of tools have a plugin based architecture.

* [fuse-agent](https://github.com/RENCI/fuse-agent) is the central orchestrating agent that interfaces between the frontend and backend components.
* Data can be either uploaded manually using [fuse-provider-upload](https://github.com/RENCI/fuse-provider-upload) or be pulled from the [Immunespace](https://www.immunespace.org/) portal using [fuse-provider-immunespace](https://github.com/RENCI/fuse-provider-immunespace).
* Analysis tools to run CellFIE and PCA analysis in backend are [fuse-tool-cellfie](https://github.com/RENCI/fuse-tool-cellfie) and [fuse-tool-pca](https://github.com/RENCI/fuse-tool-pca).
* The ImmCellFIE dashboard lives [here](https://github.com/RENCI/fuse-dashboard-immcellfie).
* The Python Common Data Model for the FUSE-ImmCellFIE projects lives [here](https://github.com/RENCI/fuse-cdm).