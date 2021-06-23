### JsonRequest `checkModel(String modelName)`

Client sends a request to the server in order to check a model provided by the parameter `modelName`. The server responds to the `checkModel` request with a String, which the client receives with the method `get()`. In case the Call has not been executed the method returns `null`.


###  JsonRequest `loadModel(String modelName)`
Client sends a request to the server in order to load a model provided by the parameter `modelName`. The server responds to the `loadModel` request with a String, which the client receives with the method `get()`. In case the Call has not been executed the method returns `null`.

### JsonRequest `loadFile(String path)`
Client sends a request to the server in order to load a file provided by the parameter `path`. The server responds to the `loadFile` request with a String, which the client receives with the method `get()`. In case the Call has not been executed the method returns `null`.

### JsonRequest `initializeModel(String modelName)`
more coming soon

### JsonRequest `getModelicaPath()`
Client sends a request to the server to get the modelica path. The server responds to the `getModelicaPath` request with a String, which the client receives with the method `get()`. In case the method has not been used `null` is returned.

### JsonRequest `addModelicaPath(String path)`
Client sends a request to the server to add a ... The server responds to the `addModelicaPath` request with a String, which the client receives with the method `get()`. In case the method has not been used `null` is returned.

### JsonRequest `getCompilerVersion()`
Client sends a request to the server to receive the actual compiler version. The server responds to the `getCompilerVersion` request with a String, which the client receives with the method `get()`. In case the method has not been used `null` is returned.