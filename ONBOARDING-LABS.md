Important intersections with the code occur at devconfig.py, interfaces, google drive  This page aims to provide a step-by-step on how to 'escalate' a new lab using V2.

This site is a clone of 'ONBOARDING-LABS.md' from [ESCALATE_Capture](https://github.com/darkreactions/ESCALATE_Capture/wiki/ONBOARDING-LABS). Last updated on May 26th, 2020.  Report V1.11 


**It is vital that old experiments can still be handled regardless of changes to the code.**

**Changes to inventories, folders, devconfig, code, etc should be validated using pytest!**

## General Authentication Setup
1. Create a google api access keys using [google developer console](https://console.developers.google.com)
<p align="center">
  <img width="600" height="375" src="https://www.dropbox.com/s/jlgdwm9tyy8wmig/SetupClientSecrets.png?raw=1">
</p>

<p align="center">
  <img width="500" height="375" src="https://www.dropbox.com/s/8fqb49zb8j4bqop/SetupCreds.png?raw=1">
</p>

## Specifics for setting up a new lab
1. Create a google drive directory architecture (place to store things)
<p align="center">
  <img width="125" height="175" src="https://www.dropbox.com/s/l3qhlar35ig5z8j/FolderExamples.png?raw=1">
</p>

2. Set permissions on folders appropriate for the labs needs - this includes giving access to the api keys from step 1 above

3. Create the following:

    - [template chemical inventory](https://drive.google.com/open?id=1doZktvqGj8Tfzt6dFl7iiOMkGdfiFKtmuHNA21rewzY) (headers are vital here! - place in 0-Inventory) 

    - capture interfaces - these are recommended to go in a 'Templates' folder inside of 1-Dev or 0-Inventory folder UID will be used in devconfig [default examples](https://drive.google.com/open?id=1pXuPt3BStuDrrn2i8dzU9CTP3wI-2TsY)

4. Update the `devconfig.py` with the new lab folder locations, UIDs can be found at the end of the folder web addresses. 

5. Test the configuration.  Once working, submit a merge request to have the `devconfig.py` updated!

## Capture
1. Create an example run submission template (language matching what the user needs)
1. New labs should ALWAYS be based on HC/LBL template, MIT has special conditions in the code
   - See expworkup.createjson.parse_exp_volumes function to generalize
2. Test the run generation in the 1-Dev folder
3. Move to the 4-Data folder

## Report
1. Options to update naming schemes in `dataset_rename.json`, toggle on --raw 1 to see what columns are generated, adjust naming here
2. Options for feature generation in `type_command.csv`.  This is tricky, change one thing at a time until you figure out how it works.  A 'failure' is when the column headers don't auto rename.  Be sure to enable `--raw 1` when developing to see columns that aren't fitting the `_feat_` header namespaces.
3. Ensure validation.  This will avoid the message: 'Files failed to validate'.
   - This error is OK. This means that some data did not meet a more rigorous quality check. The exact validation infractions can be be found in the logfile of the run (`/logging/REPORT_LOG.txt`) by searching for "tests.validation.validation". The error message is a python cerberus schema validation.
   - This cannot be disabled (except by commenting out validation code), but adding the correct validation to `./tests/validation/schemas.py` can resolve the issue. Please see included examples for more information.

 

## Incorporating new labs into pytest
[Documentation of the example folders considered during development](https://docs.google.com/document/d/1DpFLx3LSE0PzS7E5SxPFKVUgPGIbsYI0NnEI3zJMA6k/edit) should be maintained to ensure that the report code can handle older experimental variants as well as new ones. Run `pytest` in the report branch to see how this should work before making changes to the [4-DebugData folder](https://drive.google.com/drive/folders/1rPNGq69KR7_8Zhr4aPEV6yLtB6V4vx7k).

There are rudimentary validation processes in place using 'pytest'.  Running pytest will use the experiments in [4-Data dev folders](https://drive.google.com/drive/folders/1rPNGq69KR7_8Zhr4aPEV6yLtB6V4vx7k) -- this also will include using the referenced chemical inventories in `devconfig.py`.  Adding a new experiment type should include updating the [documentation of the example folders](https://docs.google.com/document/d/1DpFLx3LSE0PzS7E5SxPFKVUgPGIbsYI0NnEI3zJMA6k/edit) as well as adding the example experiment to [4-DebugData folder](https://drive.google.com/drive/folders/1rPNGq69KR7_8Zhr4aPEV6yLtB6V4vx7k). A brief overview of what is needed:

1. Add description of what the example experiment is testing to the [documentation](https://docs.google.com/document/d/1DpFLx3LSE0PzS7E5SxPFKVUgPGIbsYI0NnEI3zJMA6k/edit)
2. Update the `devconfig.py` to ensure that the correct inventory and details for the associated lab is being described
3. Run `pytest` and ensure that historical runs are unaffected by changes to `devconfig.py` 
4. Add COMPLETED experiment to the [4-DebugData folder](https://drive.google.com/drive/folders/1rPNGq69KR7_8Zhr4aPEV6yLtB6V4vx7k)
5. Make any changes to code to parse the new experiments.  Run `pytest` and ensure that old runs are unaffected. 
6. **Additional debugging will likely be required if new files are being parsed. Ensure that no errors are detected before updating progressing**
6. Run report to generate a new `REPORT_DEV.csv` , update the `devreport_<date>.csv` file in `./tests/` to include the new experiments.

    `python runme.py dev -d dev --raw 1 --debug 1`

Schemas in `ESCALATE_report/tests/validation/` can be updated to update some of the inline validation.  A document describing general ESCALATE data structures [can be found here](https://github.com/darkreactions/ESCALATE_Capture/blob/master/capture/DataStructures_README.md)

Be sure to add any new functionality which should be tested to the [dev dataset](https://drive.google.com/drive/u/1/folders/1ja-IJ-vqcCd6N5iy5qPs4fIuwj5GJXmD).  Existing notes are available on [Using-Development-Environment](https://github.com/darkreactions/ESCALATE_Capture/wiki/Using-Development-Environment) (i.e., making sure that both capture and report continue to support older data and new data).

Adding support for new lab is still a cumbersome process. There are a few places where the notation remains unclear and where the devconfig appears to be redundant.  Please feel free to create and issue to resolve this problem.