**Components**
> * Search Terms
> * Commands - What do with search result - Creating Charts, Computing Statistics
> * Functions - Explain how we want to chart, Compute and how to evaluate
> * Arguments - Variables to apply to Functions
> * Clause - How results grouped or defined

**Example: **
> SearchTerms | Commands Functions (Arguments) (as Clause) 
> * `sourcetype=logs* status=200 | stats list(product_name) as "Life" |  top `