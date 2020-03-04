# Pre-Formatting
1. Download the [mapping template CSV](Resources).
2. Paste in your 'source' data using the appropriate [fields](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/format%20specs/FlowMapping.md). The list being mapped is the ‘Source’, while the FEDEFL names are always the ‘Target’.

# Flowable Mapping
1. Download the [FEDEFL and All_Mappings CSVs](Resources).
2.  If using excel, we recommend using an Index/Match formula across the files to generate the appropriate mappings in your 'TargetFlowName' to your 'SourceFlowName' column.

`=index(FEDEFLnames in resource files,match('SourceFlowName' entry in mapping template,'SourceFlowName'array in resource files,0))`

[Click here for more info about using an index/match formula.](https://exceljet.net/index-and-match)
3. 


