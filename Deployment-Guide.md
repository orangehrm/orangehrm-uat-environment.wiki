This guide contains the necessary steps to deploy a instance in UAT environment. No product instance should be deployed here. 

1. Select the suitable folder for your instance out of five folders listed below. 
````````````````
html
|
|-- OHRMStandalone
      |-- UAT
      |-- TEST
      |-- PROD
      |-- OPENSOURCE
|-- OpenSourceFreeHosting

2. Add the instance to the folder and rename to the naming convention

  UAT                   - <instance>-<uat>-<server_name>.orangehrm.com
  TEST                  - <instance>-<test>-<server_name>.orangehrm.com
  PROD                  - <instance>-<prod>-<server_name>.orangehrm.com
  OPENSOURCE            - <instance>-<os>-<server_name>.orangehrm.com
  OpenSourceFreeHosting - <instance>-<freehost>-<server_name>.orangehrm.com

(Instance name must be unique within a folder)

3. Follow relevant installation procedure

4. Complete foldername will be the URL for the instance.
  EG : https://instance-uat-server_name.orangehrm.com