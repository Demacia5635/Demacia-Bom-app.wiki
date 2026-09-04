# Api Doc v1.0.0
**Here is a list of all the api calls in v1 will be updated for minor and patch versions**
**Parts, Bom and Work order will come in json in the format from the database**

## /api
### Default api call
### $\color{blue}{\text{GET}}$
will check authorization of the call
***

## /api/db
### Gets a connection to the database
### $\color{blue}{\text{GET}}$
check if there is a connection to the db
***

## /api/db/part/all
### Gets all the parts from the database
### $\color{blue}{\text{GET}}$
Get all the parts on the database sorted based on the ID
***

## /api/db/part/id/{partID}
### Gets a part from the database
### $\color{blue}{\text{GET}}$
Gets a specific part from the database based on the part ID (part ID of the database not onshape).
***

## /api/db/part/id/{partID}
### Create / Modify a part from the database
### $\color{Green}{\text{POST}}$
Modify a part from the database if does not exists create one
***

## /api/db/part/id/{partID}
### Delete a part from the database
### $\color{Red}{\text{DELETE}}$
Delete a part from the database
***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Gets a part from the db
### $\color{blue}{\text{GET}}$
Get a specific part from the database based on the document ID, wvm Type, wvm ID, element ID and part ID (onshape part ID).
***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Create / Modify a part from the database
### $\color{Green}{\text{POST}}$
Modify a part from the database if does not exists create one
***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Delete a part from the database
### $\color{Red}{\text{DELETE}}$
Delete a part from the database
***

## /api/db/bom/all
### Gets all the boms from the database
### $\color{blue}{\text{GET}}$
Get all the boms on the database sorted based on the ID
***

## /api/db/bom/id/{bomID}
### Gets a bom from the database
### $\color{blue}{\text{GET}}$
Gets a specific bom from the database based on the bom ID.
***

## /api/db/bom/id/{bomID}
### Create / Modify a bom from the database
### $\color{Green}{\text{POST}}$
Modify a bom from the database if does not exists create one
***

## /api/db/bom/id/{bomID}
### Delete a bom from the database
### $\color{Red}{\text{DELETE}}$
Delete a bom from the database
***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Gets a bom from the db
### $\color{blue}{\text{GET}}$
Get a specific bom from the database based on the document ID, wvm Type, wvm ID and element ID
***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Create / Modify a bom from the database
### $\color{Green}{\text{POST}}$
Modify a bom from the database if does not exists create one
***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Delete a bom from the database
### $\color{Red}{\text{DELETE}}$
Delete a bom from the database
***

## /api/db/workorder/all
### Gets all the work orders from the database
### $\color{blue}{\text{GET}}$
Get all the work orders on the database sorted based on the ID
***

## /api/db/workorder/id/{workorderID}
### Gets a work order from the db
### $\color{blue}{\text{GET}}$
Get a specific work order from the database based on the work order id.
***

## /api/db/workorder/id/{workorderID}
### Create / Modify a work order from the database
### $\color{Green}{\text{POST}}$
Modify a work order from the database if does not exists create one
***

## /api/db/workorder/id/{workorderID}
### Delete a work order from the database
### $\color{Red}{\text{DELETE}}$
Delete a work order from the database
***

## /api/enum/productionType/all
### Get data of all production types
### $\color{blue}{\text{GET}}$
Gets all the production types
***

## /api/enum/productionType/id/{id}
### Get data of a specific production type
### $\color{blue}{\text{GET}}$
Get a enum data of a production type
***

## /api/enum/status/all
### Get data of all statuses
### $\color{blue}{\text{GET}}$
Gets all the statuses
***

## /api/enum/status/id/{id}
### Get data of a specific status
### $\color{blue}{\text{GET}}$
Get a enum data of a status
***

## /api/onshape/
### Check for connection to onshape
### $\color{blue}{\text{GET}}$
check if there is a connection to onshape
***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Gets a part data from onshape
### $\color{blue}{\text{GET}}$
Gets the onshape data of a part
***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Modify a part data to onshape
### $\color{Green}{\text{POST}}$
Modify a part data in onshape if found
***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Delete  a part data to onshape
### $\color{Red}{\text{DELETE}}$
Delete a part data in onshape if found
***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Gets a bom data from onshape
### $\color{blue}{\text{GET}}$
Gets the onshape data of a bom
***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Modify a bom data to onshape
### $\color{Green}{\text{POST}}$
Modify a bom data in onshape if found
***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Delete bom data to onshape
### $\color{Red}{\text{DELETE}}$
Delete a bom data in onshape if found
***
