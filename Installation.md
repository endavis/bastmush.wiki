<details><summary>Table Of Contents</summary>
<p>
<ul>
<li>[[Read This First|Installation#read-this-first]]</li>
<li>[[New Installation|Installation#new-installation]]</li>
<li>[[Upgrade an Existing Installation|Installation#upgrade-an-existing-installation]]</li>
<li>[[Migrating data to a new installation|Installation#migrating-data-to-a-new-installation]]</li>
</ul>
</p></details>

# READ THIS FIRST
- Do not pick and choose from the download, many of the plugins depend on other plugins which are automatically loaded.  Copy the **ENTIRE** zip file when following these instructions
- Do not have multiple folders with my plugins under the MUSHclient directory
- **<font size=10>When adding plugins with File->Plugins->Add, do not add EVERY plugin, just add the ones you want to use.</font>**

- Download from the [releases](https://github.com/endavis/bastmush/releases) page.

# New Installation
- Find the bastmush-rXXXX.zip file
- In this example it was in the Desktop folder
  [[images/install/findzip.png]]
- Double click the bastmush.zip file, there should be a Bast folder
  [[images/install/openzip.png]]
- Find the plugins folder for MUSHclient
- In this example, it is C:\games\MUSHclient\worlds\plugins
  [[images/install/mushclientpluginsfolder.png]]
- Drag the Bast folder from the zipfile into the plugins directory
  [[images/install/afterdrag.png]]
- Use File->Plugins and then the "Add" button to add new plugins

# Upgrade an Existing Installation
- Close mushclient
- Find the bastmush-rXXXX.zip file
- In this example it was in the Desktop folder
  [[images/install/findzip.png]]
- Double click the bastmush.zip file, there should be a Bast folder
  [[images/install/openzip.png]]
- Find the plugins folder for MUSHclient
- In this example, it is C:\games\MUSHclient\worlds\plugins
  [[images/install/mushclientpluginsfolder.png]]
- Delete the folder the bastmush plugins reside in.  It should be Bast, but could be v6.0 or v6.1 if you are using an older version
- Drag the Bast folder from the zipfile into the plugins directory
  [[images/install/afterdrag.png]]
- open mushclient, you will get warnings that some plugins could not be found, those will be ones that were removed
- Use File->Plugins and then the "Add" button to add new plugins
- If the old plugins were not in a Bast folder, all plugins that you were using will need to be Added

# Migrating data to a new installation
- Copy all files in OldMUSHInstallDir/logs to NewMUSHInstallDir/logs


  