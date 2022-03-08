# Quickstart
To get up and running quickly with default options:

## Pre-requisites
- Ensure you already have Bloodhound and neo4j setup - https://bloodhound.readthedocs.io/en/latest/#install
- Ensure you have python installed
- Upload your SharpHound output into Bloodhound

## Install GoodHound
```
pip install goodhound
```
## Run with basic options
```
goodhound -p "neo4jpassword"
```

This will process the dataset and output 3 csv files in the current working directory.  
- Summary report
- Busiest paths report
- Weakest links report