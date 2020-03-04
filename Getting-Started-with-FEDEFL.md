The FEDEFL is developed using a Python package. The code generates a standardized elementary flow list for use in LCA datasets as well as mappings to convert records from other sources. This list supports the Federal LCA Commons, where flows from the active version of the flow list produced by this package can be found in formats for use in LCA software. Standard formats for a Flow List and a Flow Mapping are defined and provided in the repository. Standard formats are also described for the input files used in building the flow list and implemented as CSV files in the input directory. This enables dynamic updates to the list, allowing users to add or change flows within their own projects or to submit new flows for review and inclusion in the FEDEFL releases.

The version of the package (see Releases) corresponds to the version of the flow list that it provides. The complete or 'master' list contains all valid flows, where the 'preferred' flows are the recommended flows for use in LCA data. The FEDEFL script can export complete or subsets of the flow list and mapping files as a ZIP archive of JSON-LD files conforming to the openLCA software.

The background and methodology behind creation of the flow list, as well as a summary of the flow list itself can be found in the USEPA Report 'The Federal LCA Commons Elementary Flow List: Background, Approach, Description and Recommendations for Use'

# Download for Use

The current FEDEFL release is available on the Federal LCA Commons here:
[FEDEFL on the Federal LCA Commons](https://www.lcacommons.gov/lca-collaboration/Federal_LCA_Commons/elementary_flow_list/datasets)


Simply click “Download” and select the format you prefer. JSON-LD is recommended for use with openLCA. Create a new database in openLCA, selecting ‘Units and flow properties’ under the ‘Database content’ category, then import your JSON_LD file to get started.


The TRACI LCIA method is also available on the Commons mapped and ready to use with the FEDEFL. It can be found here:
[TRACI on the Federal LCA Commons](https://www.lcacommons.gov/lca-collaboration/US_Environmental_Protection_Agency/TRACI/datasets)


To learn more about the Federal LCA Commons click here:
[About the Federal LCA Commons](https://www.lcacommons.gov/about-us-0)


# Mapping a Dataset

This section provides guidance to users interested in generating a mapping of their own dataset or existing openLCA projects to the FEDEFL. This will enable integration with the current repositories on the Federal LCA Commons that were generated using the FEDEFL.

## Resources for Mapping

Template description  
link to template


FEDEFL description  
link to FEDEFL CSV


All mappings description  
link to all mappings CSV


## Preparing Source Data

* Collecting new data
* Converting existing data
* openLCA export using a python script 

1. Download the [mapping template CSV](Resources).
2. Paste in your 'source' data using the appropriate [fields](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/blob/master/format%20specs/FlowMapping.md). The list being mapped is the ‘Source’, while the FEDEFL names are always the ‘Target’.
3. Your flowables must conform to the definition provided in the [EPA Report](https://cfpub.epa.gov/si/si_public_record_report.cfm?dirEntryId=347251&Lab=NRMRL&simpleSearch=0&showCriteria=2&searchAll=elementary+flows&TIMSType=Published+Report&dateBeginPublishedPresented=07%2F31%2F2019), which also provides details the criteria for preferred flowables.


## Mapping Flowables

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


## Mapping Contexts

info about mapping contexts


## Generating a JSON-LD File



Link to Jupyter binder folder

Once your JSON-LD file is generated you will be able to utilize the [flow mapping feature](http://www.openlca.org/) in openLCA to link your previous flows ("SourceFlowName") to your newly created FEDEFL flow mappings  in your openLCA databases. This will allow you to use the currently available Federal LCA Commons resources that have been built using the FEDEFL.


<iframe width="560" height="315" src="https://www.youtube.com/embed/cablDS4Z04M" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>