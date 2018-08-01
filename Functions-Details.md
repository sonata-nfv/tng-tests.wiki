# Functions Details

## Get Packages

### Description
This function will retrieve the packages from the selected environment

### Input
  The environment file 

### Output
  $Result will contain the packages array
  In the console you will see this operation logger info.

### Usage
Example : getPackages "$env"


## Upload Package

### Description
This function will upload a package to the selected environment

### Input
This function requires two entry values:
 1 - the environment file where it will upload the package.
 2 - the package file itself

### Output
  $Result will contain the packages array
  In the console you will see this operation logger info.

### Usage
Example : uploadPackage "$env" "../commons/5gtango-ns-package-example.tgo"
