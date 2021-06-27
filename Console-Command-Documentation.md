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
9 : Exit
> 
</code></pre>

The command prompt `>` asks for a digit which will trigger the corresponding action. Let's look on each one in detail: 

`Initilize server` is the first option in the given output and it will "initiliaze" the server. In fact initializing the server means that the client sends an initialize request [(see LSP Specification)](https://microsoft.github.io/language-server-protocol/specifications/specification-current/) in order to tell the server start (add the ZMQ-Client). This is the first request from the client to the server and server has to answer. After the server response to the client, the client is able to send further requests. Any other option selected by the user without initializing the server first will lead to an error. If the initialization was successful you should see the following output: 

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

`load File` loads a Modelica file (*.mo) and adds it to the Modelica library. Therefore it has to be an absolute path. If the file was loaded successfully you will that message: 

<pre><code>
Result [result=true, error=Optional.empty]
</code></pre>