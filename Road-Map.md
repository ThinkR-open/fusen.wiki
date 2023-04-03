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
- [ ] Store inflate options in the flat file header so that if I run directly `fusen::inflate()` in the console, it is correctly inflated


## Allow to deprecate a flat_file:

=> `deprecate_flat_file()`

- [ ] Move it to "dev/dev_history/flat_..."
- [ ] Change the path of this file in the config file
- [ ] Clean the "do not edit by hand" => "Originally created from dev/dev_history/flat_..."
- [ ] Add "do not edit by hand" and "do not inflate" in the flat file, and comment the complete "inflate" chunk.


## Inflate all

### Step 1

* Adapt `config_fusen.yml` to deal with `fusen::inflate()` parameters
- [ ] Change `fusen::df_to_config()`, which generates `config_fusen.yml` to take into account the inflate parameters
- [ ] Modify the unit tests accordingly

Issue [#194](https://github.com/ThinkR-open/fusen/issues/194)

Work remaining to be done:

:white_check_mark:  Fonctions are working

:warning: Unit tests to clean / reorganize according to PR #195. Documentation to update

:hourglass_flowing_sand: Time needed : 0.5 day


To be done in next dedicated time:

* show an example of how can I can use  df_to_config() with a list of inflate_parameters
* add a specific test for it
* add documentation if appropriated


* show an example of how can I can use  update_one_group_yaml() with a list of inflate_parameters
* add a specific test for it
* add documentation if appropriated


* reply to statnmap comments : https://github.com/ThinkR-open/fusen/pull/195

### Step 2 

* `fusen::inflate()` should be able to write its parameters into `config_fusen.yml` through `fusen::df_to_config()`
- See how `fusen::inflate()` already writes into `config_fusen.yml`
- Related issue [#190](https://github.com/ThinkR-open/fusen/issues/190)

Issue [#196](https://github.com/ThinkR-open/fusen/issues/196)
 
Work remaining to be done:

:white_check_mark:  Fonctions are working

:warning: Unit tests to clean / reorganize according to PR #195. Documentation to update

:hourglass_flowing_sand: Time needed : 0.5 day

To be done in next dedicated time:

* add a specific test for how inflate parameters are put into config_fusen.yaml
* add documentation if appropriated

### Step 3

* We need to be able to read the inflate parameters in the `config_fusen.yml` in order to inflate all the "active" flat files listed in this config file
- Pre-requisite for this step : having inflated each flat file individually, hence the `config_fusen.yml` contains the inflate parameters
- See how to deal with this step in the future, to remove this pre-requisite

See issue [#96](https://github.com/ThinkR-open/fusen/issues/96).

A sub-issue is needed based on the reading of the config_fusen.yml inflate-related parameters.

e.g as dev I want a function to be able to read the inflate parameters present in the config_fusen.yml

-> returns a named list which will be used in the next step of the inflate_all function

done here : https://github.com/ThinkR-open/fusen/issues/198


inflate_all

* take as input the list created previously
* uses a base R equivalent of purrr::walk to inflate each file (see https://purrr.tidyverse.org/articles/base.html)
* warns the user if the list is empty --> if no parameters have been listed, should we used the default parameters ? and let the user know ? something which will probably depend on whether the session is interactive or not
* tells the user the list of flat files which will be inflated --> sub issue
* tells the user if there are flat files in the dev/ folder which are not listed in the config file   --> sub issue

Work remaining to be done:

- code
- doc, tests
- documentation with dev choices explained

:hourglass_flowing_sand: Time needed : 1.5 day


Closed issues:

https://github.com/ThinkR-open/fusen/issues/192 

In this issue, I tried to parse the content of the `inflate` chunk. We changed the way we want to reach our goal to have an `inflate_all`, but it could still be useful in a transition phase.


---
~~- [ ] Detect inflate options in the `inflate` chunk. Make the chunk named `inflate` mandatory~~
~~- [ ] Allow the inflate option to be listed in the YAML of the flat file~~
~~- [ ] Make sure it is consistent with the ones in the `dev-inflate` chunk~~

- [ ] Inform if previous {fusen} version inflated is not the same as current: Probably need to re-inflate all files for version <= 0.4.1
    - [x] Add fusen Version in DESCRIPTION when inflating
- [ ] Register inflate parameters, so that we can inflate all  
    + https://github.com/ThinkR-open/fusen/issues/96

## Extra features

See https://github.com/ThinkR-open/fusen/milestone/2