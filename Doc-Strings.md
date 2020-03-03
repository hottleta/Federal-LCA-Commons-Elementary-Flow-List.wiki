<i>generated from v1.0-rc</i> 

## fedelemflowlist module

DESCRIPTION
    Allows retrieval of the Federal LCA Commons flow list and mapping files
    in standard pandas dataframe formats, defined within format specs

PACKAGE CONTENTS
    contexts
    flowlist
    globals
    jsonld
    uuid_generators

FUNCTIONS

    get_flowmapping(source=None)
        Gets a flow mapping in standard format
        Looks for a dataframe of the mapping file specific to the source
        If a source list is provided, it returns only the desired mappings
        Returns an error if specified source does not equal the source name
        :param source: Name of source list in
        :return: standard Flow Mapping dataframe

    get_flows(preferred_only=None)
        Gets a flow list in a standard format

        Returns the full master flow list unless preferred flows is lists
        :param preferred_only:
        :return: standard Flow List dataframe

    write_jsonld(flows, path, mappings=None)
        Writes a standard openLCA JSON-LD zip archive with elementary flows and optionally
         flowmappings

        :param flows: standard pd Flow List dataframe, generally from get_flows()
        :param path: path and filename with .zip extention, e.g. 'c:users/mai/fedcommonsflows.zip'
        :param mappings: standard pd Flow Mapping dataframe , generally from get_flowmapping()
        :return: writes out .zip file

NAME
    fedelemflowlist.flowlist

DESCRIPTION
    Generate the elementary flow master list as a pandas dataframe from input files
    Write it to the output folder

NAME
    fedelemflowlist.analysis.flow_list_analysis

DESCRIPTION
    Functions to perform analysis of a flow list

## scripts

NAME
    scripts.add_uuid_to_flowmapping

DESCRIPTION
    Gets Fed Commons Flow UUID from mapping list and adds it to mapping file(s).
    Mapping file must already conform to mapping format

NAME
    scripts.extract_flow_data_from_Excel

DESCRIPTION
    Flow data were originally developed in Excel. This script extracts those data
    and writes them to CSV files.
    WARNING: This will replace the existing input files
    The flow class files should match the class names in the flowlistspecs

NAME
    scripts.summarize_flowlist

DESCRIPTION
    Uses fedelemflowlist analysis functions to perform and export basic analysis

NAME
    scripts.write_preferred_flows
    
DESCRIPTION 
    Writes preferred flows to a JSON-LD archive in the output folder

## tests

NAME
tests.test_flow_list - Tests the stored flow list to provide quality assurance

NAME  
tests.test_flow_mappings - Tests the stored flow mappings to provide quality assurance

NAME
tests.test_input_files - Tests for input files used to build flow list to provide quality assurance

NAME
tests.test_writing_jsonld - Tests for that flows and mappings are written as expected to JSON-LD archives
