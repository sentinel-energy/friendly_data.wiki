# Features to generate the variable name

-   map an index column to a format string, where the values are
    substituted into format string to generate the variable name
    -   a CSV file with alternate, descriptive IAMC compatible names for
        the index column values can be specified
    -   it is also possible to specify a constant value for an index
        column that isn't present in the dataset, however this is
        restricted to the mandatory columns in the IAMC format
-   many-to-one aggregation: many index column values combined into one
    value, and the corresponding numerical value is *summed*.
    -   index columns at different levels cannot be aggregated in this
        manner


# Out of scope

-   generic preprocessing like:
    -   scaling values
    -   formatting string columns
    -   adding new columns that are not part of the IAMC format


# Not possible

-   generating the mapping between names internal to the model to the
    corresponding IAMC variables
    -   I do not think this can be generalised, it has to be done manually