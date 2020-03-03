The flow list can be revised by adding to the input files used to build the flow list.
 Edits to these files will update the flow list once it is rebuilt. This process has to be done through forking and a pull request.
  See [Contributing](Contributing).
  
  We recommend these steps:
  
  1. Read the [EPA Report](https://cfpub.epa.gov/si/si_public_search_results.cfm?simpleSearch=0&showCriteria=2&searchAll=elementary+flows&TIMSType=Published+Report&dateBeginPublishedPresented=07%2F31%2F2019)
describing how the flows and contexts are defined. 
  2. Identify the class appropriate to add the flow to, and the appropriate nomenclature or term sources to use. For example, the 
  [EPA Substance Registry Services](https://ofmpub.epa.gov/sor_internet/registry/substreg/LandingPage.do) 'EPA Registry Name'
   is the first choice name for Chemicals.
  3. Identify the [input files](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/fedelemflowlist/input)
   that need to be updated. For new flowables, find the `Flowables` and `FlowablePrimaryContexts` files for the pertinent class. Check very thoroughly to 
    be sure that this flowable is not already in the list. Proceed, if you are certain that it is not present.
   4. Add the new flowable with all fields as a new record in the class `Flowables` file.
   5. Determine which primary contexts it should exist in, and add a record for 
    each primary context to the class `FlowablePrimaryContexts` file. 
   6. If the flow has an alternate unit, add that alternate unit with a conversion factors in `FlowableAltUnits`.
   7. Save these changes, and run the Python script [test_input_files](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_input_files.py)
    to be sure your edits results in valid input files.
   8. After verifying that the input files are valid with the new flowable added, create the pull request to be reviewed
   by one of the list [maintainers](People#maintainers) . Please describe the reason for your change.
       
  Please consult a [maintainer](People#maintainers) if you would like to suggest other flow list changes.
