After downloading the MvcSiteMapProvider, you will have to add a reference to the assembly in your project. Also, you will have to register the provider in your Web.config file. Add the following code somewhere in the `<system.web>` section:<br>

```xml
<siteMap defaultProvider="MvcSiteMapProvider" enabled="true"> 
  <providers> 
    <clear /> 
    <add name="MvcSiteMapProvider" 
         type="MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider" 
         siteMapFile="" 
         securityTrimmingEnabled="false" 
         cacheDuration="5"
         enableLocalization="false" 
         scanAssembliesForSiteMapNodes="false" 
         excludeAssembliesForScan="" 
         includeAssembliesForScan="" 
         attributesToIgnore="" 
         nodeKeyGenerator="MvcSiteMapProvider.DefaultNodeKeyGenerator, MvcSiteMapProvider" 
         controllerTypeResolver="MvcSiteMapProvider.DefaultControllerTypeResolver, MvcSiteMapProvider" 
         actionMethodParameterResolver="MvcSiteMapProvider.DefaultActionMethodParameterResolver, MvcSiteMapProvider" 
         aclModule="MvcSiteMapProvider.DefaultAclModule, MvcSiteMapProvider" 
         siteMapNodeUrlResolver="MvcSiteMapProvider.DefaultSiteMapNodeUrlResolver, MvcSiteMapProvider"
         siteMapNodeVisibilityProvider="MvcSiteMapProvider.DefaultSiteMapNodeVisibilityProvider, MvcSiteMapProvider"
         siteMapProviderEventHandler="MvcSiteMapProvider.DefaultSiteMapProviderEventHandler, MvcSiteMapProvider"
         /> 
  </providers> 
</siteMap>
```
<br>
The following configuration directives can be specified:

<!-- table markdown could be further simplified to use PHP Markdown Tables:
     http://michelf.com/projects/php-markdown/extra/#table -->
<table>
<tbody>
<tr>
<th>Directive</th><th>Required?</th><th>Default</th><th>Description</th>
</tr>
<tr>
<td>siteMapFile</td>
<td>No</td>
<td>(empty)</td>
<td>The sitemap XML file to use.</td>
</tr>
<tr>
<td>securityTrimmingEnabled</td>
<td>No</td>
<td>false</td>
<td>Use security trimming? When enabled, nodes that the user can not access will not be displayed in any sitemap control.</td>
</tr>
<tr>
<td>cacheDuration</td>
<td>No</td>
<td>5</td>
<td>Number of minutes the sitemap is cached on the server before refreshing nodes.</td>
</tr>
<tr>
<td>enableLocalization</td>
<td>No</td>
<td>false</td>
<td>Enables localization of sitemap nodes.</td>
</tr>
<tr>
<td>scanAssembliesForSiteMapNodes</td>
<td>No</td>
<td>false</td>
<td>Scan assemblies for sitemap nodes defined in code?</td>
</tr>
<tr>
<td>excludeAssembliesForScan</td>
<td>No</td>
<td>(empty)</td>
<td>Comma-separated list of assemblies that should be skipped when scanAssembliesForSiteMapNodes is enabled. Note that all assemblies in the ~/bin folder except those referenced in the excludeAssembliesForScan attribute are scanned for sitemap nodes.</td>
</tr>
<tr>
<td>includeAssembliesForScan</td>
<td>No</td>
<td>(empty)</td>
<td>Comma-separated list of assemblies that should be included when scanAssembliesForSiteMapNodes is enabled. Note that only assemblies referenced in the includeAssembliesForScan attribute are scanned for sitemap nodes.</td>
</tr>
<tr>
<td>attributesToIgnore</td>
<td>No</td>
<td>(empty)</td>
<td>Comma-separated list of attributes defined on a sitemap node that should be ignored by the MvcSiteMapProvider.</td>
</tr>
<tr>
<td>nodeKeyGenerator</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultNodeKeyGenerator,<br/> MvcSiteMapProvider</td>
<td>Class that will be used to generate sitemap node keys.</td>
</tr>
<tr>
<td>controllerTypeResolver</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultControllerTypeResolver,<br/> MvcSiteMapProvider</td>
<td>Class that will be used to resolve the controller for a specific sitemap node.</td>
</tr>
<tr>
<td>actionMethodParameterResolver</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultActionMethodParameterResolver,<br/> MvcSiteMapProvider</td>
<td>Class that will be used to determine the list of parameters on a sitemap node.</td>
</tr>
<tr>
<td>aclModule</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultAclModule, <br/>MvcSiteMapProvider</td>
<td>Class that will be used to verify security and access rules for sitemap nodes.</td>
</tr>
<tr>
<td>siteMapNodeUrlResolver</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultSiteMapNodeUrlResolver, <br/>MvcSiteMapProvider</td>
<td>Class that will be used to generate URLs for sitemap nodes.</td>
</tr>
<tr>
<td>siteMapNodeVisibilityProvider</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultSiteMapNodeVisibilityProvider, MvcSiteMapProvider</td>
<td>Class that will be used to determine visibility for a sitemap node.</td>
</tr>
<tr>
<td>siteMapProviderEventHandler</td>
<td>No</td>
<td>MvcSiteMapProvider.&crarr;<br/>DefaultSiteMapProviderEventHandler</td>
<td>Class that can handle specific events, such as when adding a SiteMapNode.</td>
</tr>
</tbody>
</table>