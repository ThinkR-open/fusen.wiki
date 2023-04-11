# Emoji Legend

* ✅ Done
* ⚠️ We faced a problem, and took more time than estimated
* ⏳ Number of days estimated for a section
* 🟣 We are on it at the moment
* 🔴 You decided that we will not realise it
* ⏸️ You decided it is not mandatory, but nice if we have time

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

### ✅ config file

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

### ✅ The migration process from previous {fusen} and keep some files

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


## 🟣 Inflate all

### ✅ Step 1

* Adapt `config_fusen.yml` to deal with `fusen::inflate()` parameters
- [x] Change `fusen::df_to_config()`, which generates `config_fusen.yml` to take into account the inflate parameters
- [x] Modify the unit tests accordingly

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

### 🟣 Step 2 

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

### 🟣 Step 3

* We need to be able to read the inflate parameters in the `config_fusen.yml` in order to inflate all the "active" flat files listed in this config file
- Pre-requisite for this step : having inflated each flat file individually, hence the `config_fusen.yml` contains the inflate parameters
- See how to deal with this step in the future, to remove this pre-requisite

See issue [#96](https://github.com/ThinkR-open/fusen/issues/96).

A sub-issue is needed based on the reading of the config_fusen.yml inflate-related parameters.

done here : https://github.com/ThinkR-open/fusen/issues/198

-> `read_inflate_params()` returns a named list which will be used in the next step of the inflate_all function


`inflate_all()`

See issue [#96](https://github.com/ThinkR-open/fusen/issues/96), for the 1st version of the `inflate_all()` function.

The final function should be something like this:

`inflate_all(config_fusen_yaml = ...., default_parameters_if_missing = c("yes", "no", "ask"))`

- `default_parameters_if_missing = "yes"` : if a flat file has no inflate parameters, it is inflated with `inflate()` default parameters
- `default_parameters_if_missing = "no"` : if a flat file has no inflate parameters, it is ignored and the user is warned
- `default_parameters_if_missing = "ask"` : for each flat file with no inflate parameters, there is a prompt asking the user what must be done

Issues to create:

- `inflate_all()`, with no option  `default_parameters_if_missing` at first (we will mimic `default_parameters_if_missing = "no"`) ->  issue [#96](https://github.com/ThinkR-open/fusen/issues/96)
- adding the option `default_parameters_if_missing`

Tests to be made : 

- `inflate_all()` when no config_fusen.yml exists -> error

- start from a clean package created with {fusen}
  + create a flat file
  + inflate it individually -> config_fusen.yml contains the inflate parameters
  + add a new function in the flat file
  + run inflate_all 
  + check whether the new function exists in config_fusen.yml, R/, tests/ and man/

- start from a clean package created with {fusen}
   + create 2 flat files in a dev/ folder
   + used a predefined config_fusen.yml which looks like `system.file("inflate_all/config_fusen_with_inflate_parameters.yaml", package = "fusen")`. i.e in this file we have inflate parameters for one file and nothing for the other
   + after `inflate_all()` we must find the functions of only the flat file for which inflate parameters where stated in config_fusen.yml, in R/, tests/ and vignettes/

- check if we can account for vignette_name = c("name" = "index") format

- check the behaviour of `inflate_all()` when the following situation occurs : "I foresee a problem in using the "basename" of the pkg when we will want to run inflate_all(), depending on from where we run it, but I am sure we will detect it when we will really implement it... I guess, this PKG parameter may not be stored, and the user will have to define it in function inflate_all by themselves"



Tests when the option `default_parameters_if_missing` will be available : 


- start from a clean package created with {fusen}
 + create 2 flat files in a dev/ folder
 + used a predefined config_fusen.yml which looks like `system.file("inflate_all/config_fusen_with_inflate_parameters.yaml", package = "fusen")`. i.e in this file we have inflate parameters for one file and nothing for the other
  + if default_parameters_if_missing = "yes", after `inflate_all()` we must find the functions of all the flat files in config_fusen.yml, R/, tests/ and man/, with default values for inflate() for the flat file which was not listed in config_fusen.yml
  + if default_parameters = "no", after `inflate_all()` we must find the functions of only the flat file for which inflate parameters where stated in config_fusen.yml, R/, tests/ and man/
  + if default_parameters = "ask" -> not sure how to test that, except if we are in interactive mode ?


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