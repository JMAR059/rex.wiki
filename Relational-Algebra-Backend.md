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
The relational algebra parser works similarly to any basic text parser, finding patterns by going one character at a time, building components from the next characters as the syntax allows, then repeating the process. The parser is no different, going through the line determing what a character builds next based on the rules of relational algebra. The following flow diagram has been constructed as a high level overview of the algorithm. Boxes indicate components/'building modes' of what is being built from the next few characters, and arrows represent conditions for the characters that trigger the parser to decide what the next component is. For example, the start of a query (thus the parser) can be begin with an operation character or a relation, but this depends on whether what was found was a singleton operation symbol or a first valid character of a relation.

```mermaid
flowchart TD
    A{Start} -->|singleton operation| operation[operation]
    A --> |valid relation character| Relation[Relation]
    Relation --> |non singleton operation| operation[Operation Symbol]
    operation --> |optional or needed condition|condition[Condition]
    operation --> |valid relation character| Relation
    condition --> Relation
    Relation -.-> |singleOp or two relations already found|Build
    Build --> |non singleton operation|operation
    Build -.-> |end of input line| End{Done}
```