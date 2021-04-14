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

## Metadata
Metadata in ESQL is a comma-separated list of attributes surrounded by curly
parentheses ({}) with each attribute consisting of a name-expression pair.
Metadata can beattached to a table and to its columns. For instance this is
a `create table` statement which defines metadata attributes on both the
table and its columns:

     create table com.example.S(
       {
         # table metadata (applied to all queries on this table)
         max_a: (max(a) from com.example.S),
         a_gt_b: a > b
       },
       a int {
         # column metadata attached to column a
         m1: b > 5, m2: 10, m3: a != 0
       },
       b int { m1: b < 0 },

       # derived columns (whose value are computed instead of stored) are
       # also supported in ESQL and is defined with a `=` between the name
       # of the column and the expression to compute its value. Metadata can
       # also be attached to derived columns
       ########
       c=a + b { label: 'Sum of a and b', m1: a > 5, m2: a + b, m3: b > 5 },
       d=b + c { m1: 10 },

       e int { m1: c },

       # ESQL also has a simplified select syntax for select expressions where
       # the `select` keyword is dropped and only a single column is specified.
       # Select expressions must be surrounded by parentheses.
       ########
       f=(max(a) from com.example.S) { m1: min(a) from com.example.S },
       g=(distinct c from com.example.S where d>5) { m1: min(a) from T },

       h int { m1: 5 }

       # select expressions can be arbitrarily complex and refer to the columns
       # in the current table as well as columns in other joined tables.
       ########
       i string {
         label: lv.label from lv:LookupValue
                         join  l:Lookup on lv.lookup_id=l._id
                                       and  l.name='City'
                        where lv.code=i
       }
     )

When a table is queried, its metadata and those on its queried columns are
also added to the query and can be overridden by attributes provided in the
query.

```antlr
metadata
    : '{' attributeList '}'
    ;
```

## Attribute list in metadata
Metadata consists of a comma-separated list of attributes.

```antlr
attributeList
    : attribute (',' attribute)*
    ;
```

## Attributes
Each attribute consists of a simple name and an expression which must be
valid in the query that will be executed over the table where the metadata
attribute is specified.

```antlr
attribute
    : Identifier ':' expr
    ;
```

## Distinct selects
The optional distinct clause in `select` can be `all` which is the default
where all matching records are returned or `distinct` which means that only
unique records are returned with duplicates eliminated. `distinct` can
optionally be followed by an expression list which is used to identify
duplicates.

```antlr
distinct
    : 'all'
    | 'distinct' ('on' '(' expressionList ')')?
    ;
```

## Explicit
The optional `explicit` keyword, when specified, disable the automatic
addition and expansion of metadata in a query and returns a resultset
consisting only of the explicitly specified columns.

```antlr
explicit
    : 'explicit'
    ;
```

## Column list in selects
The `select` keyword is followed by the `columns` clause which is a
comma-separated sequence of columns to select into the result, with each
column being an expression which can refer to columns in the tables specified
in the `from` clause of the select query.

```antlr
columns
    : column (',' column)*
    ;
```

## Columns
A column in a select statement consists of a expression which will be
executed in the context of the tables in the `from` clause of the select. The
column can be given an alias which will be the name of that column in the
result of the query. Metadata can also be associated to the column and will
override any metadata defined for that column in the table (this only applies
when the columns refers exactly to a column in a table).

A column can also be the asterisk (*) character, optionally qualified, and is
expanded to all the columns in the tables joined for the query, or, if
qualified, all the columns in table referred to by the qualifier.

```antlr
column
    : (alias ':')? expr metadata?       #SingleColumn
    | qualifier? '*'                    #StarColumn
    ;
```
