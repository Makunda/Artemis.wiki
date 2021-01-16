# Artemis : Automatic Framework Detector
## Download the extension
Download the extension either from this repository or CAST Extend.  
The extension comes as a Nupkg. Once extracted ( you need to extract it as an archive ), you should find the ArtemisInstaller.exe
You can launch the executable. The installer will guide you through the different steps, and install the Artemis workspace.
 
## Reach the Neo4J Browser
Once the extension is installed, the first step will be configure the extension.  
Open your navigator and type the url of your Neo4j Server ( for a local installation, the server should be under localhost:7474 ). A Neo4j web browser console should now be displayed asking you to log into the system. Log into it.  

:warning: If the 'log tile' is not showing up, type :server connect to open it. 

Please refer to your CAST Imaging administrator for more information on this login step and the required credentials.

## Playbook
### Detection
#### Launch the framework detection
To launch the detection on an application, you can execute the following command:
```python
    CALL artemis.launch.detection(String ApplicationName, String Language)
```

On version 2.0.0, the languages supported are:

| Language | Google parsing     | Repository search                  | Interaction detection |
|----------|--------------------|------------------------------------|-----------------------|
| Cobol    | `true`             | None                               | Beta                  |
| Java     | `true`             | None (coming soon : Github, Maven) | None                  |

💡 Replace "MyApplicationName" by the name of the application you are actually working on. 
You can find this information in CAST Imaging by looking at the URL displayed. Example :

```python
    CALL artemis.launch.detection("Recipe", "Cobol")
```

### Utilities
#### Set the workspace
Change the path of the Artemis workspace. The workspace corresponds to the installation folder.
By default, if this parameter wasn't changed during the installation this folder is located under your %PROGRAM FILES% folder.

Replace the path parameter by the path of this folder.
```python
    CALL artemis.set.workspace(String path)
```

Example:
```python
    CALL artemis.set.workspace("c:/user/John/workspace/")
```

:warning: _Make sure to replace all the "\\" by "/" in the path.

If some files are missing in the workspace, you'll see the message associated to it. 

#### Get the workspace
You can get the value of the actual workspace by using the following command:
```python
    CALL artemis.get.workspace()
```

### Detection Parameters
#### Set online mode detection
Activate the online mode detection. In this mode the _Artemis : Automatic Framework Detector_ will parse Google and 
with a sentiment analysis deep learning algorithm extract the part of your application considered as frameworks.
```python
    CALL artemis.set.onlineMode(Boolean value)
```

Example : 
```python
    CALL artemis.set.onlineMode(true)
```
_The values accepted are `true` and `false`_

You can view the value of this parameter later by executing the command: 
```python
    CALL artemis.get.onlineMode()
```

#### Set repository mode detection
Activate the repository mode detection. In this mode the _Artemis : Automatic Framework Detector_ will parse the 
different repositories ( based on the language specified ) to find the missing frameworks.
```python
    CALL artemis.set.repositoryMode(Boolean value)
```

Example : 
```python
    CALL artemis.set.repositoryMode(true)
```
_The values accepted are `true` and `false`_

You can view the value of this parameter later by executing the command: 
```python
    CALL artemis.get.repositoryMode()
```

#### Get the version
To get the current version of the extension, launch:
```python
    CALL artemis.version()
```
