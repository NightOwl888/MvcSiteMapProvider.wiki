<p>When building a website, chances are that you want to provide an XML sitemap used for search engine indexing.</p>
<h2>Option 1: Using the XmlSiteMapController class</h2>
<p>If you just require a sitemap.xml file to be available, consider adding teh following line of code in the <em>Application_Start</em> event:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">using</span> System;
<span style="color: blue;">using</span> System.Collections.Generic;
<span style="color: blue;">using</span> System.Linq;
<span style="color: blue;">using</span> System.Web;
<span style="color: blue;">using</span> System.Web.Mvc;
<span style="color: blue;">using</span> System.Web.Routing;
<span style="color: blue;">using</span> MvcSiteMapProvider.Web;

<span style="color: blue;">namespace</span> MvcMusicStore
{
    <span style="color: blue;">public</span> <span style="color: blue;">class</span> MvcApplication : System.Web.HttpApplication
    {
        <span style="color: blue;">public</span> <span style="color: blue;">static</span> <span style="color: blue;">void</span> RegisterRoutes(RouteCollection routes)
        {
            <span style="color: green;">// ... your routes registration here</span>
        }

        <span style="color: blue;">protected</span> <span style="color: blue;">void</span> Application_Start()
        {
            AreaRegistration.RegisterAllAreas();

            XmlSiteMapController.RegisterRoutes(RouteTable.Routes); <span style="color: green;">// &lt;-- register sitemap.xml, add this line of code</span>

            RegisterRoutes(RouteTable.Routes);
        }
    }
}
</pre>
</div>
<p><br />This will make sitemap.xml available in the easiest way.</p>
<h3>Large sitemaps</h3>
<p>Whenever a sitemap exceeds 50.000 nodes, the <em>XmlSiteMapController</em> will automatically split your sitemap into a sitemap index file (<em>sitemap.xml</em>) which references sub-sitemaps (<em>sitemap-1.xml</em>, <em>sitemap-2.xml</em> etc.) as described on <a class="externalLink" href="http://www.sitemaps.org/protocol.php">http://www.sitemaps.org/protocol.php</a>.</p>
<h2>Option 2: Using the XmlSiteMapResult class</h2>
<p>The XmlSiteMapResult class creates an XML sitemap that can be submitted to Google, Yahoo and other search engines to help them crawl your website better. The usage is very straightforward:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">public</span> <span style="color: blue;">class</span> HomeController
{ 
    <span style="color: blue;">public</span> ActionResult SiteMapXml() 
    { 
        <span style="color: blue;">return</span> <span style="color: blue;">new</span> XmlSiteMapResult(); 
    } 
}
</pre>
</div>
<p><br />Optionally, a starting node can also be specified in the constructor of theXmlSiteMapResult .</p>
<h2>GZip compression of sitemap files</h2>
<p>Whenever a client sends an HTTP request header with <em>Accept-encoding</em> set to a value of <em>gzip</em> or <em>deflate</em>, the <em>XmlSiteMapResult</em> class (which is also used internally in the <em>XmlSiteMapController</em>) will automatically compress the sitemap using GZip compression.</p>