After we have started our application, we see all the options in the output the client has to offer.

<pre><code>
1: Initialize server
2: Get compiler version
3: Load File
4: Load model
5: Check Model
6: Initialize Model
7: Add Folder to ModelicaPath
8: Show ModelicaPath
9 : Complete
10 : Get Documentation
11 : Send Expression
98: Exit - Disconnect
99: Exit -Shutdown Server
> 
</code></pre>

The command prompt `>` asks for a digit which will trigger the corresponding action. Let's look on each one in detail: 

`Initilize server` is the first option in the given output and it will "initiliaze" the server. In fact initializing the server means that the client sends an initialize request [(see LSP Specification)](https://microsoft.github.io/language-server-protocol/specifications/specification-current/) in order to tell the server start (add the ZMQ-Client). This is the first request from the client to the server and the server has to response. After the server responses to the client, the client is able to send further requests. Any other option selected by the user without initializing the server first will lead to an error. If the initialization was successful you should see the following output: 

<pre><code>
INFO [pool-1-thread-1] (MopeLSPClient.java:30) - Client->showMessage
 INFO [pool-1-thread-1] (MopeLSPClient.java:31) - MessageParams [
  type = Info
  message = "Hallo vom Server"
]
</code></pre>

</br>
<br/>

`Get compiler version` returns the version of the Modelica Compiler. 

</br>
<br/>

`load File` loads a Modelica file (*.mo) and adds it to the Modelica library. Therefore it has to be an absolute path. If the file was loaded successfully you should see that output: 

<pre><code>
Result [result=true, error=Optional.empty]
</code></pre>

</br>
<br/>

`load Model` command is to load a model. The difference to the previous `load File`command is that it should be used after you successfully add the path (via `Add a folder to ModelicaPath`) to the Modelica library. So it just loads a Model from the library.

</br>
<br/>

`Add a folder to ModelicaPath` command does add a path of the folder (you want to add) to the Modelica library. Which leads us directly to the `Show ModelicaPath` command. As it already says in the name you can print the paths of the Modelica library. The initial output (after the server has been started) looks like this e.g.: 

<pre><code>
Result [result="/usr/bin/../lib/omlibrary:/home/examplefolder/.openmodelica/libraries/", error=Optional.empty]
</code></pre>

Note that that the paths are separated by the colon `:`.

</br>
<br/>

`check Model` command checks the model and returns a number of variables and equations in it. You usually use that command after `loadFile` or `loadModel` command. 

</br>
<br/>

`initialize Model` is not implemented yet. 

</br>
<br/>

`Complete` will trigger the completion feature. By selecting this option a completion request will be sent from the clent to server to compute completion items at a given cursor position. The cursor position is identified by the line and the column.

</br>

<br/>

`Get Documentation` will return html-code for a given Classname. The client sends a request to the server and the server responds with the according documentation formatted in html using Compiler Adapter.

</br>

<br/>

The `Exit` commands disconnect the client. Additionally command `99` shutdowns the server. If the user selects this option, actually a lot happens behind the scene. Command `99` triggers a shutdown request which is sent from the client to the server. It asks the server to shut down. What server does here is it stops the omc process first. Then it notifies all connected clients by sending them a notification. It does not exit yet! The client, who triggered this command, sends an exit notification to the server after receiving the previous notification from the server. Server exits now and closes hia socket. Consequently the client and the server stop. 