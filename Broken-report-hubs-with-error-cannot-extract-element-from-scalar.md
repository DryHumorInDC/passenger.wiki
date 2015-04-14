### ERROR PG::InvalidParameterValue: ERROR:  cannot extract element from a scalar postgresql
- looked here for some answers [Null-safety with JSON and PostgreSQL](http://clarkdave.net/2015/03/navigating-null-safety-with-json-and-postgresql/)
 
### We don't know the reason for this error yet but it has something to do with the document json. It's trying to extract an element from either a "null" value ("key": null) in the json or that the json is empty
The query tries to find the data -> sections -> 0 -> name.

#### What I've checked to find the error
- Copied the db from prod to local
- Run the query on localhost. (Don't get the same error but don't get any documents either).
- Manipulated the query on every json operator to see if it was one of these. No luck
- Changed the standard_sort_column to type json in the function parameters, didn't get the error but no documents either.
- Checked every documents json to see if I could spot the null value. Found some but didn't fix the problem.
- Found some flow columns that were empty with no default value, tried to enter a {} but didn't have any effect.

#### Workaround
- Create new module from scratch
- Change the field id's in the new module to match the old module field id's
- Copy one document at a time over to the new documents table until you find the erroneous document json.
- Remember to check the report hub every time you copy a document over.
- Check the json see if you can spot the error. (We haven't yet)
- After you've copied all the documents over, create the documents that don't work.