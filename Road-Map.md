# v0.5

=> https://github.com/ThinkR-open/fusen/milestone/2

## Context 

- The aim is to allow to clean the package if users inflated functions from the examples, or if there renamed some function.  
- We want to detect obsolete files in "R/", "tests/" and "vignettes/"
- We want to allow the user to list some files that were not inflated, and directly written in "R/", "tests/" or "vignettes/"

If functions are renamed, old R files stay in the "R/" directory.    
Create a new function to warn if there are functions not in any flat file.  
This function needs to be independent or optional as there may be old functions from before using {fusen}.

## Steps

### config file

- [x] List in a metadata file during inflate (yaml ?):
    - This lists outputs of the flat file
    - This lists scripts that should not be cleaned because manually added

```yaml
flat_add_toto.Rmd:
  R: fun.R, zaza.R
  tests: test-fun.R, test-zaza.R
  vignette: start-fun.Rmd
dont_clean:
  R: my_fun_from_before.R, my_golem_module.R
  tests: test-my_fun_from_before.R
  vignette: Userguide.Rmd
```

### The migration process from previous {fusen} and keep some files

- [x] Detect all R, tests, vignettes files
- [x] Detect files linked to a flat_file to register to "config_fusen.yaml"
- [x] Allow some "keep" files, not created with the fusen process
- [x] Allow to register everything before starting the cleaning process, assuming all files are legitimate:

### The clean function:

=> `clean_obsolete_files()` issue [#24](https://github.com/ThinkR-open/fusen/issues/24)

- [ ] verify if flat files still exist
- [ ] verify if all listed files still exist
- [ ] lists all files that will be cleaned and ask
- [ ] recommend to commit before clean
- [ ] cleans all files listed after yes
- [ ] Add a tool to detect duplicates in "R/" directory. See comment below

=> There is no need to verify if functions are still there or not, because everything happens at the scale of the filename

- [ ] Detect duplicate function names in R files however, just in case. `detect_duplicated_functions()`


### The `inflate()` function:

- [x] updates the part dedicated to the corresponding flat file with all files created. 

- [ ] List filenames (from this specific flat file) that are removed during this update, verify if they still exists
- [ ] Inflate proposes to delete the obsolete files detected
- [ ] Inflate could also run the complete clean ? Maybe not now. Wait for the functions to be extensively tested


## Allow to deprecate a flat_file:

=> `deprecate_flat_file()`

- [ ] Move it to "dev/dev_history/flat_..."
- [ ] Change the path of this file in the config file
- [ ] Clean the "do not edit by hand" => "Originally created from dev/dev_history/flat_..."
- [ ] Add "do not edit by hand" and "do not inflate" in the flat file, and comment the complete "inflate" chunk.


## Inflate all

Issues to be solved: 
* issue [191](https://github.com/ThinkR-open/fusen/issues/191)
* issue [96](https://github.com/ThinkR-open/fusen/issues/96)

- [ ] Detect inflate options in the `inflate` chunk. Make the chunk named `inflate` mandatory 
    - [ ] Allow the inflate option to be listed in the YAML of the flat file
    - [ ] Make sure it is consistent with the ones in the `dev-inflate` chunk
- [ ] Store inflate options so that if I run directly `fusen::inflate()` in the console, it is correctly inflated
- [ ] Inform if previous {fusen} version inflated is not the same as current: Probably need to re-inflate all files for version <= 0.4.1
    - [x] Add fusen Version in DESCRIPTION when inflating
- [ ] Register inflate parameters, so that we can inflate all  
    + https://github.com/ThinkR-open/fusen/issues/96

## Extra features

See https://github.com/ThinkR-open/fusen/milestone/2