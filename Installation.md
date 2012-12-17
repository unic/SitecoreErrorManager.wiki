You can either install the Error Manager with a Sitecore package or manually. Either way you need to configure the Error Manager and add the Sitecore items in the content tree.

## Sitecore Package
You can install the Error Manager via _Installation Wizard_. You can get the latest package from the download section or the _Data_ folder. Please do not forget to configure the Error Manager after the installation to your needs (see "[Configuration] (Configuration_)").

## Manually
You can manually install the Error Manager with the provided Visual Studio 2010 solution. In the _build_ directory of the _Website_ project you'll find the MSBuild target _ModulToWeb_. This target is configured as post-build event. The target copies all needed files (configuration, ascx and binaries) into the path you've entered in the file _deploy.txt_ in the Website's root directory. Please copy the path to your Sitecore web root and put it on the first line of the _deploy.txt_ file. To install the Error Manager simply build the whole solution.

After the installation you should configure the Error Manager as described in "[Configuration] (Configuration_)".

## Create Sitecore Items
For both installation ways you need to manually create Sitecore items for each configured _<site>_ you want to make use of the Error Manager. You can create items based on any template you like. In the example configuration the _notfound_ item is configured to the path _/error/notfound_. This item should be created under the site root (in the example, _Home_):

![Sitecore Items](http://sitecore.unic.com/-/media/Images/Module/ErrorManager/sitecore_items.png)