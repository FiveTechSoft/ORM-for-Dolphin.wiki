ORM Model abstract class
***
Inherited Classes from HbModel will manage arrays, hashes, DBFs, ADO, MySQL, etc.

This is the basic logic for a generic Data Manager

```
CLASS HbModel

  METHOD Add()   VIRTUAL 
  METHOD Del()   VIRTUAL
  METHOD First() VIRTUAL
  METHOD Last()  VIRTUAL
  METHOD Next()  VIRTUAL
  METHOD Prev()  VIRTUAL
  METHOD Count() VIRTUAL
  METHOD Sum()   VIRTUAL
  METHOD Max()   VIRTUAL
  METHOD Min()   VIRTUAL
  METHOD Avg()   VIRTUAL
  METHOD OrderBy() VIRTUAL
  METHOD Where() VIRTUAL

ENDCLASS
```