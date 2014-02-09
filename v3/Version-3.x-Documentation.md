MvcSiteMapProvider is, as the name implies, an ASP.NET MVC SiteMapProvider implementation for the ASP.NET MVC framework. Targeted at ASP.NET MVC 2 and above, it provides sitemap XML functionality and interoperability with the classic ASP.NET sitemap controls, like the SiteMapPath control for rendering breadcrumbs and the Menu control.

Based on areas, controller and action method names rather than hardcoded URL references, sitemap nodes are completely dynamic based on the routing engine used in an application. The dynamic character of ASP.NET MVC is followed in the MvcSiteMapProvider: there are numerous extensibility points that allow you to extend the basic functionality offered.

* [Registering the provider](Registering-the-provider)
* [Creating a first sitemap](Creating-a-first-sitemap)
* [Defining sitemap nodes in code](Defining-sitemap-nodes-in-code)
* [Dynamic sitemaps](Dynamic-sitemaps)
* [HtmlHelper functions](HtmlHelper-functions)
* [Action Filter Attributes](Action-Filter-Attributes)
* [Exporting the sitemap for search engine indexing](Exporting-the-sitemap-for-search-engine-indexing)
* [Advanced node visibility](Advanced-Node-Visibility)
* [Extension points](Extension-points)