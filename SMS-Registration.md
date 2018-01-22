# Registration

***
Registration API's

***

Post Student Registration

| Field| Description|
| --------  | ------ |
| URI| /api/v1/student|
|HTTP Method | POST |
|Parameters| Body: <br>property- property meta-data|
|Headers| <P>Authentication: Standard Bearer Token <br/> Accept: application/json <br/> Content-Type: application/json</P>|
|Example Requests|<P>Sample request to post a new student registration.<br/> POST /api/v1/student<br/>Content-Type: application/json<br/></P>|
|Body|<p>{"name":"shiv","uuid":"uuid02","contactNo":"99999999999"}</P>|
|Success Response|       |
|Error Responses| <P>400 Bad Request<br/>401 Unauthorized<br/>403 Forbidden<br/>500 Internal Server Error<br/>See section below on returned error models.<P/>|

GET Student

| Field| Description|
| --------  | ------ |
| URI| /api/v1/student/<uuid>|
|HTTP Method | GET |
|Parameters| Body: <br>property- property meta-data|
|Headers| <P>Authentication: Standard Bearer Token</P>|
|Example Requests|<P>Sample request for get student detail.<br/> GET /api/v1/83yewt38334ggdg33gssv </P>|
|Body|<p></P>|
|Success Response|       |
|Error Responses| <P>400 Bad Request<br/>401 Unauthorized<br/>403 Forbidden<br/>500 Internal Server Error<br/>See section below on returned error models.<P/>|

