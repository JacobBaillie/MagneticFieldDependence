Data pipeline for magnetic field experiments.

Magnetic field experiments are expensive per day and therefor have limited runtimes. Experiments must be performed rapidly and carefully to ensure observable (PL data) is collected correctly and is high quality. Decisions must be made quickly in real time to ensure all data is collected. However, these data are typically more complex due to the added magnetic field and requires more advanced workup and analysis. This process is slow and performed manually and no automated ETL exists. Users are typically more tired and stressed due to long hours and time-pressures.

Goal: Prepare an ETL data pipeline to expedite analysis, improve decisions, and reduce workload.

Built and deployed automated, real-time Python pipelines for mixed-format and unstructured data. 
Provides preliminary single-spectrum workup EDA (noise assessment, feature extraction goodness of fit, baseline subtraction, smoothing) for data tuning. 
Incorporates magnet logs with continuous spectrum collection (mixed data correlated by time), performs pre-processing, and transforms the data into a comprehensible form. 
Designed for adaption to varying magnetic field (field-dependence), varying light source over time (pulsed experiment). 
Compatible with higher-dimensional experiments: temperature _vs_ field _vs_ observables or power _vs_ field _vs_ observables). 
Simulated data was created prior to runtime to test the pipeline.

Result: Project runtime and costs reduced by 30% and users report significantly easier analysis and greater confidence.
