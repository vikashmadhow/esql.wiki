The grammar of ESQL is described top-down (starting with the largest unit, i.e. a 
program, down to each individual tokens) with each construct shown as an ANTLR 
production rule. A production rule shows how each element can be constructed from 
other elements of the grammar, including itself (i.e., recursion is allowed).

## Program
The largest unit in ESQL is a **program**. An ESQL program is a semi-colon 
separated sequence of ESQL statements.

```antlr
program
    : statement (';' statement)* ';'?
    ;
```

## No-operation (Noop)
A semi-colon can also be interpreted as a silent no-operation (noop)
statement. Noops can be used to disable certain part of a program dynamically
(by replacing the statement with a noop) without having to remove the
statement which can be harder in some cases.

```antlr
noop
    : ';'
    ;
```

## Statement
ESQL statements can be divided into two groups: statements for defining and
altering database structures (such as tables and columns) and those for
querying and manipulating the data in those structures (select, insert, etc.).
`select` is the only statement for querying data while there are 3 different
statements for modifying data (insert, update and delete) which are grouped
into modify statements.

```antlr
statement
    : select
    | modify
    | define
    | noop
    ;
```

## Data modifying statements

The 3 data modifying statements are update, insert and delete.

```antlr
modify
    : update
    | insert
    | delete
    ;
```

## Query and modifying statements 
Select and modify statements can be considered together in some statements (such as `with`)
where are both allowed as part of those statements (such as common table expressions in `with`).

```antlr
queryUpdate
    : select
    | modify
    ;
```

## Select
A `select` statement extracts rows with a set columns (and metadata) from a
one or more joined tables and optionally subject to filters, groupings,
limits and orderings.

Selects can also be combined with set operators (union, intersection, etc.)
or through `with` statements which creates temporary selects that can be used
to compose more complex `selects` in the same statement.

```antlr
select
    :  'select' (metadata ','?)? distinct? explicit? columns
      (  'from' tableExpr)?
      ( 'where' where=expr)?
      ( 'group' 'by' groupByList)?
      ('having' having=expr)?
      ( 'order' 'by' orderByList)?
      ('offset' offset=expr)?
      ( 'limit' limit=expr)?                #BaseSelection

    | select setop select                   #CompositeSelection

    | with                                  #WithSelection
    ;
```