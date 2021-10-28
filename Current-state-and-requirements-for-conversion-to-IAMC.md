# Features to generate the variable name

-   map an index column to a format string, where the values are
    substituted into format string to generate the variable name
    -   a CSV file with alternate more descriptive names for the index
        column values can be specified
    -   it is also possible to specify a constant value for an index
        column that isn't present in the dataset, however this is
        restricted to the mandatory columns in the IAMC format

# To be implemented: aggregation

-   many-to-one: many index column values combined into one value, and
    the corresponding numerical value is aggregated using the specified
    function like: `sum`, `mean`, etc
-   as discussed, this is not an issue
    <del>association: calliope scenario-names refer to single years (e.g., 2030 or 2050). ECEMF nomenclature requires these to be 
    aggregated into multi-year scenarios. For instance, the "Current Policy" scenario (which they call "diag-NPI") would combine calliope 
    "Current 2030" and "Current 2050" scenario results, in which the 2 years would be treated as sub-dimensions of the upper-level "diag-NPI" 
    scenario.</del>

    <del>The following dictionary maps the association between ECEMF scenario names and scenario names used by us in Euro-Calliope, and shown in 
    the friendly-calliope CSV files:
    `ecemf_scenarios = {'diag-npi': {'2030':'current30', '2050':'current50'},`
                   `'diag-c80-gr5': {'2030':'current30_lowtax', '2050':'current50_lowtax'},`
                   `'diag-c0to80-gr5': {'2030':'current30', '2050':'current50_lowtax'},`
                   `'diag-c400-lin': {'2030':'current30_hightax', '2050':'current50_hightax'},`
                   `'diag-nzero': {'2030': None, '2050':'neutral50'}}`</del>


# not clear if possible
-   there are some many-to-many mappings, my observation is repeats are only when aggregating.  Is this a valid observation?
-   generating the mapping between names internal to the model to the
    corresponding IAMC variables
    -   not clear how this can be generalised
