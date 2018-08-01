# Functions Details

## Get Packages
### Description
This function will retrieve the packages from the selected environment
### Input
  The environment file 
### Output
  * $Result will contain the packages array
  * In the console you will see this operation logger info.
### Usage
Example: getPackages "$env"

## Get Services
### Description
This function will retrieve the servicies from the selected environment
### Input
  The environment file 
### Output
  * $Result will contain the servicies array
  * In the console you will see this operation logger info.

### Usage
Example: getServices "$env"
## Get Policies
### Description
This function will retrieve the Policies from the selected environment
### Input
  The environment file 
### Output
  * $Result will contain the Policies array
  * In the console you will see this operation logger info.
### Usage
Example: getPolicies "$env"

## Get SLAS
### Description
This function will retrieve the SLAS from the selected environment
### Input
  The environment file 
### Output
  * $Result will contain the SLAS array
  * In the console you will see this operation logger info.
### Usage
Example: getSlas "$env"



## Upload Package
### Description
This function will upload a package to the selected environment
### Input
 * The environment file where it will upload the package.
 * The package file itself
### Output
  * $Result will contain the packages array
  * In the console you will see this operation logger info.
### Usage
Example: uploadPackage "$env" "../commons/5gtango-ns-package-example.tgo"
