MvcSiteMapProvider has had some significant updates going from v3 to v4. This page outlines the upgrade path from v3 to v4.

### Updating the NuGet package
The first part of the upgrade from v3 to v4 will be updating the NuGet package. Before, MvcSiteMapProvider only had one NuGet package. Today, it has been split in multiple, of which the following ones are good to know at this time:
* ```MvcSiteMapProvider.Web``` containing all views and ```web.config``` changes
* ```MvcSiteMapProvider.MVC<version>.Core``` containing the library itself

Upgrading from v3 to v4 consists of installing the correct packages for your ASP.NET MVC version:
* For MVC 2, install ```MvcSiteMapProvider.MVC2``` and uninstall ```MvcSiteMapProvider```
* For MVC 3, install ```MvcSiteMapProvider.MVC3``` and uninstall ```MvcSiteMapProvider```
* For MVC 4, install ```MvcSiteMapProvider.MVC4``` and uninstall ```MvcSiteMapProvider``` -or- upgrade ```MvcSiteMapProvider```, which will pull in all required dependencies.

The ```MvcSiteMapProvider.Web``` update will add views and all required runtime dependencies to your project.

In .NET versions prior to .NET 4.0, one line of code should be added to the ```Application_Start()``` event of ```Global.asax```:

```csharp
MvcSiteMapProvider.DI.Composer.Compose();
```

Note that this code is automatically executed if using .NET 4.0 or higher by the use of WebActivator, so in most cases you will not need to call it manually. 

### Updating sitemap XML
As with any mayor version upgrade we have had earlier, the XML schema for your sitemap file should updated. For this upgrade it should be changed from ```http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-3.0``` to ```http://mvcsitemap.codeplex.com/schemas/MvcSiteMap-File-3.0```.

### Updating configuration
MvcSiteMapProvider v3 was based on the ASP.NET provider model. In v4, we have removed that dependency. This brings some changes to configuration.

Depending on how you load the new version of MvcSiteMapProvider the configuration may be different. However since this is an upgrade the default approach will be used. Refer to (the configuration reference page)[https://github.com/maartenba/MvcSiteMapProvider/wiki/Configuring-MvcSiteMapProvider#using-the-internal-di-container] for detailed information about configuring MvcSiteMapProvider.

In short, the following configuration from v3 should be removed from your ```Web.config``` file:

```xml
<siteMap enabled="false">
  <providers>
    <add name="MvcSiteMapProvider" type="MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider" 
         siteMapFile="~/Mvc.Sitemap"
         securityTrimmingEnabled="true"
         cacheDuration="5"
         enableLocalization="true"
         scanAssembliesForSiteMapNodes="true" 
         excludeAssembliesForScan="" 
         includeAssembliesForScan="" 
         attributesToIgnore="bling,visibility" 
         nodeKeyGenerator="MvcSiteMapProvider.DefaultNodeKeyGenerator, MvcSiteMapProvider" 
         controllerTypeResolver="MvcSiteMapProvider.DefaultControllerTypeResolver, MvcSiteMapProvider"
         actionMethodParameterResolver="MvcSiteMapProvider.DefaultActionMethodParameterResolver, MvcSiteMapProvider" 
         aclModule="MvcSiteMapProvider.DefaultAclModule, MvcSiteMapProvider"
         routeMethod=""
         siteMapNodeUrlResolver="MvcSiteMapProvider.DefaultSiteMapNodeUrlResolver, MvcSiteMapProvider" 
         siteMapNodeVisibilityProvider="MvcSiteMapProvider.DefaultSiteMapNodeVisibilityProvider, MvcSiteMapProvider" 
         siteMapProviderEventHandler="MvcSiteMapProvider.DefaultSiteMapProviderEventHandler, MvcSiteMapProvider" />
  </providers>
</siteMap>
```

The above configuration will ***not*** be picked up by MvcSiteMapProvider v4. Instead, the following should be provided:

```xml
<appSettings>
    <add key="MvcSiteMapProvider_UseExternalDIContainer" value="false"/>
    <add key="MvcSiteMapProvider_SiteMapFileName" value="~/Mvc.sitemap"/>
    <add key="MvcSiteMapProvider_ScanAssembliesForSiteMapNodes" value="false"/>
    <add key="MvcSiteMapProvider_ExcludeAssembliesForScan" value=""/>
    <add key="MvcSiteMapProvider_IncludeAssembliesForScan" value=""/>
    <add key="MvcSiteMapProvider_AttributesToIgnore" value=""/>
    <add key="MvcSiteMapProvider_CacheDuration" value="5"/>
    <add key="MvcSiteMapProvider_ControllerTypeResolverAreaNamespacesToIgnore" value=""/>
    <add key="MvcSiteMapProvider_DefaultSiteMapNodeVisibiltyProvider" value=""/>
    <add key="MvcSiteMapProvider_SecurityTrimmingEnabled" value="false"/>
    <add key="MvcSiteMapProvider_EnableLocalization" value="true"/>
</appSettings>
```

Many of these settings map to their v3 counterpart and their values can be copied in. All type overrides that were available, for example for specifying which ```aclModule``` to use, have been moved towards a dependency injection strategy. If you need to override any of these types (or others, more overrides are available in v4), refer the (dependency injection documentation)[https://github.com/maartenba/MvcSiteMapProvider/wiki/Configuring-MvcSiteMapProvider#using-an-external-di-container].

### Updating dynamic node providers
The interface for dynamic node providers has changed from v3 to v4. The ```DynamicNodeProviderBase``` class which could be inherited by v3 dynamic node providers has been changed. From now on, dynamic node providers should implement the ```IDynamicNodeProvider``` interface instead.

Upgrading is easy:
* Change the class to implement ```IDynamicNodeProvider``` instead of inheriting ```DynamicNodeProviderBase```.
* The signature of the ```GetDynamicNodeCollection``` method has not been changed, no changes on your end will be needed.
* The ```GetCacheDescription``` method is no longer being called and must be removed.
* A new method, ```AppliesTo```, must be implemented. It should return true/false based on whether the dynamic node provider can be used within a given sitemap. This method can always return true if you are only using one sitemap file.

No further code changes should be required to dynamic node providers.