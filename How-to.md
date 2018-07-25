The Export & Import AX environment configuration was developed by Mathieu Tessier. 

Please see my blog: http://www.mathdax.ca

The tool is a combination of three files : Export script, Import script and a XML configuration file. 

Supports only Dynamics AX 2012 R3

**USAGE**

.\ExportAxConfiguration.ps1 -server SERVERNAME -database AXBUSINESSDATABASENAME -file ENVNAME.xml

.\ImportAxConfiguration.ps1 -file ENVNAME.xml

VERY IMPORTANT TO REVIEW THE OUTPUT FILE. ESPECIALLY THE AOS SERVERS NAME AT THE BOTTOM BECAUSE THE SCRIPT WILL ASK YOU IF YOU WANT TO STOP/START THE AOS SERVICES ON THOSE MACHINES.

YOU CAN ALSO DISABLE FEATURES BY CHANGING THE VALUE FROM TRUE TO FALSE. BY DEFAULT, ALL FEATURES ARE SET TO TRUE

The scripts perform the following operations:

**EXPORT TASKS**
* Exports Admin user
* Exports DATAAREAIDLITERAL value
* Exports PARTITIONIDLITERAL value
* Exports BCProxy system user account
* Exports MR Integration user account
* Exports Workflow system user account
* Exports SSRS servers configuration
* Exports Help server URL
* Exports SCOM AOS server name
* Exports DIXF working path directory
* Exports SMTP configuration
* Exports SSAS servers configuration
* Exports SSAS database configuration
* Exports SSAS connextion string
* Exports EP sites
* Exports GP Global Parameters
* Exports Document Management Configuration
* Exports SharePoint Document Management Configuration
* Exports AIF Web Sites
* Exports Management Reporter URLs
* Exports Version Control configuration
* Exports AOS servers name
* Deletes/Add
* Stop AOS servers (optional)
* Stop MR services (optional)

**IMPORT TASKS**
* Sets AX databases recovery model
* Sets AX databases logical names
* Resets GUID
* Updates DATAAREAIDLITERAL value
* Updates PARTITIONIDLITERAL value
* Truncate Tables
  - EventInbox
  - SysDatabaseLog
  - SysExceptionTable
  - SysClientSessions
  - SysServerSessions
  - SysServerConfig
  - SysClusterConfig
* Delete Batch Jobs with status ENDED or CANCELED
* Set all Batch Jobs status to WITHHOLD
* Update Admin user
* Deletes/Add BCProxy User
* Updates Management Reporter Integration account *see note
* Updates Workflow system account
* Updates Help Server URL
* Updates SCOM AOS server
* Updates DIXF working directory
* Deletes/Adds SSRS servers configuration
* Deletes/Adds EP servers configuration
* Deletes/Adds EP global parameters
* Deletes/Adds SSAS servers configuration
* Deletes/Adds SSAS databases configuration
* Deletes/Adds SSAS connexion string
* Deletes/Adds Document Management Paths
* Deletes/Adds SharePoint Document Configuration
* Deletes/Adds AIF Web Sites
* Deletes/Adds SMTP configuration
* Deletes/Adds MR URLs
* Updates Version Control Configuration
* Start AOS Services
* Start MR Services

**WHAT THE SCRIPT DOES NOT DO**
* Does not export/import users other than 'Admin', BCProxy, MR and Workflow
* Does not grant AOS service account permissions to AX databases
* Does not update TRANSPORTADDRESS values in AIFCHANNEL table
* Does not export/import batch server and cluster configuration
* Does not export/import ARCHIVEPATH values in DOCUTYPE table

**WHAT THE SCRIPT DOES NOT SUPPORT**
* Management Reporter Application and Process services on different machines
* Adding Workflow system account (the script only updates the existing record) - Script will warn you


