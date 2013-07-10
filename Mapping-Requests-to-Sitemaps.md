> **Note:** The technique described on this page can only be done using an external DI container. 

There are many reasons why you might want to have more than one sitemap in an application. Some of these reasons include:

* Multi-tenant websites
* Different security requirements per user or group
* Different navigation per localized culture

In general, there are times when you need to ensure that an HTTP request gets mapped to a specific sitemap. With the power of DI, we have built a framework that allows you to do just that without making any assumptions about your specific requirements.

As a tangible example, let's say you want to make a 2-tenant web application that has 2 sitemaps and we want all of the traffic from `www.somewhere.com` to go to one sitemap and all of the traffic from `www.nowhere.com` to go to the other sitemap.

### ISiteMapCacheKeyGenerator

First of all, take a look at the default implementation of ISiteMapCacheKeyGenerator.

```csharp
using System;
using System.Text;
using MvcSiteMapProvider.Web.Mvc;

namespace MvcSiteMapProvider.Caching
{
    /// <summary>
    /// The default cache key generator. This class generates a unique cache key for each 
    /// DnsSafeHost.
    /// </summary>
    public class SiteMapCacheKeyGenerator
        : ISiteMapCacheKeyGenerator
    {
        public SiteMapCacheKeyGenerator(
            IMvcContextFactory mvcContextFactory
            )
        {
            if (mvcContextFactory == null)
                throw new ArgumentNullException("mvcContextFactory");
            this.mvcContextFactory = mvcContextFactory;
        }

        protected readonly IMvcContextFactory mvcContextFactory;

        #region ISiteMapCacheKeyGenerator Members

        public virtual string GenerateKey()
        {
            var context = mvcContextFactory.CreateHttpContext();
            var builder = new StringBuilder();
            builder.Append("sitemap://");
            builder.Append(context.Request.Url.DnsSafeHost);
            builder.Append("/");
            return builder.ToString();
        }

        #endregion
    }
}
```

This interface controls the number of sitemaps that are cached. Each unique string value that is returned from GenerateKey will cause a new sitemap to be created and cached.

As you can see, the default implementation does exactly what we want - we need 1 sitemap per DnsSafeHost, or domain name. For example, if a request were made to `http://www.somewhere.com/some-page`, the sitemap cache key would be `sitemap://www.somewhere.com/`. If a request were made to `http://www.nowhere.com/some-other-page`, the key would be `sitemap://www.nowhere.com/`. Furthermore, any request to either of these domains will have a key that is the same as all of the other requests on the domain.

But it is important to understand that you don't necessarily have to map the request this way - you can create a custom implementation of ISiteMapCacheKeyGenerator that contains the necessary logic to meet your requirements, and then inject it via DI. You could add a user group or a specific locale to the string to create sitemaps for other reasons.

### ISiteMapBuilderSet

Next, to meet our requirements, we need to create 2 sitemaps using different logic. Let's say for the sake of this example we want to make each sitemap based on a separate XML file, however we could just as well implement ISiteMapBuilder and pull the sitemap nodes from a database if we wanted to.

To set this up, we just need to do some DI configuration. Most DI containers have some way to inject a specific instance of a class using a key, name, variable reference, or submodule-based setup. I am using StructureMap in this example, because it has nice neat variables that can be passed around which also enables compile-time checking, but you could just as well use named instances in most any DI container.

First of all, we need to create 2 separate XML files. We won't be getting into that here, but if you need to see how that is done, see [Defining Sitemap Nodes in XML] (https://github.com/maartenba/MvcSiteMapProvider/wiki/Defining-Sitemap-Nodes-in-XML). Then, we need to wire up instances of FileXmlSource in our Composition Root like so:

```csharp
var somewhereXmlSource = this.For<IXmlSource>().Use<FileXmlSource>()
   .Ctor<string>("fileName").Is(Server.MapPath("~/somewhere.sitemap"));
   
var nowhereXmlSource = this.For<IXmlSource>().Use<FileXmlSource>()
   .Ctor<string>("fileName").Is(Server.MapPath("~/nowhere.sitemap"));
```

Note that you need to pass in an absolute file path to FileXmlSource, so we are calling the ASP.NET function Server.MapPath().

Now we need to set up a reserved attribute name provider to pass to our XmlSiteMapBuilder instances. We need to do this explicitly because it has a parameter that is an array of strings that needs to be specified explicitly in most DI containers.

```csharp
var reservedAttributeNameProvider = this.For<ISiteMapXmlReservedAttributeNameProvider>()
    .Use<SiteMapXmlReservedAttributeNameProvider>()
    .Ctor<IEnumerable<string>>("attributesToIgnore").Is(new string[0]);
```

Next, we need to create our SiteMapBuilder instances and pass in our FileXmlSource references we created earlier, as well as the reserved attribute name provider reference.

```csharp
var somewhereBuilder = this.For<ISiteMapBuilder>().Use<XmlSiteMapBuilder>()
    .Ctor<ISiteMapXmlReservedAttributeNameProvider>().Is(reservedAttributeNameProvider)
    .Ctor<IXmlSource>().Is(somewhereXmlSource);
	
var nowhereBuilder = this.For<ISiteMapBuilder>().Use<XmlSiteMapBuilder>()
    .Ctor<ISiteMapXmlReservedAttributeNameProvider>().Is(reservedAttributeNameProvider)
    .Ctor<IXmlSource>().Is(nowhereXmlSource);
```

Lastly, we need to set up our SiteMapBuilderSet instances and inject them into the SiteMapBuilderSetStrategy constructor.

```csharp
this.For<ISiteMapBuilderSetStrategy>().Use<SiteMapBuilderSetStrategy>()
    .EnumerableOf<ISiteMapBuilderSet>().Contains(x =>
    {
        x.Type<SiteMapBuilderSet>()
            .Ctor<string>("instanceName").Is("somewhereSet")
            .Ctor<bool>("securityTrimmingEnabled").Is(false)
            .Ctor<bool>("enableLocalization").Is(false)
            .Ctor<ISiteMapBuilder>().Is(somewhereBuilder)
            .Ctor<ICacheDetails>().Is(cacheDetails);
        x.Type<SiteMapBuilderSet>()
            .Ctor<string>("instanceName").Is("nowhereSet")
            .Ctor<bool>("securityTrimmingEnabled").Is(false)
            .Ctor<bool>("enableLocalization").Is(false)
            .Ctor<ISiteMapBuilder>().Is(nowhereBuilder)
            .Ctor<ICacheDetails>().Is(cacheDetails);
    });
```

It is important to note that we have given each SiteMapBuilderSet an instance name that will be used later in the setup. SecurityTrimmingEnabled and EnableLocalization are settings that will be passed to the SiteMap during its construction. We pass in our builder references as well. The cacheDetails is required to tell the framework how to cache the sitemap, and its setup can be seen on the [Configuring MvcSiteMapProvider] (https://github.com/maartenba/MvcSiteMapProvider/wiki/Configuring-MvcSiteMapProvider) page or in any of the Nuget packages that contain DI modules.

### ISiteMapCacheKeyToBuilderSetMapper

Now that we have our sitemap cache keys and builders in place, we just need to specify which key belongs to which sitemap. _ISiteMapCacheKeyToBuilderSetMapper_ exists because you may wish to create a relationship between cache keys and builders that is not one to one. In our case, one to one is exactly what we want, but the default implementation maps every request to a builder named "default", so we will need to build our own to meet our requirement.

```csharp
public class CustomSiteMapCacheKeyToBuilderSetMapper 
    : ISiteMapCacheKeyToBuilderSetMapper
{
    public virtual string GetBuilderSetName(string cacheKey)
    {
        switch (cacheKey)
        {
            case "sitemap://www.somewhere.com/":
                return "somewhereSet";
            case "sitemap://www.nowhere.com/":
                return "nowhereSet";
        }
    }
}
```

You could just as well pull this mapping from a configuration file or database, but for our simple example we are hard coding the strings.

Now that we have that class implemented, we just need to go back to our Composition Root and add our injection code.

```csharp
this.For<ISiteMapCacheKeyToBuilderSetMapper>().Use(CustomSiteMapCacheKeyToBuilderSetMapper);
```

That's it! Now each web domain will have its own sitemap that is based on a separate XML file. In turn, each site can have its own navigation structure that is independent of the other, despite the fact they are in the same application.