Welcome to the Wiki for the Richardson Lab fMRI Analysis Pipeline!

fMRI analyses in our lab are run on the HERS server (default project location), the EBC server (for projects that use TEBC data), and ebby.

Our main lab scripts (in the fmri-analysis repository) draw from the [Saxelab fMRI analysis pipeline](https://github.mit.edu/Saxelab/fmri_analysis) and were developed by Dr Melissa Thye to run on the HERS server.

These scripts have been further adapted for running on the EBC server using the TEBC-5y cohort data [(fmri-analysis-ebc)](https://github.com/hrichardsonlab/fmri-analysis-ebc) and ebby [(fmri-analysis-ebby)](https://github.com/hrichardsonlab/fmri-analysis-ebby).

Differences between the pipelines are tracked [here](https://docs.google.com/document/d/1wT7iryNp9Htli7C1AvEz5JnclqSkQy3lulQLU67MuEk/edit?usp=sharing). One detail that is different from the users perspective is that the EBC subject lists don't contain a **sub-** prefix, whereas the subject lists for the other datasets do. The scripts have been adapted to account for this difference.