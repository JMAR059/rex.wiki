# Overview of Model

Our relational calculator model offers an extensive string parser to calculate relational algebra queries in a tree structure. This allows a view into each seperate operation to analyze and understand each step in the query. Each operation uses Pandas dataframes as the data for a relation in order to modify them and save their results. A visual representation of the goal for the model can be found in our [first RCOS pitch](https://docs.google.com/presentation/d/1npq94EpXQy737x0-UECvChAfOH1PbVa03hWvR8iHouc/edit?usp=sharing).

There are some special syntax rules to help with the parser and also mirror the syntax used in the Database Systems class:
- Each operation can be written using its symbol or text representation: (union/∨, intersect/∧, etc.)
- Conditions must be encapsulated with {}: a check for id=2 must be written as {id=2}

### Supported Operations:
* Union (∨): R ∨ S | R union S
* Intersect (∧): R ∧ S | R intersect S
* Difference (-): R - S 
* Select (σ): select_{id = 2} R | σ_{id = 2} R 
* Project (π): project_{id} R | π_{id} R
* Cartesian Product (⨯): R X S | R ⨯ S
* Natural Join (⨝): R * S | R ⨝ S
* Theta Join (⨝_c): R join_{R.id = S.id} S | R ⨝_{R.id = S.id}

### Flow of Model:
1. A query string built from examples like above is passed into the symbolize function. This converts each text represented operation into its symbol, for use in the parser.
2. The cleaned line is passed to the relationalParser, where it gets converted into a tree representation of how the query is built. A dictionary of known relations with dataframes of their data must be provided at parsing time if the result of the query needs to be calculated. The parser returns the head of the tree. Example of known relations dictionary:
```
    dataframeR = pd.DataFrame({'ID': [1, 2, 3],
                        'Name': ['Alice', 'Bob', 'Charlie']})

    dataframeS = pd.DataFrame({'ID': [1, 2, 4],
                        'Age': [25, 30, 35]})
    knownRelations = {}
    knownRelations['R'] = dataframeR
    knownRelations['S'] = dataframeS
```
3. To calculate the results, call .resolve() from the top of the tree to recursively calculate the query from the bottom up. The method call returns the resulting dataframe, however each node holds their own dataframe from each step to analyze how they are calculated. 

Steps 1 and 2 can be found in [relationParsing.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/relationParsing.py), Step 3 can be found in [relationNodes.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/relationNodes.py).