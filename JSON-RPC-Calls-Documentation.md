### JsonRequest `modelica/checkModel(String modelName)`

Client sends a request to the server in order to check a model provided by the parameter `modelName`. The OMC scripting command which is used here is defined as follows:
    
<pre><code>function checkModel
    input TypeName className;
    output String result;
end checkModel;
</code></pre>
  
The parameter `String modelName` has to be a qualified Modelica model name, which can be found in the Modelica Path.
The server responds to the `modelica/checkModel` request with an instance of `MopeModelicaService` which in return provides a String as an output with a number of variables and equations within the checked model.


###  JsonRequest `modelica/loadModel(String modelName)`
Client sends a request to the server in order to load a model provided by the parameter `modelName`. The parameter has to fullfil the same criteria as the parameter of `checkModel` does. The OMC Scripting command `loadModel`shares the same name as the RPC Call and is defined as follows:

<pre><code>function loadModel
  input TypeName className;
  input String[:] priorityVersion = {"default"};
  input Boolean notify = false "Give a notification of the libraries and versions that were loaded";
  input String languageStandard = "" "Override the set language standard. Parse with the given setting, but do not change it permanently.";
  input Boolean requireExactVersion = false "If the version is required to be exact, if there is a uses Modelica(version=\"3.2\"), Modelica 3.2.1 will not match it.";
  output Boolean success;
end loadModel;
</code></pre>
The server also responds to the `loadModel` request with a `MopeModelicaService` instance which provides the string output whether the load-process was successful or not. 


### JsonRequest `modelica/loadFile(String path)`
Client sends a request to the server in order to load a file provided by the parameter `path`. The parameter has to be an absolute path of the model you want to add the Modelica library. The server responds to the `loadFile` request with a String whether it was successful or not. The OMC Scrpiting command used here is `loadFile` and it is defined like this: 

<pre><code>
function loadFile
  input String fileName;
  input String encoding = "UTF-8";
  input Boolean uses = true;
  input Boolean notify = true "Give a notification of the libraries and versions that were loaded";
  input Boolean requireExactVersion = false "If the version is required to be exact, if there is a uses Modelica(version=\"3.2\"), Modelica 3.2.1 will not match it.";
  output Boolean success;
end loadFile;
</code></pre>


### JsonRequest `modelica/initializeModel(String modelName)`
is not implemented yet - more coming soon


### JsonRequest `modelica/getModelicaPath()`
Client sends a request to the server to get the modelica library path. Here the used OMC Scripting Commands looks like this: 

<pre><code>function getModelicaPath
  output String modelicaPath;
end getModelicaPath;</pre></code>

The server responds to the `modelica/getModelicaPath` request with an instance of `MopeModelicaService` and it returns a String with the Modelica Library Paths on the system.


### JsonRequest `modelica/addModelicaPath(String path)`
Client sends a request to the server to add a path (e.g. of a model) to the modelica library. Them OMC Scripting command used here is `setModelicaPath` and is defined like this: 

<pre><code>function setModelicaPath
  input String modelicaPath;
  output Boolean success;
end setModelicaPath;;</pre></code>

The server responds to the `modelica/addModelicaPath` request with an instance of `MopeModelicaService` which returns a String as an output, which lists all the Modelica Library Paths. 


### JsonRequest `modelica/getCompilerVersion()`
Client sends a request to the server to receive the actual compiler version. The OMC Scripting Command used here is `getVersion`, which has a following definition: 

<pre><code>
function getVersion
  input TypeName cl = $Code(OpenModelica);
  output String version;
end getVersion;
</pre></code>

The server responds to the `modelica/getCompilerVersion` request with an instance of `MopeModelicaService` which returns a string output with the current version of the Modelica compiler. 

### JsonRequest `textdocument/completion(CompletionParams position)`
The Completion request is sent from the client to the server to compute completion items at a given cursor position. Server responses to the Completion request with an instance of `TextDocumentService` which provides an Object. With `toString()` method we receive a string representing this object. 