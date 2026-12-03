# COMP-851-TEAM-Project-
Apache Spark extension for aweSOM: benchmark ensemble self-organizing map training and analyze candidate current sheets in relativistic plasma turbulence.
this COMP 851 project adds Apache Spark to the aweSOM workflow for analyzing relativistic plasma turbulence. It preserves aweSOM’s preprocessing and SOM training operations while using Spark to schedule independent training runs. It also uses Spark DataFrames to summarize published pretrained cluster labels and visualize them alongside signed parallel current.
The project compares Pandas and Spark for postprocessing, and compares sequential, multiprocessing, and local Spark execution for matched training jobs. Its scientific goal is to evaluate whether the recovered structures are consistent with published single- and double-current-sheet signatures. 


Original aweSOM code can be found at this repository: https://github.com/tvh0021/aweSOM.git 
Main paper resource used:  Trung Ha et al 2025 ApJL 985 L31 (DOI 10.3847/2041-8213/add47b)
data download: https://zenodo.org/records/13909411 (https://doi.org/10.5281/zenodo.13909411)
