These are the steps that you need to follow:

1. Install anaconda on your Mac/Laptop/LInux VM (only tested for now on Mac and Linux Ubuntu)

2. create a brand new conda env with
```
conda create -n your_name python==3.9.18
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
* oracledb

```
pip install (name of whl for oracledb)
```
Ignore any warning

