# Functions Library

We have developed a full library of functions that can be easily imported and used for creating new tests or modify the existing ones.

## Importing the library

The .lib file is located here (https://github.com/sonata-nfv/tng-tests/blob/master/lib/functions.lib)
To import it just need to add this line to your bash scripts:

. ./lib/functions.lib

After that, you will have all the functions available in your bash scripts. 
For usage and additional info about the functions (needed params, return values, etc), you can check the functions details below.

We have a script example here (https://github.com/sonata-nfv/tng-tests/blob/master/lib/test.sh)

# Functions Details

## Get Packages

This function requires and entry value of the environment file where it will check the packages.

Example : getPackages "$env" 


## Upload Package

This function requires two entry values:
 1 - the environment file where it will upload the package.
 2 - the package file itself

Example : uploadPackage "$env" "../commons/5gtango-ns-package-example.tgo"
