# ✅ Remove {parsermd} dependency before it is removed from CRAN

> See "dev/dev_history_parse.Rmd"

- ⚠️ May be mandatory

# ✅ Clean the project

*As a dev, I'd like to know if there are files in my R, tests, vignettes directories, that are not linked to any flat files, and were not defined by the developers to be kept ("keep" field in "config_fusen.yml")* => `check_not_registered_files()`
*As a dev, I'd like a function to delete all files listed by previous function.*

=> See `clean_obsolete_files()` issue [#24](https://github.com/ThinkR-open/fusen/issues/24)

- [x] verify if flat files still exist
- [x] verify if all listed files still exist
- [x] lists all files that will be cleaned and ask
- [x] recommend to commit before clean
- [x] cleans all files listed after yes
- [x] Verify that all files listed in config_file still exist

=> There is no need to verify if functions are still there or not, because everything happens at the scale of the filename

# ✅ Clean package during `inflate()` function:

*As a dev, I would like `inflate()` to delete previous R, test or vignettes files if they are not produced anymore by the flat file. For instance, in case I change the name of a main function or I delete one of them, or I decide I do not want to output a vignette.*

- [x] updates the part dedicated to the corresponding flat file with all files created. 

- [x] List filenames (from this specific flat file) that are removed during this update, verify if they still exists
- [x] Inflate proposes to delete the obsolete files detected

# ✅  Allow to deprecate a flat_file:

=> `deprecate_flat_file()`

- [x] Move it to "dev/flat_history/flat_..."
- [x] Change the path of this file in the config file
- [x] Change status in the config file to "deprecated"
- [x] Clean the "do not edit by hand" => "Originally created from dev/dev_history/flat_..."
- [x] Add "do not edit by hand" and "do not inflate" in the flat file, and comment the complete "inflate" chunk.

# ✅ Allow to rename a flat file properly

- [x] Change the path of this file in the config file
- [x] Change names in the flat file itself
- [x] Change names in the inflated files

# ✅ visual representation of the structure of my package

- [x] As dev, I can have a visual representation of the structure of my package: https://github.com/ThinkR-open/fusen/issues/189

# Others

- [x] dontrun{} integration is not fully clean: https://github.com/ThinkR-open/fusen/issues/183