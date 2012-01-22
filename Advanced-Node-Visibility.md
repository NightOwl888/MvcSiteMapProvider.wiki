In some situations, nodes should be visible in the breadcrumb trail but not in a complete sitemap. This can be solved using the concept of *ISiteMapNodeVisibilityProvider*, that can be specified globally for every node in the sitemap or granularly on a specific sitemap node.

It is possible to implement your own *ISiteMapNodeVisibilityProvider*, as is done in the sample application. There is also a standard *FilteredSiteMapNodeVisibilityProvider*, which filters sitemap node visibility based on the control that is currently rendering the sitemap node.

## Using FilteredSiteMapNodeVisibilityProvider

In order to make use of *FilteredSiteMapNodeVisibilityProvider*, the following steps should be taken:

1 - Modify Web.config and set the attributesToIgnore attribute to contain "visibility", like so:
```xml
<siteMap defaultProvider="MvcSiteMapProvider" enabled="true"> 
  <providers> 
    <clear /> 
    <add name="MvcSiteMapProvider" 
         type="MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider" 
         ...
         attributesToIgnore="visibility" 
         ...
         /> 
  </providers> 
</siteMap>
```
<br>
2 - If the *FilteredSiteMapNodeVisibilityProvider* should be used globally for all nodes in the sitemap, modify Web.config and set the siteMapNodeVisibilityProvider attribute to "MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider". Here's an example:
```xml
<siteMap defaultProvider="MvcSiteMapProvider" enabled="true"> 
  <providers> 
    <clear /> 
    <add name="MvcSiteMapProvider" 
         type="MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider" 
         ...
         attributesToIgnore="visibility" 
         ...
         siteMapNodeVisibilityProvider="MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider"
         /> 
  </providers> 
</siteMap>
```
<br>
3 - For every node, specify the visibility attribute. Here's an example:
```xml
<mvcSiteMapNode title="Administration" area="Admin" clickable="false" visibility="SiteMapPathHelper,!*" />
```
<br>
The visibility attribute can contain a comma-separated list of controls in which the sitemap node should be rendered or not. These are processed left-to-right and can be inverted using an exclamation mark. Here's a break down of the above example:<br>

| **Directive** | **Meaning** |
| ------------- | ----------- |
| SiteMapPathHelper | The node is visible in the SiteMapPathHelper. |
| !* | The node is invisible in any other control. |

Note that an implicit * (The node is visible in any control) is added at the end of the list.