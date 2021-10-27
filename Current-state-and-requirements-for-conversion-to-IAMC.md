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

# not clear if possible

-   generating the mapping between names internal to the model to the
    corresponding IAMC variables
    -   not clear how this can be generalised
