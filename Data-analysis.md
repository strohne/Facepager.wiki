Data analysis is out of scope of Facepager. But you can open the exported files with Excel, SPSS, Stata, R or any analysis program you like. 

Sometimes it is easier to work with the different levels side by side (wide format) instead of one below the other (long format). The following R-Script converts the data from long to wide format. Install R and RStudio, open the script, adjust the filenames and run the script.

```
#
# This script converts csv files of Facepager from long to wide format. 
# It takes the lowest level (e.g. comments) and joins all levels above (e.g. posts, pages, seed) 
# as columns instead of rows.
#


# Load libraries
library(tidyverse)
library(janitor)

# Load data (semicolon as separator)
data.long <- read_csv2("input.csv",na = "None")

# Transform to wide format
maxlevel = max(data.long$level)
for (currentlevel in c(maxlevel:0)) {
  
  # Data of current level
  data.level <- data.long %>% 
    filter(level == currentlevel) %>% 
    rename_all(funs(paste0("level",currentlevel,".",.)))
  
  # Start with lowest level
  if (currentlevel == maxlevel)  {
    
    data.wide <- data.level
    
  } 
  # Join all other levels
  else {
    
    joinby <- paste0("level",currentlevel,".id")
    names(joinby) <- paste0("level",currentlevel+1,".parent_id")
    
    data.wide <- data.wide %>% 
      left_join(data.level,by=joinby)

  }
  
}

# Clean environment
rm(data.level,currentlevel,joinby,maxlevel)


# Remove empty columns
data.wide <- data.wide %>% 
  mutate_if(is.character,na_if,"") %>% 
  remove_empty("cols")

# Save result
write_excel_csv2(data.wide,"output.wide.csv")
```