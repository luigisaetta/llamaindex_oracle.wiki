To setup the environment for the demo

1. Create the schema in the Oracle DB

I'm using a schema whose owner is "vector". You can use whatever you want, but in your directory, where you run NB and Python code, you need to have a file called config_private.py, where you set
* DB_USER (e.g: vector)
* DB_PWD
* DB_HOST_IP
* DB_SERVICE
* ENDPOINT (for GenAI service)
* COMPARTMENT_OCID

Using sqlplus you can create the tables with the script **create_tables.sql**

2. For the local conda environment see: requirements.txt (WIP)

For Oracle Vector DB and GenAI LA we need to use:
* oracledb version: 2.0.0.dev20231121
* oci version: 2.112.1+preview.1.1649