# Api Doc v2.0.1
**Here is a list of all the API calls in v2.0.1 updated from the server routes.**

***

## /api
### Default API call
### $\color{blue}{\text{GET}}$
Will check authorization of the call.

***

## /api/db
### Gets a connection to the database
### $\color{blue}{\text{GET}}$
Check if there is a connection to the DB.

***

## /api/db/part/all
### Gets all the parts from the database
### $\color{blue}{\text{GET}}$
Get all the parts on the database.

***

## /api/db/part/id/{id}
### Gets a part from the database
### $\color{blue}{\text{GET}}$
Gets a specific part from the database based on the part ID.

***

## /api/db/part/id/{id}
### Create / Modify a part from the database
### $\color{Green}{\text{POST}}$
Modify a part from the database; if it does not exist, create one.

***

## /api/db/part/id/{id}
### Delete a part from the database
### $\color{Red}{\text{DELETE}}$
Delete a part from the database.

***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Gets a part from the db by Onshape key
### $\color{blue}{\text{GET}}$
Get a specific part from the database based on document ID, wvm Type, wvm ID, element ID, and part ID.

***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Create / Modify a part from the database by Onshape key
### $\color{Green}{\text{POST}}$
Modify a part in the database by Onshape key; if it does not exist, create one.

***

## /api/db/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Delete a part from the database by Onshape key
### $\color{Red}{\text{DELETE}}$
Delete a part from the database based on Onshape key.

***

## /api/db/bom/all
### Gets all the BOMs from the database
### $\color{blue}{\text{GET}}$
Get all the BOMs in the database.

***

## /api/db/bom/id/{id}
### Gets a BOM from the database
### $\color{blue}{\text{GET}}$
Gets a specific BOM from the database based on the BOM ID.

***

## /api/db/bom/id/{id}
### Create / Modify a BOM from the database
### $\color{Green}{\text{POST}}$
Modify a BOM from the database; if it does not exist, create one.

***

## /api/db/bom/id/{id}
### Delete a BOM from the database
### $\color{Red}{\text{DELETE}}$
Delete a BOM from the database.

***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/b/{bomID}
### Gets a BOM from the db by Onshape key
### $\color{blue}{\text{GET}}$
Get a specific BOM from the database based on document ID, wvm Type, wvm ID, element ID, and BOM ID.

***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/b/{bomID}
### Create / Modify a BOM from the database by Onshape key
### $\color{Green}{\text{POST}}$
Modify a BOM in the database by Onshape key; if it does not exist, create one.

***

## /api/db/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/b/{bomID}
### Delete a BOM from the database by Onshape key
### $\color{Red}{\text{DELETE}}$
Delete a BOM from the database based on Onshape key.

***

## /api/db/workOrder/all
### Gets all work orders from the database
### $\color{blue}{\text{GET}}$
Get all work orders in the database.

***

## /api/db/workOrder/id/{id}
### Gets a work order from the db
### $\color{blue}{\text{GET}}$
Get a specific work order from the database based on the work order ID.

***

## /api/db/workOrder/id/{id}
### Create / Modify a work order in the database
### $\color{Green}{\text{POST}}$
Modify a work order in the database; if it does not exist, create one.

***

## /api/db/workOrder/id/{id}
### Delete a work order from the database
### $\color{Red}{\text{DELETE}}$
Delete a work order from the database.

***

## /api/enum/productionType/all
### Get data of all production types
### $\color{blue}{\text{GET}}$
Gets all the production types.

***

## /api/enum/productionType/id/{id}
### Get data of a specific production type
### $\color{blue}{\text{GET}}$
Get enum data for a specific production type ID.

***

## /api/enum/status/all
### Get data of all statuses
### $\color{blue}{\text{GET}}$
Gets all the statuses.

***

## /api/enum/status/id/{id}
### Get data of a specific status
### $\color{blue}{\text{GET}}$
Get enum data for a specific status ID.

***

## /api/onshape/
### Check connection to Onshape
### $\color{blue}{\text{GET}}$
Check if there is an active connection to Onshape.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Gets part data from Onshape
### $\color{blue}{\text{GET}}$
Gets the Onshape data for a specific part.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}
### Modify part data in Onshape
### $\color{Green}{\text{POST}}$
Modify part data in Onshape if found.

***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}
### Gets BOM data from Onshape
### $\color{blue}{\text{GET}}$
Gets the Onshape data for a BOM.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/thumbnail
### Get part thumbnail
### $\color{blue}{\text{GET}}$
Gets default or default-sized thumbnail of a part from Onshape.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/thumbnail/s/{size}
### Get part thumbnail with specific size
### $\color{blue}{\text{GET}}$
Gets the thumbnail of a part with a specified size constraint.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/thumbnail
### Set part thumbnail
### $\color{Green}{\text{POST}}$
Upload/update binary image data for a part thumbnail.

***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/thumbnail
### Get BOM element thumbnail
### $\color{blue}{\text{GET}}$
Gets default-sized thumbnail for a BOM element from Onshape.

***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/thumbnail/s/{size}
### Get BOM element thumbnail with specific size
### $\color{blue}{\text{GET}}$
Gets element thumbnail with a specified size constraint.

***

## /api/onshape/bom/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/thumbnail
### Set BOM element thumbnail
### $\color{Green}{\text{POST}}$
Upload/update binary image data for a BOM element thumbnail.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/stl
### Export STL
### $\color{blue}{\text{GET}}$
Exports the specified Onshape part as an STL CAD file.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/parasolid
### Export Parasolid
### $\color{blue}{\text{GET}}$
Exports the specified Onshape part as a Parasolid CAD file.

***

## /api/onshape/part/d/{documentID}/wvmT/{wvmType}/wvmI/{wvmID}/e/{elementID}/p/{partID}/solidworks
### Export Solidworks
### $\color{blue}{\text{GET}}$
Exports the specified Onshape part as a Solidworks file format.

***

## /api/drive/
### Check Google Drive Connection
### $\color{blue}{\text{GET}}$
Checks connection health/status with the configured Google Drive service.

***

## /api/drive/file/id/{fileID}
### Get file content from Google Drive
### $\color{blue}{\text{GET}}$
Gets a specific file from Google Drive using its unique file ID.

***

## /api/drive/file/name/{fileName}/mime/{mimeType}/folder/{folderID}
### Upload file to Google Drive
### $\color{Green}{\text{POST}}$
Uploads raw file content to a specific folder on Google Drive.

***

## /api/drive/file/id/{fileID}
### Delete file from Google Drive
### $\color{Red}{\text{DELETE}}$
Deletes a file from Google Drive by its file ID.

***

## /api/drive/folder/id/{folderID}
### Get files metadata from Google Drive folder
### $\color{blue}{\text{GET}}$
Retrieves a list of files contained inside a specified Google Drive folder.