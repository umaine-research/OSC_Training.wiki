![OSC](https://www.osc.edu/sites/default/themes/contrib/osc/logo.svg)




R and RStudio
============
R is a language designed for statistical computing and graphics. The home page for R is at https://www.r-project.org. Currently OSC clusters have multiple versions of R pre-installed.

The current default version of R available on OSC systems:
* Owens: R/3.5.0; rstudio/1.1.380
* Pitzer: R/3.5.1-intel18

| Versions          	| Owens 	| Pitzer 	|
|-------------------	|:-----:	|:------:	|
| R/3.5.0           	|   X   	|        	|
| R/3.5.0-intel18  	|   X *   	|        	|
| R/3.6.0-gnu7.3    	|   X   	|    X   	|
| R/3.6.1-gnu9.1    	|   X   	|        	|
| R/3.6.3-gnu9.1    	|   X   	|    X   	|
| R/4.0.2-gnu9.1    	|   X   	|    X   	|
| R/4.1.0-gnu9.1    	|   X   	|    X   	|
| R/3.5.1-intel18 	|       	|    X *  	|



To see which packages you have installed, run the following command: `ls -ld /users/<ProjectID>/<UserID>/R/x86_64-pc-linux-gnu-library/*/*`

To view available modules, use: `module avail R` or use `module spider R/version` to show how to load the module for a given machine. Feel free to contact [OSC Help](oschelp@osc.edu) if you need other versions for your work.

## Terminal Access

## Interactive R

## RStudio Server




### Useful References
[Quick-R](https://www.statmethods.net/interface/help.html) by DataCamp is a useful starting place
[Efficient R Programming](https://csgillespie.github.io/efficientR/) - O'Reilly book online version

