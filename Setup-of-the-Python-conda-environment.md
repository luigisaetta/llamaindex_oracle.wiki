These are the steps that you need to follow:

1. Install anaconda on your Mac/Laptop (only tested for now on Mac)

2. create a brand new conda env with
```
conda create -n your_name python==3.9
```
3. Activate the env
```
conda activate your_name
```
3. Clone the github repo

Or simply download the file requirements.txt

4. Install all libraries using:
```
pip install -r requirements.txt
```
5. You need to replace two libraries (this step is only needed for LA) 
* oci
* oracledb

```
pip install (name of whl file  for oci)
pip install (name of whl for oracledb)
```
Ignore any warning

