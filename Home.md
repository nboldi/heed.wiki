    either:
	no-heed:
		3,814s
		3,193s
		3,358s
	with -j1:
		3,249s
		3,480s
		3,370s
	with-heed:
		6,285s
		6,321s
		6,331s
	with clean heed:
		8,116s
		7,997s
		8,337s

    references:
	no-heed:
		11,790s
		10,023s
		10,133s
	with-heed:
		16,611s
		16,624s
		16,419s

    polyparse:
	no-heed:
		10,917s
		8,134s
		8,243s
	with -j1:
		11,988s
		13,730s
		11,631s
	with-heed:
		33,078s
		33,799s
		32,159s

f x = g x
  where g a = a


CREATE (m1:Module)

// creating nodes
CREATE (n1:Node:Binding:FunDef { startRow: 1, startCol: 1, endRow: 2, endCol: 16 }) <-[:ELEMENT_OF { index: 1 }]- (m1)
CREATE (n2:Node:Pattern:Variable { startRow: 1, startCol: 3, endRow: 1, endCol: 4 }) <-[:CONTAINS { index: 1 }]- (n1)
CREATE (n3:Node:Rhs:UnguardedRhs { startRow: 1, startCol: 5, endRow: 1, endCol: 10 }) <-[:CONTAINS]- (n1)
CREATE (n4:Node:Expression:FunApp { startRow: 1, startCol: 7, endRow: 1, endCol: 10 }) <-[:CONTAINS]- (n3)
CREATE (n5:Node:Expression:Variable { startRow: 1, startCol: 7, endRow: 1, endCol: 8, nameStr: "g" }) <-[:CONTAINS]- (n4)
CREATE (n6:Node:Expression:Variable { startRow: 1, startCol: 9, endRow: 1, endCol: 10, nameStr: "x" }) <-[:CONTAINS]- (n4)
CREATE (n7:Node:Locals { startRow: 2, startCol: 3, endRow: 2, endCol: 16 }) <-[:CONTAINS]- (n1)
CREATE (n8:Node:LocalBinding:FunDef { startRow: 2, startCol: 9, endRow: 2, endCol: 18 }) <-[:CONTAINS { index: 1 }]- (n7)
CREATE (n9:Node:Pattern:Variable { startRow: 2, startCol: 11, endRow: 2, endCol: 12 }) <-[:CONTAINS]- (n8)
CREATE (n10:Node:Rhs:UnguardedRhs { startRow: 2, startCol: 13, endRow: 2, endCol: 16 }) <-[:CONTAINS]- (n8)
CREATE (n11:Node:Expression:Variable { startRow: 2, startCol: 15, endRow: 2, endCol: 16 }) <-[:CONTAINS]- (n10)

// creating definitions
CREATE (d1:Definition:TopLevel { defName: "f" }) <-[:IS_DEFINED_BY]- (n1)
CREATE (d2:Definition:Local { defName: "x" }) <-[:IS_DEFINED_BY]- (n2)
CREATE (d3:Definition:Local { defName: "g" }) <-[:IS_DEFINED_BY]- (n8)
CREATE (d4:Definition:Local { defName: "a" }) <-[:IS_DEFINED_BY]- (n9)

// creating scopes
CREATE (s1:Scope:TopLevel) -[:TOP_SCOPE_OF]-> (m1)
CREATE (s2:Scope:Local) <-[:CONTAINS_SCOPE]- (s1)
CREATE (s3:Scope:Local) <-[:CONTAINS_SCOPE]- (s2)

// linking definitions to scopes
CREATE (d1) -[:PART_OF_SCOPE]-> (s1)
CREATE (d2) -[:PART_OF_SCOPE]-> (s2)
CREATE (d3) -[:PART_OF_SCOPE]-> (s2)
CREATE (d4) -[:PART_OF_SCOPE]-> (s3)

// linking scopes to nodes
CREATE (n1) -[:SEES_SCOPE]-> (s1)
CREATE (n3) -[:SEES_SCOPE]-> (s2)
CREATE (n7) -[:SEES_SCOPE]-> (s2)
CREATE (n10) -[:SEES_SCOPE]-> (s3)

// external things
CREATE (mp:Module)
CREATE (gd1:Definition:TopLevel { defName: "map" }) <-[:EXPORTS]- (mp)

CREATE (m1) -[:IMPORTS { implicit: true }]-> (mp)



// CSV mode
Binding;FunDef;X/Y/A.hs;1;1;2;16
Pattern;Variable;X/Y/A.hs;1;3;1;4

f;X.Y.A.f;X/Y/A.hs;1;1;2;16

X.Y.A.f;a -> a



// CSV export

CREATE INDEX ON :File(fileName)
CREATE INDEX ON :Node(startRow, startCol, endRow, endCol)
CREATE INDEX ON :Node(id)

MATCH (n:Node) DETACH DELETE n

MATCH (f:File) DETACH DELETE f


USING PERIODIC COMMIT 500
LOAD CSV FROM "file:///c:/Users/nboldi/Desktop/references-0.3.3.1/nodes.csv" AS line FIELDTERMINATOR ";"
CREATE (n:Node { id: toInteger(line[0]), type: line[1], ctor: line[2], startRow: toInteger(line[4]), startCol: toInteger(line[5]), endRow: toInteger(line[6]), endCol: toInteger(line[7]) })
MERGE (f:File { fileName: coalesce(line[3], "Unknown file") })
CREATE (n) -[:IS_IN_FILE]-> (f)

USING PERIODIC COMMIT 500
LOAD CSV FROM "file:///c:/Users/nboldi/Desktop/references-0.3.3.1/nodes.csv" AS line FIELDTERMINATOR ";"
MATCH (child:Node { id: toInteger(line[0]) }) -[:IS_IN_FILE]-> (f:File { fileName: line[3] })
MATCH (parent:Node { id: toInteger(line[8]) }) -[:IS_IN_FILE]-> (f:File { fileName: line[3] })
CREATE (parent) -[:CONTAINS { parentRef: line[9] }]-> (child)


// query all nodes that are descended from one

MATCH (n:Node) -[:CONTAINS*]-> (nr)
WHERE n.startRow <= 1 AND n.startCol <= 1 AND n.endRow >= 2 AND n.endCol >= 16
RETURN nr

// get definitions of this module that are in scope at a given expression
MATCH (n:Node { startRow: 2, startCol: 15, endRow: 2, endCol: 16 }) <-[:CONTAINS*0..]- (cont:Node) -[:SEES_SCOPE]-> (sbase:Scope) -[:CONTAINS_SCOPE*0..] -> (s:Scope) <-[:PART_OF_SCOPE]- (d:Definition)
RETURN d

// get global definitions that are visible at a given expression
MATCH (n:Node { startRow: 2, startCol: 15, endRow: 2, endCol: 16 }) <-[:CONTAINS*0..]- (nbase) <-[:ELEMENT_OF]- (m:Module) -[:IMPORTS]-> (imp:Module) -[:EXPORTS] -> (d:Definition)
RETURN d

// get the definitions that shadow f
MATCH (d:Definition { defName: "f" }) -[:PART_OF_SCOPE]-> (sc:Scope) -[:CONTAINS_SCOPE*]-> (inner:Scope) <-[:PART_OF_SCOPE]- (innerD)
RETURN innerD


