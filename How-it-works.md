For each status code (403, 404, 500), there is a custom aspx page in _/sitecore modules/web/error manager/_. In the configuration, the error pages for _ItemNotFound_ (404), _LayoutNotFound_ (500) and _NoAccess_ (403) are overridden to point to the custom error pages. The custom error page afterwards tries to resolve what to display to the user. The process is described as follow:

1. Resolve the current `SiteContext` and the current `Language` based on the current raw url.
2. Check if there is an item in Sitecore under the current site in the current language (is also checks the available languages configuration, see chapter _Available languages_).
   - If no valid item is available, check if there is a valid item in the site's default language.
   - If no valid item is available, take the configured static file (Sitecore default error page).
3. Make a http request to the resolved error item or the static file
4. Set the status code
5. Respond with the raw data back to the client

The following image illustrates the process:

![Resolving Process](http://sitecore.unic.com/-/media/Images/Module/ErrorManager/resolving_process.png)

If no Sitecore item could be resolved (i.e. because the item does not exist, or no valid language version is available), the default Sitecore error page is shown. These static pages are as well part of the Error Manager module, because the default Sitecore error pages respond with a status code other than 200 (this is correct, because i.e. the _notfound.aspx_ should response 404 status code). However, since the Error Manager needs to do a http request on this page, it must response 200 status code. The status code is afterwards set by the Error Manager.

If you would like to handle other status codes than the defaults (403, 400 and 500), you can easily add other error pages to the solution and do a manual deployment to your Sitecore installation (see "[Installation] (Installation)"). Please have a look at the available _403.aspx_, _404.aspx_ or _500.aspx_ to get an idea on how to implement a new status code error page. Please see "[Configuration] (Configuration)", section _Configure other (sub-)status codes_ on how to configure new status codes in IIS.