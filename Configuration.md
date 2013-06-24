There are several required and optional configuration for the Error Manager.

## Global configuration file

Most of the options from the Error Manager can be configured in the delivered configfile in the _Include_ folder of the _App_Config_. The file contains the following configuration in the `<settings>` node:

<table>
<tr>
  <th>Property</th>
  <th>Description</th>
</tr>
<tr>
  <td valign="top"><i>RequestErrors.UseServerSideRedirect</i></td>
  <td>If <i>true</i>, the redirect to the error page will only be on server side (<i>Server.Transfer()</i> instead of <i>Response.Redirect()</i>). The user does not get a 301 redirect. <i>True</i> is the Error Manager's default value and recommended.</td>
</tr>
<tr>
  <td valign="top"><i>ErrorManager.Timeout</i></td>
  <td>The timeout in milliseconds for a http request done by the Error Manager.</td>
</tr>
<tr>
  <td valign="top"><i>ErrorManager.MaxRedirects</i></td>
  <td>Maximum of redirects the http request will follow.</td>
</tr>
<tr>
  <td valign="top"><i>ErrorManager.SendClientCookies</i></td>
  <td>If <i>true</i>, all available client cookies will be send with the http request to the&nbsp;corresponding error page. This is required if you have some implementation on the error item which needs the client cookies. Default value is <i>false</i>.</td>
</tr>
<tr>
  <td valign="top"><i>ErrorManager.IgnoreInvalidSSLCertificates</i></td>
  <td>If <i>true</i>, any ssl exception within the request of the error page will be ignored. Default value: <i>false</i>.</td>
</tr>
<tr>
  <td valign="top"><i>ErrorManager.UseRootPath</i></td>
  <td>If <i>true</i>, the relative path of the error items (<i>ItemNotFoundUrl.Item</i>) are located under Site.RootPath. If <i>false</i>, the items are located under Site.StartPath (including the site's rootPath + startItem). Default value: <i>false</i></td>
</tr>
<tr>
  <td valign="top"><i>ItemNotFoundUrl</i></td>
  <td>The Sitecore default not found page. This must point the the custom <i>404.aspx</i> page.</td>
</tr>
<tr>
  <td valign="top"><i>ItemNotFoundUrl.Static</i></td>
  <td>The page to request if no valid 404 item is found in Sitecore.</td>
</tr>
<tr>
  <td valign="top"><i>ItemNotFoundUrl.Item</i></td>
  <td>The path to the 404 item in Sitecore, relative to the site root.</td>
</tr>
<tr>
  <td valign="top"><i>LayoutNotFoundUrl</i></td>
  <td>The Sitecore default layout not found page. This must point the the custom&nbsp;<i>500.aspx</i> page.</td>
</tr>
<tr>
  <td valign="top"><i>LayoutNotFoundUrl.Static</i></td>
  <td>The page to request if no valid 500 item is found in Sitecore.</td>
</tr>
<tr>
  <td valign="top"><i>LayoutNotFoundUrl.Item</i></td>
  <td>The path to the 500item in Sitecore, relative to the site root.</td>
</tr>
<tr>
  <td valign="top"><i>NoAccessUrl</i></td>
  <td>The Sitecore default no access page. This must point the the custom&nbsp;<i>403.aspx</i> page.</td>
</tr>
<tr>
  <td valign="top"><i>NoAccessUrl.Static</i></td>
  <td>The page to request if no valid 403 item is found in Sitecore.</td>
</tr>
<tr>
  <td valign="top"><i>NoAccessUrl.Item</i></td>
  <td>The path to the 403item in Sitecore, relative to the site root.</td>
</tr>
<tr>
  <td valign="top"><i>NoLicenseUrl</i></td>
  <td>The Sitecore default no license page. This error can not be handled through the Error Manager, because the Error Manager needs a valid license.</td>
</tr>
</table>

There is also configured a custom pipeline processor. Please see the section _Custom Item Resolver_ on how to use this processor.

## Sitecore Analytics
If you have Sitecore Analytics (OMS or DMS) installed, you have to enable tracking on the error items in Sitecore. To enable this, navigate in the _Content Editor_ to the item you've configured as error item (i.e. the _notfound_ item), open the ribbon _Analyze_ and click on _Attributes_. In the popup, activate the _Failure Action_ you want to track.

![Configure Analytics](http://sitecore.unic.com/-/media/Images/Module/ErrorManager/configure_analytics.png)

You may need to create new actions, for more informations please see [Engagement Analytics Configuration Reference](http://sdn.sitecore.net/Reference/Sitecore%206/Engagement%20Analytics%20Configuration%20Reference.aspx), chapter _How to Register an Engagement Analytics Page Event_.

## Available languages
In a multisite environment, you may have different sites with different languages. I.e. the country site for France have the languages *fr* and *en*, while the country site for USA only have *en*. The Error Manager always checks for a valid item in a valid language. Because we are always in the context of a `<site>` configuration, we may have different valid languages. Therefore, you can extend your `<site>` configuration node with an attribute _availableLanguages_. This attribute contains a comma-separated string with language item names, which are available in the coresponding site. Your configuration for France and USA could look like the following example:

```XML
<sites>
   <site name="france" patch:before="site[@name='website']"
      ...
      availableLanguages="fr,en"
      language="fr" />

   <site name="usa" patch:before="site[@name='website']"
      ...
      availableLanguages="en"
      language="en" />
</sites>
```

If you want to allow all languages and only check if a version exists, you don't need to configure this attribute. With the querystring parameter "em_force=true" you can force to ignore the "availableLanguages"-check for this request.

## Media Request Handler
The _MediaRequestHandler_ is responsible to check wheter a media is available or not. Unfortunately, the default Sitecore implementation does not consider the requested language. If you would like to check if a media is available in the requested language (and has an available language in the current site) you must configure the custom _MediaRequestHandler_, which is part of the Error Manager. Because this configuration is not part of the `<sitecore>` configuration node, you have to adapt the following changes directly in your _web.config_ file:

Change

```XML
<system.webServer>
   <handlers>
      <add verb="*" path="sitecore_media.ashx" type="Sitecore.Resources.Media.MediaRequestHandler, Sitecore.Kernel" name="Sitecore.MediaRequestHandler" />
   </handlers>
</system.webServer>
```

to

```XML
<system.webServer>
   <handlers>
      <add verb="*" path="sitecore_media.ashx" type="Unic.SitecoreCMS.Modules.ErrorManager.Resources.Media.MediaRequestHandler, Unic.SitecoreCMS.Modules.ErrorManager" name="Sitecore.MediaRequestHandler" />
   </handlers>
</system.webServer>
```

and

```XML
<system.web>
   <httpHandlers>
      <add verb="*" path="sitecore_media.ashx" type="Sitecore.Resources.Media.MediaRequestHandler, Sitecore.Kernel" />
   </httpHandlers>
</system.web>
```

to

```XML
<system.web>
   <httpHandlers>
      <add verb="*" path="sitecore_media.ashx" type="Unic.SitecoreCMS.Modules.ErrorManager.Resources.Media.MediaRequestHandler, Unic.SitecoreCMS.Modules.ErrorManager" />
   </httpHandlers>
</system.web>
```

## Custom Item Resolver
By default, Sitecore only handles 404 errors if an item does not exists. However, sometimes it is desired to also show a 404 error if an item does not exist in the requested language. For this purpose, the Error Manager has a custom item resolver, which needs to be configured as a pipeline processor directly after the default _ItemResolver_ from Sitecore.

```XML
<pipelines>
   <httpRequestBegin>
      <processor patch:after="processor[@type='Sitecore.Pipelines.HttpRequest.ItemResolver, Sitecore.Kernel']" type="Unic.SitecoreCMS.Modules.ErrorManager.Pipelines.HttpRequest.ItemResolver, Unic.SitecoreCMS.Modules.ErrorManager" />
   </httpRequestBegin>
</pipelines>
```

The processor checks if the _Context.Language_ is an available language (see section _Available languages_) and if the requested item has a valid language version. If not, it sets the _Context.Item_ to _null_ and therefore the Sitecore error handling will redirect to the configured _ItemNotFoundUrl_.

## Configure other (sub-)status codes
Sitecore only handles not found, access denied and layout not found errors. If you would like to handle other status codes (i.e. all 500 errors or 404 substatus codes) you have to configure the error pages in IIS (or in the _web.config_). The following example shows how to configure IIS in the _web.config_, that all 404 substatus codes are handled by the Error Manager. Please note that the path must point to the custom error page in the Error Manager.

```XML
<system.webServer>
   <httpErrors errorMode="Custom">
      <remove statusCode="404" subStatusCode="-1"/>
      <error statusCode="404" subStatusCode="-1" responseMode="ExecuteURL" path="/sitecore modules/Web/Error Manager/404.aspx"/>
   </httpErrors>
</system.webServer>
```

You can configure all kind of error pages. Please see [HTTP Errors](http://www.iis.net/ConfigReference/system.webServer/httpErrors) for more informations. If you need to create new status code pages in the Error Manager, please consider section_How it works_.

## Global 500 errors
You may also want to display a friendly error message, if there was an error somewhere in your code. You could make use of the method _Application_Error_ in _Global.asax_ (http://msdn.microsoft.com/library/24395wz3.aspx). You need to set the status code to 500 in this method. Please note that this only works, if you have configured the 500 status code with the Error Manager (see section _Configure other (sub-)status codes)_. Please also note that this can only work if the error does not appear on the configured _500.aspx_, otherwise you'll get an endless loop.