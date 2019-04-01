### Useful Related R Packages
#### Foundational
- data.table
- ggplot2
- foreach

- stringr
- plyr
- iterators 

#### Project-Specific
- changepoint

### Variables.R File
This file contains a number of constants - either project-specific or method-specific. It includes the themes used in raster plotting (and other plots) for ggplot2.


## Entrypoint
The `playground.R` file is the entrypoint to the project. It is a slightly-messy file where I would work through ideas and code and pull it out to other files/modules. It's a great place to start working on the the project by sequentially running the lines of code from top to bottom. 

### Loading `Slp.01.csv` files for each subject
Make sure that line https://github.com/bwhsleepamu/sleep.tools/blob/b0d3e3801f60fd9c0daffe9d5c63e7eccfb3ef38/R/playground.R#L7 creates viable file paths that link to the `Slp.01.csv` files for that subject. 
