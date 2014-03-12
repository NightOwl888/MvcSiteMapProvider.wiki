The following is a simple sitemap XML file that can be used with the MvcSiteMapProvider:<br/>

```xml
<?xml version="1.0" encoding="utf-8" ?> 
<mvcSiteMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0"
            xsi:schemaLocation="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0 MvcSiteMapSchema.xsd">

  <mvcSiteMapNode title="Home" controller="Home" action="Index" changeFrequency="Always" updatePriority="Normal"> 
    <mvcSiteMapNode title="Browse Store" controller="Store" action="Index" /> 
    <mvcSiteMapNode title="Checkout" controller="Checkout" /> 
  </mvcSiteMapNode> 
</mvcSiteMap>
```
> **Note:** There must be exactly 1 root mvcSiteMapNode in the configuration file and the rest of the mvcSiteMapNode elements should be defined below the root node.

The following attributes can be given on an XML node element:
<!-- table markdown could be further simplified to use PHP Markdown Tables:
     http://michelf.com/projects/php-markdown/extra/#table -->
<table cellpadding="0" cellspacing="0" border="0">
<tbody>
<tr>
<th colspan="3"><h3>Display Attributes</h3></th>
</tr>
<tr>
<th>Attribute</th><th>Required?</th><th>Default</th>
</tr>
<tr>
<td><h5>title</h5></td>
<td>Yes</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The title of the node. Localizable.</td>
</tr>
<tr>
<td><h5>description</h5></td>
<td>No</td>
<td>(value of title attribute)</td>
</tr>
</tr>
<td colspan="3">Description of the node. Localizable. This value will be put into the HTML title attribute of the link.
Default can be changed to empty string by setting the configuration/appSettings value "MvcSiteMapProvider_UseTitleIfDescriptionNotProvided" in the root web.config file to "false".</td>
</tr>
<tr>
<td><h5>clickable</h5></td>
<td>No</td>
<td>true</td>
</tr>
</tr>
<td colspan="3">Is the node clickable or just a grouping node?</td>
</tr>
<tr>
<td><h5>visibilityProvider</h5></td>
<td>No</td>
<td>(empty); returns true</td>
</tr>
</tr>
<td colspan="3">Class that will be used to determine visibility for a sitemap node. Default setting can be overridden by the configuration/appSettings value "MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider" in the root web.config file.</td>
</tr>
<tr>
<td><h5>visibility</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Optional extra data that can be passed to a visibility provider to make convention-based visibility. Example from demo: visibility="SiteMapPathHelper,!*"</td>
</tr>
<tr>
<td><h5>order</h5></td>
<td>No</td>
<td>0</td>
</tr>
</tr>
<td colspan="3">The sort order the node will be displayed in the Menu and SiteMap HTML helpers relative to its sibling nodes.</td>
</tr>
<tr>
<td><h5>imageUrl</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Optional image to be shown by supported HtmlHelpers. Localizable.
The value may be an absolute URL (to the current site or to an external site), root relative URL (starting with '/' ), or virtual application relative URL (starting with '~/' ).</td>
</tr>
<tr>
<td><h5>imageUrlProtocol</h5></td>
<td>Cond.</td>
<td>(empty); http if imageUrlHostName attribute supplied</td>
</tr>
</tr>
<td colspan="3">The protocol that will be used to generate the imageUrl, such as http, https, or ftp. 
Defaults to "http" if imageUrlHostName attribute is supplied. Set to "*" to use the protocol of the current request.</td>
</tr>
<tr>
<td><h5>imageUrlHostName</h5></td>
<td>Cond.</td>
<td>(empty); current request host name if imageUrlProtocol attribute supplied</td>
</tr>
</tr>
<td colspan="3">The host name that will be used to generate the imageUrl, such as www.somewhere.com.
Defaults to the host name of the current request if imageUrlProtocol attribute is supplied.</td>
</tr>
<tr>
<td><h5>targetFrame</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Optional target frame for the node link.</td>
</tr>




<tr>
<th colspan="3"><h3>URL/Routing Attributes</h3></th>
</tr>
<tr>
<th>Attribute</th><th>Required?</th><th>Default</th>
</tr>
<tr>
<td><h5>area</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The MVC area for the sitemap node. If not specified, it will be inherited from a node higher in the hierarchy.</td>
</tr>
<tr>
<td><h5>controller</h5></td>
<td>Yes</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The MVC controller for the sitemap node. Case-sensitive! Must not end in the suffix "Controller". If not specified, it will be inherited from a node higher in the hierarchy.</td>
</tr>
<tr>
<td><h5>action</h5></td>
<td>Cond.</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The MVC action method for the sitemap node. Required if URL is not specified.</td>
</tr>
<tr>
<td><h5>route</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Can be specified to bind the node URL generation to a specific route.</td>
</tr>
<tr>
<td><h5>inheritedRouteParameters</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Route parameters that should be inherited from the parent sitemap node in the XML hierarchy.</td>
</tr>
<tr>
<td><h5>preservedRouteParameters</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Preserved route parameter names (= values that will be used from the current request route).</td>
</tr>
<tr>
<td><h5>urlResolver</h5></td>
<td>No</td>
<td>Sitemap provider's<br/>SiteMapNodeUrlResolver<br/>instance</td>
</tr>
</tr>
<td colspan="3">Class that will be used to generate URLs for sitemap nodes.</td>
</tr>
<tr>
<td><h5>cacheResolvedUrl</h5></td>
<td>No</td>
<td>true</td>
</tr>
</tr>
<td colspan="3">Should the resolved URL be cached (true) or resolved on each request (false)? If the preservedRouteParameters attribute is used, this setting will be ignored.</td>
</tr>
<tr>
<td><h5>url</h5></td>
<td>Cond.</td>
<td>(autogenerated based on routes)</td>
</tr>
</tr>
<td colspan="3">The URL represented by the node. Required if Controller and Action are not provided. 
The value may be an absolute URL (to the current site or to an external site), root relative URL (starting with '/' ), or virtual application relative URL (starting with '~/' ).</td>
</tr>
<tr>
<td><h5>protocol</h5></td>
<td>Cond.</td>
<td>(empty); http if hostName attribute supplied</td>
</tr>
</tr>
<td colspan="3">The protocol that will be used to generate the URL, such as http, https, or ftp. 
Defaults to "http" if hostName attribute is supplied. Set to "*" to use the protocol of the current request.</td>
</tr>
<tr>
<td><h5>hostName</h5></td>
<td>Cond.</td>
<td>(empty); current request host name if protocol attribute supplied</td>
</tr>
</tr>
<td colspan="3">The host name that will be used to generate the URL, such as www.somewhere.com.
Defaults to the host name of the current request if protocol attribute is supplied.</td>
</tr>
<tr>
<td><h5>includeAmbientValuesInUrl</h5></td>
<td>Cond.</td>
<td>false</td>
</tr>
</tr>
<td colspan="3">Whether or not to include non-configured route values and/or query 
string values from the current user's request when resolving the URL. This setting affects route/action URLs only, 
if you set the url attribute explicitly, this setting has no effect.</tr>
<tr>
<th colspan="3"><h3>SEO Attributes</h3></th>
</tr>
<tr>
<th>Attribute</th><th>Required?</th><th>Default</th>
</tr>
<tr>
<td><h5>canonicalKey</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The key value for the node that contains the primary copy of the content for the current node, if it is largely similar. Cannot be used in conjunction with canonicalUrl.</td>
</tr>
<tr>
<td><h5>canonicalUrl</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">The primary URL for what is completely or mostly duplicated content on the current node. 
The value may be an absolute URL (to the current site or to an external site), root relative URL (starting with '/' ), or virtual application relative URL (starting with '~/' ). 
Cannot be used in conjunction with canonicalKey.</td>
</tr>
<tr>
<td><h5>canonicalUrlProtocol</h5></td>
<td>Cond.</td>
<td>(empty); http if canonicalUrlHostName attribute supplied</td>
</tr>
</tr>
<td colspan="3">The protocol that will be used to generate the URL, such as http, https, or ftp. 
Defaults to "http" if canonicalUrlHostName attribute is supplied. Set to "*" to use the protocol of the current request.</td>
</tr>
<tr>
<td><h5>canonicalUrlHostName</h5></td>
<td>Cond.</td>
<td>(empty); current request host name if canonicalUrlProtocol attribute supplied</td>
</tr>
</tr>
<td colspan="3">The host name that will be used to generate the URL, such as www.somewhere.com.
Defaults to the host name of the current request if canonicalUrlProtocol attribute is supplied.</td>
</tr>
<tr>
<td><h5>metaRobotsValues</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">A space-delimited list of values to apply to the robots meta tag. These will apply to all robots that crawl the site. Allowed values: index, noindex, follow, nofollow, none, noarchive, nocache, nosnippet, nopreview, noodp, noydir.</td>
</tr>
<tr>
<td><h5>lastModifiedDate</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Last modified date for the node. Will be output to sitemaps XML for search engines.</td>
</tr>
<tr>
<td><h5>changeFrequency</h5></td>
<td>No</td>
<td>Undefined</td>
</tr>
</tr>
<td colspan="3">Change frequency for the node. Will be output to sitemaps XML for search engines.</td>
</tr>
<tr>
<td><h5>updatePriority</h5></td>
<td>No</td>
<td>Undefined</td>
</tr>
</tr>
<td colspan="3">Update priority for the node. Will be output to sitemaps XML for search engines.</td>
</tr>



<tr>
<th colspan="3"><h3>Other Attributes</h3></th>
</tr>
<tr>
<th>Attribute</th><th>Required?</th><th>Default</th>
</tr>
<tr>
<td><h5>key</h5></td>
<td>No</td>
<td>(autogenerated)</td>
</tr>
</tr>
<td colspan="3">The unique identifier for the node.</td>
</tr>
<tr>
<td><h5>dynamicNodeProvider</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">A class name implementing MvcSiteMapProvider.IDynamicNodeProvider and providing dynamic nodes for the site map. These nodes are cached, not per-request.</td>
</tr>
<tr>
<td><h5>httpMethod</h5></td>
<td>No</td>
<td>GET</td>
</tr>
</tr>
<td colspan="3">
The HTTP method that will be used to check node accessibility. This value is used to select correct controller action if a controller has multiple action accepting different HTTP verbs. Set to * or Request to use HTTP method of current request.
</td>
</tr>
<tr>
<td><h5>roles</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Comma-separated list of roles allowed to access the node and its child nodes.
This attribute is for interoperability with non-MVC pages that are secured using ASP.NET forms authentication. 
For MVC, use the AuthorizeAttribute to provide security.</td>
</tr>
<tr>
<td><h5>resourceKey</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">Implicit resource key for use during localization of the node.</td>
</tr>
<tr>
<td><h5>(custom name)</h5></td>
<td>No</td>
<td>(empty)</td>
</tr>
</tr>
<td colspan="3">
Any attributes not defined in this list will automatically be parsed and added to the ISiteMapNode.Attributes dictionary and ISiteMapNode.RouteValues dictionary. 
To exclude the attribute from being added to the RouteValues dictionary (and thus the URL), add the attribute name to the configuration/appSettings value "MvcSiteMapProvider_AttributesToIgnore" in the root web.config file as a comma delimited list.
Localizable (if string data type).
</td>
</tr>


</tbody>
</table>

## XML Inheritance

### Default Behavior

By default, "area" and "controller" (route values only) are automatically inherited from the parent node if they are not explicitly specified. This allows you to use fewer attributes when configuring nodes to make the XML less verbose.

The following two XML declarations will produce exactly the same results, however as you can see the second one requires less markup because it is taking advantage of the default inheritance behavior.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<mvcSiteMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0"
            xsi:schemaLocation="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0 MvcSiteMapSchema.xsd">

    <mvcSiteMapNode title="Home" controller="Home" action="Index">
        <mvcSiteMapNode title="About" controller="Home" action="About"/>
        <mvcSiteMapNode title="Contact" controller="Home" action="Contact"/>
        <mvcSiteMapNode title="Products" controller="Products" action="Index">
            <mvcSiteMapNode title="Flashlight" controller="Products" action="Details" id="1"/>
            <mvcSiteMapNode title="AA Battery" controller="Products" action="Details" id="2"/>
        </mvcSiteMapNode>
        <mvcSiteMapNode title="Administration" area="Admin" controller="Home" action="Index">
            <mvcSiteMapNode title="Manage Products" area="Admin" controller="Products" action="Manage"/>
        </mvcSiteMapNode>
    </mvcSiteMapNode>

</mvcSiteMap>
```

```xml
<?xml version="1.0" encoding="utf-8" ?>
<mvcSiteMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0"
            xsi:schemaLocation="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0 MvcSiteMapSchema.xsd">

    <mvcSiteMapNode title="Home" controller="Home" action="Index">
        <mvcSiteMapNode title="About" action="About"/>
        <mvcSiteMapNode title="Contact" action="Contact"/>
        <mvcSiteMapNode title="Products" controller="Products" action="Index">
            <mvcSiteMapNode title="Flashlight" action="Details" id="1"/>
            <mvcSiteMapNode title="AA Battery" action="Details" id="2"/>
        </mvcSiteMapNode>
        <mvcSiteMapNode title="Administration" area="Admin" controller="Home" action="Index">
            <mvcSiteMapNode title="Manage Products" controller="Products" action="Manage"/>
        </mvcSiteMapNode>
    </mvcSiteMapNode>

</mvcSiteMap>
```

### inheritedRouteParameters

You can also specify additional route values to inherit, including custom attributes, by adding the name of the value to the inheritedRouteParameters. Multiple values should be separated by a comma.

The following 2 XML declarations will have exactly the same result.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<mvcSiteMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0"
            xsi:schemaLocation="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0 MvcSiteMapSchema.xsd">

    <mvcSiteMapNode title="Home" controller="Home" action="Index">
        <mvcSiteMapNode title="Products" controller="Products" action="Index" type="accessory">
            <mvcSiteMapNode title="Flashlight" action="Details" id="1" type="product"/>
            <mvcSiteMapNode title="AA Battery" action="Details" id="2" type="accessory"/>
        </mvcSiteMapNode>
    </mvcSiteMapNode>

</mvcSiteMap>
```

```xml
<?xml version="1.0" encoding="utf-8" ?>
<mvcSiteMap xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0"
            xsi:schemaLocation="http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-4.0 MvcSiteMapSchema.xsd">

    <mvcSiteMapNode title="Home" controller="Home" action="Index">
        <mvcSiteMapNode title="Products" controller="Products" action="Index" type="accessory">
            <mvcSiteMapNode title="Flashlight" action="Details" id="1" type="product"/>
            <mvcSiteMapNode title="AA Battery" action="Details" id="2" inheritedRouteParameters="type"/>
        </mvcSiteMapNode>
    </mvcSiteMapNode>

</mvcSiteMap>
```