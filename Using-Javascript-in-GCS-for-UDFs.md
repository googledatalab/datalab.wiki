(Issue #642)

We need to decide on the syntax for this.

For the Python code for a UDF, it seems we want three ways of constructing a UDF:

* the user provides the schema, etc - this is the way used currently where the magic cell code will infer this from the docstrings (in addition, we may now want to support additional GCS URLs for support library code);
* the user does not provide a schema in docstrings, but does so explicitly by supplying the call to bigquery.defineFunction themselves (and similarly may have additional GCS URLs for support library code); 
* all the code is in GCS, and the user provides one or more GCS URLs.

We probably want to use factory methods to support these different cases. For the latter two we will need to infer the output schema so we can generate the correct SELECT f1, f2, ... code for invocation, so even if we are telling BQ to use code from GCS we likely will have to fetch this code ourselves and preprocess it, looking for schema docstrings and/or bigquery.defineFunction calls.

Internally we should still be able to use our UDF class but must augment it with the list of GCS URLs.

For UDF magics, we need to add the ability to specify GCS URLs. One option is to add a named parameter that can occur 0 or more times that specifies the GCS URL(s). Another option might be to put these in the cell itself. As the cell is currently used for JS, the former supports mixing GCS and Javascript easily but has the disadvantage that the magic line could get long if we reference multiple URLs. If we went with the latter we may want to support "mix 'n' match"ing in the contents of the cell, maybe using a pseudo-function call like "import(url);".
