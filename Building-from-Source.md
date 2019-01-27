For building the project modules you'll need a *Liferay Workspace* environment. 

Please note that project modules are intended to be placed in __*liferay-gsearch*__ subfolder of Liferay workspace modules folder. If you want to change that, you have to modify the depending project paths correspondingly in __*build.gradle*__ files.

To build project modules from source:

1. Create a Liferay Workspace 
1. Create *liferay-gsearch* subfolder in *modules* folder 
2. Clone the modules of this repository into the *liferay-gsearch* subfolder.
3. If using Eclipse, do a Gradle refresh (in the context menu of Eclipse) for the *modules* directory.
4. Build and deploy to you Liferay (DXP) installation

The source code for custom Elasticsearch adapter can be found in my Liferay portal fork [here](https://github.com/peerkar/liferay-portal/tree/master/modules/apps/portal-search-elasticsearch6) in portal version and fixpack respective branches, prefixed with __gsearch__