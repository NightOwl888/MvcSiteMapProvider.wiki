In many web applications, sitemap nodes are directly related to content in a persistent store like a database. For example, in an e-commerce application, a list of product details pages in the sitemap maps directly to the list of products in the database. Using dynamic sitemaps, a small class can be provided to the MvcSiteMapProvider offering a list of dynamic nodes that should be included in the sitemap. This ensures the product pages do not have to be specified by hand in the sitemap XML or by using .NET attributes.

First of all, a sitemap node should be defined in XML or in attributes. This node will serve as a template and tell the MvcSiteMapProvider infrastructure to use a custom dynamic node provider.<br>

Add `dynamicNodeProvider` attribute to your newly created sitemap node in the following format: `Fully.Qualified.Class.Name, AssemblyName`. Note that the `dynamicNodeProvider` is ignored in the root node.

```xml
<mvcSiteMapNode title="Details" action="Details" dynamicNodeProvider="MvcMusicStore.Code.StoreDetailsDynamicNodeProvider, MvcMusicStore" />
```
Alternatively, you can use a MvcSiteMapNodeAttribute to attach the provider:

```csharp
[MvcSiteMapNodeAttribute(Title = "Details", ParentKey = "HomeKey", DynamicNodeProvider = "MvcMusicStore.Code.StoreDetailsDynamicNodeProvider, MvcMusicStore")]
public ActionResult Details(int id)
{
	var album = storeDB.Albums
		.Single(a => a.AlbumId == id);

	return View(album);
}
```

Next, a class implementing *MvcSiteMapProvider.IDynamicNodeProvider* or extending *MvcSiteMapProvider.DynamicNodeProviderBase* should be created in your application code. Here’s an example:<br>

```csharp
public class StoreDetailsDynamicNodeProvider 
    : DynamicNodeProviderBase 
{ 
    MusicStoreEntities storeDB = new MusicStoreEntities();

    public override IEnumerable<DynamicNode> GetDynamicNodeCollection(ISiteMapNode node) 
    { 
        // Build value 
        var returnValue = new List<DynamicNode>();

        // Create a node for each album 
        foreach (var album in storeDB.Albums.Include("Genre")) 
        { 
            DynamicNode node = new DynamicNode(); 
            node.Title = album.Title; 
            node.ParentKey = "Genre_" + album.Genre.Name; 
            node.RouteValues.Add("id", album.AlbumId);

            returnValue.Add(node); 
        }

        // Return 
        return returnValue; 
    } 
}
```

**Note:** If using an internal DI container, the instances are created dynamically using reflection based on the strings provided. If using an external DI container, the assemblies are automatically scanned for any implementations that are assignable from IDynamicNodeProvider. In both cases, a single instance of each implementation is instantiated regardless of how many nodes are configured.

### Caching

When providing dynamic sitemap nodes to the MvcSiteMapProvider, chances are that the hierarchy of nodes will become stale, for example when adding products in an e-commerce website. You can fix this by manually invalidating the cache when the data is updated:<br/>

```csharp
SiteMaps.Current.ReleaseSiteMap();
```

This will force the next client request to immediately build a new sitemap based on the changed data.
