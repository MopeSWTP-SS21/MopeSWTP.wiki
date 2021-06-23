## checkModel Request - `@JsonRequest checkModel(String modelName)`

Client sends a request to the server in order to check a model provided by the parameter `modelName`. The server responds to the `checkModel` request with a String, which the client receives with the method `get()`


##  loadModel Request 

... 
`@JsonRequest loadModel(String modelName)`

`@JsonRequest loadFile(String path)`

`@JsonRequest initializeModel(String modelName)`

`@JsonRequest getModelicaPath()`

`@JsonRequest addModelicaPath(String path) `

`@JsonRequest getCompilerVersion()`