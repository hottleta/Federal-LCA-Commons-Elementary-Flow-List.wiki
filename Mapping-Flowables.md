# Pre-Formatting
1. Download the [mapping template CSV](Resources).
2. Paste in your 'source' data using the appropriate [fields](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/format%20specs/FlowMapping.md). The list being mapped is the ‘Source’, while the FEDEFL names are always the ‘Target’.
3. Your flowables must conform to the definition provided in the [EPA Report](https://cfpub.epa.gov/si/si_public_record_report.cfm?dirEntryId=347251&Lab=NRMRL&simpleSearch=0&showCriteria=2&searchAll=elementary+flows&TIMSType=Published+Report&dateBeginPublishedPresented=07%2F31%2F2019), which also provides details the criteria for preferred flowables.

# Flowable Mapping
1. Download the [FEDEFL and All_Mappings CSVs](Resources).
2. You must then go through the process of identifying the appropriate FEDEFL 'TargetFlowName' entries which match the 'SourceFlowName' entries you added to your template in the pre-formatting steps. The FEDEFL and All_Mappings CSVs will ensure you are using mappings that have been developed and verified by FEDEFL maintainers.

If using excel, we recommend using an Index/Match formula across the files to generate the appropriate mappings in your 'TargetFlowName' to your 'SourceFlowName' column.

`=INDEX('TargetFlowName' array in resource files,MATCH('SourceFlowName' entry in mapping template,'SourceFlowName'array in resource files,0))`  

Example formula in cell H2 for 'TargetFlowName' in the template:

`=INDEX('All_Mappings.csv'!$H:$H,MATCH(B2,'All_Mappings.csv'!$B:$B,0))`  

This formula can be applied to the whole list to generate as many mappings as possible, simplifying the process. If you have CAS numbers in your source data you can put them in an additional column in the mapping template and do a match to the FEDEFL file using the CAS numbers. 

[Click here for more info about using an index/match formula.](https://exceljet.net/index-and-match)  

3. In some cases you may not find a match using existing mappings. In these cases we recommend checking the following references to identify the CAS or any synonyms that may be associated with your 'SourceFlowName':

*  [EPA - Substance Registry Services](https://ofmpub.epa.gov/sor_internet/registry/substreg/LandingPage.do)
*  [EPA - Chemistry Dashboard](https://comptox.epa.gov/dashboard)
*  [NIH - PubChem](https://pubchem.ncbi.nlm.nih.gov/)

If you were able to identify a synonym or CAS you can check the FEDEFL CSV again to identify the appropriate 'TargetFlowName'. 

