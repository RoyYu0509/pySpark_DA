# PySpark DA Project
<img width="1280" height="542" alt="image" src="https://github.com/user-attachments/assets/e756e5a0-aa3c-4f5d-9368-af9eb6c6c0ec" />

This repo contians the two notebooks for replicating the data modelling experiments on the geosceince data. 
See **Distributed Weather Forecasting Using Apache Spark MLlib** for a more detailed report.

## Follow the steps below to replicate the results:
1. Create a data cluster that has:
    i). At least 120GB YARN memory (request quota from google if needed).
    ii). Enable Jupyter Notebook and Spark performance enhancements.
2. Enter the Jupyter Lab
3. Run `to_parquet.ipynb`, to convert the raw csv files to parquet files, remembered to change the firt cell's paths `SRC_GLOB`(where raw csv files are stored)  and `OUT_DIR`(where you want to stored the converted parquet data files).
4. Run `run.ipynb` to conduct the data modellig experiment, remember to change the first cell's path `SRC_GLOB` to last notebook's `OUT_DIR` path address.

If a spark session is stuck or disconnected, remember to go to the terminal and kill the current job with its application id, then re-run the script.
