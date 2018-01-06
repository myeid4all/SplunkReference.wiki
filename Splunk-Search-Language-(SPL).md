**Components**
> * Search Terms
> * Commands - What do with search result - Creating Charts, Computing Statistics
> * Functions - Explain how we want to chart, Compute and how to evaluate
> * Arguments - Variables to apply to Functions
> * Clause - How results grouped or defined

**Example: **
> SearchTerms | Commands Functions (Arguments) (as Clause) 
> * `sourcetype=logs* status=200 | stats list(product_name) as "Life" |  top 
**Color Codiing**
> * Boolean or Command Modifier - Orange - ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)
> * Commands - Blue - ![#1589F0](https://placehold.it/15/1589F0/000000?text=+)
> * Command Arguments - Green - ![#c5f015](https://placehold.it/15/c5f015/000000?text=+)
> * Function - Purple

```diff
+ Green
- Red
```

**Multiline** - Use `crtl + \ (backslash)`
```
Ex: index=main
      | timechart
```
**Search Limitations**
>`Search Command | Command/Function | Command/Function`

**Field Commands / Extraction** 
> `fields` to include or exclude fields - Based on it, side bar and search field will be displayed

Example: `fields - host source`

````
index="index_testuploadlog" (sourcetype="testuploadlog") 
| fields host source _raw
````

**Table Command** - Displays results in tabled format 
````
index="index_testuploadlog" (sourcetype="testuploadlog") 
| fields - host source | table date_year date_month date_hour
````

**Rename** - Rename result fields 
> `rename as newname`
````
index="index_testuploadlog" (sourcetype="testuploadlog") 
| fields - host source | table date_year date_month date_hour | rename date_year as "Year"
````