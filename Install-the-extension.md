# Install the Demeter Extension

## Step 1 : Download the extension  
Download the extension either from this repository or [CAST Extend](https://extend.castsoftware.com/)  
The extension comes as a Nupkg.

## Step 2 : Extract the extension from the Nupkg 
The Nupkg acts like a basic archive. It wrapped the extension's materials. It can be unzipped with any archive manager like 7Zip, etc.
Once the archive is extracted, you should now see two files :  
* The artemis extension for Neo4j as a JAR file
* A zip named "ArtemisDump.zip" containing the configuration of the extension ( Do not unzip it, the file will be processed in this format ). 
* The friendly Neo4j exporter please find more information on the [Friendly Neo4J Exporter Github](https://github.com/Makunda/Friendly-Neo4j-Exporter) to load the configuration of Artemis
* A workspace folder, containing Artemis configuration files

## Step 3 : Install the Neo4j extension 
Take the .jar package named 'artemis-%VERSION%.jar' in the extracted archive. Drag & drop this file in the Neo4j plugin folder ( By default this folder is located in %CAST IMAGING INSTALLATION FOLDER%\neo4j\plugins ) 
  
💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. Add 'artemis.*' in the whitelist.
For more information, please refer to the [official documentation](https://neo4j.com/docs/operations-manual/4.1/security/securing-extensions/)


## Step 4 (Skip this step if Demeter is already installed) : Install the Neo4j Friendly exporter

**_You must skip this step if the Demeter extension is already install. Otherwise the installation if this extension will create a conflict with Demeter and your Neo4j instance will not be able to run correclty_**  

Take the .jar package named 'friendly-neo4j-exporter-%VERSION%.jar' in the extracted archive. Drag & drop this file in the Neo4j plugin folder ( By default this folder is located in %CAST IMAGING INSTALLATION FOLDER%\neo4j\plugins )

💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. Add 'artemis.*' in the whitelist.
For more information, please refer to the [official documentation](https://neo4j.com/docs/operations-manual/4.1/security/securing-extensions/)


## Step 5 : Restart CAST Imaging Neo4j database

After installing the .jar package, you'll have to restart your Neo4J instance. The service to restart is labeled "CAST Imaging System - Neo4j Graph Database" 

## Step 6 : Import the Artemis Configuration

Once the extension is installed, the first step will be to import the configuration.  
Open your navigator and type the url of your Neo4j Server ( for a local installation, the server should be under [localhost:7474](http://localhost:7474/) ). A Neo4j web browser console should now be displayed asking you to log into the system. Log into it.  
:warning: If the 'log tile' is not showing up, type `:server connect` to open it. Please refer to your CAST Imaging administrator for more information on this login step and the required credentials.  
After this step, type `CALL fexporter.import("C:/Users/John/PATH_TO_EXTRACTED_ZIP/ArtemisDump.zip")`.
Make sure to replace it with the correct value ( corresponding to the file download along the extension ).
If the operation is successful, the configuration is now correctly loaded and ready to be executed.

## Step 7 : Set the workspace of Artemis

**_You'll have to execute this step on the first installation_**

In this last step you'll need to indicate to the Artemis extension the location of its workspace folder. The workspace folder can be found in the extracted package. You can move it wherever you want, as long as you modify its path in Artemis.

To do this execute `CALL artemis.changeWorkspace("C:/Users/John/PATH_TO_EXTRACTED_ZIP/workspace/")`

:warning: It's mandatory to keep the files present in the original extract inside this folder 

## Step 8 : Enable/Disable the Artemis web connection 

In some environments, you'll want to disable the web search.  
You can prevent the extension to request Google and online repository framework gathering by executing :  
`CALL artemis.setOnlineMode(false)`  

In offline mode, the extension will only use local know-frameworks.

To enable the web connection, you can execute:  
`CALL artemis.setOnlineMode(false)`

## Following steps
Coming soon