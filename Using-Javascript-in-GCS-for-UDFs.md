(Issue #642)

We need to decide on the syntax for this.

For the Python code for a UDF, it seems we want three ways of constructing a UDF:

* the user provides the schema, etc - this is the way used currently where the magic cell code will infer this from the docstrings;
* the user does not provide a schema and supplies the call to bigquery.defineFunction themselves;
* the user provides a GCS URL for the code.

We probably want to use factory methods to support these different cases. For the latter two we will need to infer the output schema so we can generate the correct SELECT f1, f2, ... code for invocation (as well as the call to bigquery.defineFunction if needed), which may require fetching code from GCS. Note that the first two cases should support 0 or more GCS URLs too for support library code.

For UDF magics, one option is to add a named parameter that can occur 0 or more times that specifies the URL of a .js file in GCS. We would then process the cell contents after first prepending the contents of this file(s) - this to support testing - but would record the URLs so that we reference them and not the contents when deploying to BQ (note - this process must be handled by the Python code for UDF, not by the magic code). Another option might be to put these in the cell itself. The advantage I see of the former is that we could reference a support library this way while defining the UDF in the cell (for example), but a disadvantage is that the magic line could get long if we reference multiple URLs. A third option is to mix 'n' match the contents of the cell, maybe using a pseudo-function call like "import(url);".