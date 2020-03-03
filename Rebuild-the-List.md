These instructions are intended for maintainers who wish to rebuild the list after edits to the input files.

1. Save a copy of the existing [FedElemFlowListMaster.parquet](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/fedelemflowlist/output).

2. Check and update the flow list specs in [globals.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/fedelemflowlist/globals.py) to update `list_version` and that flow 
classes are correct.

3. Verify that all files for the flow classes are in input, including those beginning with the flow class name and ending with
'..Flowables.csv', '..FlowablePrimaryContexts.csv', and '..Flowables.csv', along with the two context files,
 `Contexts.csv` and `SecondaryPrimaryContexts.csv`.
 
4. Run the test script [test_input_files.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_input_files.py), to run a series of tests on these input files to make sure they
are valid. Proceed only if all tests pass.

5. Run the [flowlist.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/fedelemflowlist/flowlist.py) script.
 This will rewrite over the output/FedElemFlowListMaster.parquet. 

6. Run the test script [test_flow_list.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/tests/test_flow_list.py)
 script to verify the integrity of the generated flow list.

7. To get standard FlowList output of new flows created and expired flows, you can read the instructions and run 
[compare_old_flowlist.py](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/scripts/compare_old_flowlist.py) 
