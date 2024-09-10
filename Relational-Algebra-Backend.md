# Overview of Model

Our relational calculator model offers an extensive string parser to calculate relational algebra queries in a tree structure. This allows a view into each seperate operation to analyze and understand each step in the query. Each operation uses Pandas dataframes as the data for a relation in order to modify them and save their results in each step. A visual representation of the goal for the model can be found in our [first RCOS pitch](https://docs.google.com/presentation/d/1npq94EpXQy737x0-UECvChAfOH1PbVa03hWvR8iHouc/edit?usp=sharing).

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
1. A query string is passed into the symbolize function. This converts each text represented operation into its symbol, for use in the parser.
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
3. To calculate the results, call .resolve() from the top of the tree to recursively calculate the query from the bottom up. The method call returns the resulting dataframe, however each node holds their own dataframe from each step to analyze how they are calculated. This method also uses [booleanNodes.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/booleanNodes.py) and [booleanParsing.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/booleanParsing.py) to handle the logic of the conditionals.

Steps 1 and 2 can be found in [relationParsing.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/relationParsing.py), Step 3 can be found in [relationNodes.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/relationNodes.py).


# Relation Nodes and Tree

### Class Structure
The query representation in a tree is made up of relation nodes. These nodes represent either an operation(union, select, join) where it's children are the dataframes/relations they are acting on, or if they are a leaf node, they should represent a known relation (such as R, S, T) that is from a given relations dictionary. The nodes are built using inheritance in order to have the tree work with pointers and group similar operations into the same class.

```mermaid
classDiagram
    relationNode <|-- setOperation
    relationNode <|-- singleOpNode
    relationNode <|-- joinOpNode
    relationNode : String userInput
    relationNode : pd.DataFrame resultDF
    relationNode : resolve()
    joinOpNode <|-- joinOpWithConditionNode
    class setOperation{
      String setOp
      relationNode LHSVariable
      relationNOde RHSVariable  
    }
    class singleOpNode{
      String singleOp
      String condition
      relationNOde SingleVariable  
    }
    class joinOpNode{
        String joinOp
        relationNode LHSVariable
        relationNode RHSVariable
    }
    class joinOpWithConditionNode {
        String condition
    }
```
### Available Nodes
The nodes' most important attributes are the resultDF, pointers, and 'op' symbol, as those are what are used to run the operation functions on the dataframes found in [dataframeOperations.py](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/dataframeOperations.py). The logic done on these tables is done to simulate the exact relational algebra logic learned in class. These, along with the groupings of the classes, are:
- setOperation:
  - Union: Rows found in both relation 1 and 2
  - Difference: All rows that are in relation 1 but not relation 2
  - Intersection: Rows found in relation 1 and 2, but not both
- singleOpNode:
  - Project: All rows from one relation with only the filtered columns
  - Select: All rows from one relation matching the given condition
- joinOpNode:
  - Cartesian Product: The combination of combining all rows in relation 1, with all rows in relation 2. Any columns with the same name will be differentiated with a 1 and 2 appended (R X S with column D, will have D1 and D2)
  - Natural Join: All rows from relation 1 and 2 that have the same value on their shared columns
- JoinOpWithConditionNode:
  - Theta Join: The cartesian product of relation 1 and 2 with rows filtered by the given condition

# Relational Algebra Parser

### Algorithm Overview
The relational algebra parser works similarly to any basic text parser, finding patterns by going one character at a time, building components from the next characters as the syntax allows, then repeating the process. The parser is no different, with the the rules of syntax being that of relational algebra in the Database Systems class. The following flow diagram has been constructed pseudo overview of the algorithm in code. Boxes indicate components/'building modes' of what is being built from the next few characters, and arrows represent conditions for the characters that trigger the parser to decide what the next component is. For example, the start of a query (thus the parser) can be begin with an operation character or a relation, but this depends on whether what was found was a singleton operation symbol or a first valid character of a relation. If the parser finds something else other than the paths going out of it, an value error will occur.

```mermaid
flowchart TD
    A{Start} -->|singleton operation| operation[operation]
    A --> |valid relation character| Relation[Relation]
    Relation --> |non singleton operation| operation[Operation Symbol]
    operation --> |possible needed condition|condition[Condition]
    operation --> |valid relation character| Relation
    condition --> Relation
    Relation -.-> |singleOp or two relations already found|Build
    Build --> |non singleton operation|operation
    Build -.-> |end of input line| End{Done}
```

### Parser Components

The parser will hold variables for a Left Hand Side (LHS) and Right Hand Side (RHS) relational nodes, operation symbol/character, and a condition string. Stepping through the input string, the parser will fill these to build new a new relation node and put it in place of the LHS variable, looking for its next operation and RHS variable. Each mode can be explained with relational algebra syntax: 

- Start: The beginning of any query can only be either a relation or singleton operation (select, project). Thus, the start is expecting to find of these in the input first. Other operation symbols will result in an error.

- Operation Symbol/Character: Looking for a symbol only happens in three scenarios. First, the start looking for a singleton operation. Second is after parsing a relation, a symbol to operation between another relation can be given such as in: R _ S. Third is after build mode, in order to compound multiple relations such as in R x S _ T. Once a symbol is parsed, the next step would be to supply it a condition, if required in cases singleton operations, or another relation to complete the operation. (*In code, join operations can find either a symbol or relation next, since the naturalJoin and thetaJoin symbols are the same. Thus, the conditional after is what distinguishes the join as a thetaJoin from naturalJoin, as is usual in relational algebra)

- Condition: A condition must always be put after operations that use it. These are: select, project, and *thetaJoin. The condition for a select and thetaJoin will be based on a boolean statement having to do with the attributes of the relation(s). This logic is handled by the `booleanNode` class. The condition string of project, will be a simple comma seperated string of the columns to keep. No matter what condition is found, syntax dictates there must always be a relation that comes next.

- Relation: Parsing a relation can start from 3 places: mandatory after a condition, after most operation symbols, and possibly at the start if it is the first thing found. Relations are found if syntax allows *and* valid characters that can be part of a relation appear. This triggers parsing the string until a space is found, in order to get the full name. Check the `validRelationChar` function in [`relationParsing.py`](https://github.com/JMAR059/rex/blob/main/src/relationalAlgebra/relationParsing.py) for what is being treated as such, but it should mostly be alphanumeric characters only. Once the relation has been found, if there are two stored relations on the LHS and RHS node variables, it is time to go into build mode to call constructors, otherwise, a non singleton operation must come next by syntax in order to piece operations together (R _ S). The last important thing to note, is that a relation can also be parsed from parenthesis. If found, the parser acts on the string in between the () as its own query first, and returns the resulting node as the relation in its place. This syntax allows control over the order of certain operations.

- Build: Once a singleton operation finds a relation, or the parser holds two relations in LHS and RHS variables, it assumes it has all pieces to construct a new relation node to put it together. For each case, there will be many checks in order to make sure no edge case of invalid syntax slips through. If there is still part of the input line remaining, build mode looks for an operation to compound with the next relation. If there is no more characters, it should exit out and return the last built relation node as the result/top of the relation tree. Otherwise, remainging or unecesarry characters will throw an error if they cannot build into something.


# Boolean Logic Class and Parser

Relation node's conditions are stored as strings until it is time to resolve the query. This calls on the parser and logic of the boolean class. It works almost identical to relation nodes, having a parser that builds a tree and is solved recursively. However it is much simpler due to how boolean statements are strict and straightforward.

### Boolean Class Structure

```mermaid
classDiagram
    booleanStatement <|-- compoundStatement
    booleanStatement: String lhs
    booleanStatement: String rhs
    booleanStatement: String booleanOp
    booleanStatement: String userInput
    booleanStatement: evaluate(row)
    class compoundStatement{
      booleanStatement lhsBoolean
      booleanStatement rhsBoolean
      String compoundOp
    }
```

There's two main classes. Boolean statement and compound statements. Boolean statement nodes represent any type of statement, such as: 
- (A > B)
- (C == 'Justin')
- (D <= 3)

Compound statement nodes are simply lhs and rhs boolean statements joined by 'and' or 'or' clauses. Exampels would be:
- (A > B) and (C == 'Kuzmin')
- (A < B) or (D >= 3)

These allow chaining boolean statements together. **Nested statements are valid** such as: ((C == 'klai' and E == 'vhada') or (D > 100)) and (A > B)

Boolean statements hold a string representation of all components of the statement, which when given a row from a dataframe table, can be used to evaluate the actual logic. This is done by checking for both the left and right hand, determining if the string is a constant value or an attribute from the row. The actual value is fetched from the table if needed, both variables are formatted and converted to the actual data type, in order to run the actual logic. Some examples of different types of variables and valid boolean statements are:
- A < B
- R.id == S.id
- R.id == 'marinj5'
- B > 59

The best way to handle these variables and their conversions is still being evaluted. Check the [issue](https://github.com/JMAR059/rex/issues/9) on it for updates.

Evaluate runs this logic recursively, and compoundStatements compare according to their compound clause to choose the logic for its boolean statements appropriately.

### Boolean Parser

The parser works in a linear way, always knowing what comes next to form the next part of a boolean statment, being chained by compound statements. The linear process is due to the strict syntax and semantics of boolean logic.
```mermaid
flowchart TD
    Start{Start} --> lhsVariable
    lhsVariable[LHS Variable] -->|first boolean variable found| boolSymbol[Boolean Symbol]
    boolSymbol --> |second boolean variable found| rhsVariable[RHS Variable]
    rhsVariable --> andOr
    andOr[and/or]
    andOr -->|valid character| lhsVariable
    rhsVariable -.->|End of input|End{End}
```
On top of the main logic, there are two things to note. The parser always symbolizes boolean operations like <=, >=, ==, != to their single character     "≤", "≥", "=", "≠". In addition, like the relational algebra parser, finding parenthesis triggers recursion for when constructing a booleanStatement. This allows statements such as (A > 3 and A < 6) or (A == 10) to be built appropriately and have correct logic when solving the tree createdd from it.