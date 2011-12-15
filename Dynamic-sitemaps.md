<p>In many web applications, sitemap nodes are directly related to content in a persistent store like a database.For example, in an e-commerce application, a list of product details pages in the sitemap maps directly to the list of products in the database. Using dynamic sitemaps, a small class can be provided to the MvcSiteMapProvider offering a list of dynamic nodes that should be incldued in the sitemap. This ensures the product pages do not have to be specified by hand in the sitemap XML.<br /><br />First of all, a sitemap node should be defined in XML. This node will serve as a template and tell the MvcSiteMapProvider infrastructure to use a custom dynamic node provider:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">mvcSiteMapNode</span> <span style="color: red;">title</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">Details</span><span style="color: black;">"</span> <span style="color: red;">action</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">Details</span><span style="color: black;">"</span> <span style="color: red;">dynamicNodeProvider</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcMusicStore.Code.StoreDetailsDynamicNodeProvider, MvcMusicStore</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span>
</pre>
</div>
<p><br />Next, a class implementing <em>MvcSiteMapProvider.Extensibility.IDynamicNodeProvider</em> or extending <em>MvcSiteMapProvider.Extensibility.DynamicNodeProviderBase</em> should be created in your application code. Here&rsquo;s an example:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">public</span> <span style="color: blue;">class</span> StoreDetailsDynamicNodeProvider 
    : DynamicNodeProviderBase 
{ 
    MusicStoreEntities storeDB = <span style="color: blue;">new</span> MusicStoreEntities();

    <span style="color: blue;">public</span> <span style="color: blue;">override</span> IEnumerable&lt;DynamicNode&gt; GetDynamicNodeCollection() 
    { 
        <span style="color: green;">// Build value </span>
        <span style="color: blue;">var</span> returnValue = <span style="color: blue;">new</span> List&lt;DynamicNode&gt;();

        <span style="color: green;">// Create a node for each album </span>
        <span style="color: blue;">foreach</span> (<span style="color: blue;">var</span> album <span style="color: blue;">in</span> storeDB.Albums.Include(<span style="color: #a31515;">"Genre"</span>)) 
        { 
            DynamicNode node = <span style="color: blue;">new</span> DynamicNode(); 
            node.Title = album.Title; 
            node.ParentKey = <span style="color: #a31515;">"Genre_"</span> + album.Genre.Name; 
            node.RouteValues.Add(<span style="color: #a31515;">"id"</span>, album.AlbumId);

            returnValue.Add(node); 
        }

        <span style="color: green;">// Return </span>
        <span style="color: blue;">return</span> returnValue; 
    } 
}
</pre>
</div>
<h2>Cache dependency</h2>
<p>When providing dynamic sitemap nodes to the MvcSiteMapProvider, chances are that the hierarchy of nodes will become stale, for example when adding products in an e-commerce website. This can be solved by specifying a CacheDescriptor on your MvcSiteMapProvider.Extensibility.IDynamicNodeProvider implementation:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">public</span> <span style="color: blue;">class</span> StoreDetailsDynamicNodeProvider 
    : DynamicNodeProviderBase 
{ 
    MusicStoreEntities storeDB = <span style="color: blue;">new</span> MusicStoreEntities();

    <span style="color: blue;">public</span> <span style="color: blue;">override</span> IEnumerable&lt;DynamicNode&gt; GetDynamicNodeCollection() 
    { 
        <span style="color: green;">// ... </span>
    } 

    <span style="color: blue;">public</span> <span style="color: blue;">override</span> CacheDescription GetCacheDescription() 
    { 
        <span style="color: blue;">return</span> <span style="color: blue;">new</span> CacheDescription(<span style="color: #a31515;">"StoreDetailsDynamicNodeProvider"</span>) 
        { 
            SlidingExpiration = TimeSpan.FromMinutes(1) 
        }; 
    } 
}
</pre>
</div>