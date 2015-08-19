## Web Services
.netTiers will allow you to create a Web Service provider which exposes your Data API.  This is very beneficial if you need to use .netTiers in a client server application, or if you just need to expose your data to a 3rd party.

### Configuring Generated Web Services
Once you've generated your solution, you will want to change your default provider on the client application.  So this would be on the application that will be consuming web services.  In the App/Web.config, you will want to change the default provider to WsNetTiersProvider in the netTiersServiceSection.

### Configuration

In the web.config file of your application, add the following to define the &lt;netTiersService&gt; node. The &lt;section&gt; tag must be on one line.

```xml
    <configuration>
       <configSections>
          <section name="netTiersService" 
          type="North.DataAccessLayer.Bases.NetTiersServiceSection, 
          North.DataAccessLayer" allowDefinition="MachineToApplication" restartOnExternalChanges="true"/>
       </configSections>
       ...
    </configuration>
```

Once the &lt;netTiersService&gt; has been defined, we add it to the web.config file. Note that its location is outside the &lt;system.web&gt; tag.

```xml
  <netTiersService defaultProvider="WsNetTiersProvider">
    <providers>
      <!--*** SqlClient Provider ***
      connectionStringName: sqlclient connection string to the db
      useStoredProcedure: if trueindicates that we use the stored procedures, otherwise, we use parametrized queries that are embedded.
    -->

      <add name="SqlNetTiersProvider" type="Northwind.Data.SqlClient.SqlNetTiersProvider, Northwind.Data.SqlClient"                                              
connectionStringName="netTiersConnectionString" useStoredProcedure="false" 
providerInvariantName="System.Data.SqlClient" entityFactoryType="Northwind.Entities.EntityFactory" enableEntityTracking="true" />

      <!-- 
        *** WebserviceClient Provider ***
        The url parameter indicates the webservices url (ex: http://localhost/NorthWind/NorthWindServices.aspx)
      -->

      <add name="WsNetTiersProvider" type="Northwind.Data.WebServiceClient.WsNetTiersProvider, Northwind.Data.WebServiceClient" url="http://localhost/NorthwindServices/NorthwindServices.asmx" />
    </providers>
  </netTiersService>
```

If you are building a Windows Forms application then you would put the following in the app.config...
```xml
  <configSections>
      <section name="netTiersService" type="Northwind.Data.Bases.NetTiersServiceSection, Northwind.Data" allowDefinition="MachineToApplication" restartOnExternalChanges="true"/>
  </configSections>
  <netTiersService defaultProvider="WsNetTiersProvider">
    <providers>
      <!-- 
        *** WebserviceClient Provider ***
        The url parameter indicates the webservices url (ex: http://localhost/NorthWind/NorthWindServices.aspx)
      -->

      <add name="WsNetTiersProvider" type="Northwind.Data.WebServiceClient.WsNetTiersProvider, Northwind.Data.WebServiceClient" url="http://localhost/NorthwindServices/NorthwindServices.asmx" />
    </providers>
  </netTiersService>
```

### Using Web Service Provider
 Now that you have a generated solution, the first thing you will want to do is perform a Build,  Control + B .   This build will fail,  only because the WebService Client does not have an updated  set of proxy classes for your Web Reference.  We did the build however to create the actual WebService Project so that now it can be discoverable.

You can now browse to your web service and view all the of the exposed data API Methods:
![Webservice Exposed API](https://raw.githubusercontent.com/wiki/netTiers/netTiers/images/NorthwindWebServices.png)

### Updating Web Reference
In your project browse to the Web Service Client project.
![Updating Your Web Reference](https://raw.githubusercontent.com/wiki/netTiers/netTiers/images/WebServiceClient.png)

Then you simply have to update your web reference for the WsProxy by right clicking - [Update Web Reference].  Also, Please ensure that the Web Reference URL property is the correct Url mapping for your web services endpoint.

![Updating Your Web Reference](https://raw.githubusercontent.com/wiki/netTiers/netTiers/images/UpdateWebReference.png)

Once this has been updated, please do one more build, this time, there should be no compilation errors. If you still have errors, copy the DLLs from your entity and data bin/debug directories over to the service client bin/debug.

On the server, with the actual web service endpoint, you will notice, that it's web.config does indeed use the SqlNetTiersProvider.  This is correct and should not be modified, because now you want to directly communicate with your SQL Database.

### Updating Other References
If you are building a Windows Forms application then you will want to update that project's references to point to the Data, Entities, and WebServiceClient projects or dll's.  In this example that would be `Northwind.Data`, `Northwind.Entities`, and `Northwind.Data.WebServiceClient`.

### Accessing your Data

Once you have completed the previous step, you are now free to use the client just as you would if you were using the SqlNetTiersProvider.

**Example:**
```csharp
       using Northwind.Data;
       using Northwind.Entities;
       using Northwind.Data.WebServiceClient;

       TList<Orders> list = DataRepository.OrdersProvider.GetAll();
```

**Will call EntityProviderBaseCore.cs:**
```csharp
        /// <summary>
        /// Gets all rows from the DataSource.
        /// </summary>
        /// <returns>Returns a TList of Entity objects.</returns>
        public TList<Entity> GetAll()
        {
            return GetAll(null);
        }
```

**Will call WsOrdersProvider.generated.cs:**
```csharp
        /// <summary>
        ///    Gets All rows from the DataSource.
        /// </summary>
        /// <param name="transactionManager"> object</param>
        /// <param name="start">Row number at which to start reading.</param>
        /// <param name="pageLength">Number of rows to return.</param>
        /// <param name="count">out parameter to get total records </param>     
        /// <remarks></remarks>
        /// <returns>Returns a TList<Northwind.Entities.Orders></returns>
        public override Northwind.Entities.TList<Orders> GetAll(
            TransactionManager transactionManager, 
            int start,  
            int pageLength, 
            out int count)
        {
            WsProxy.NorthwindServices proxy = new WsProxy.NorthwindServices();
            proxy.Url = this._url;

            WsProxy.Orders[] items = 
                proxy.OrdersProvider_GetAll(start, pageLength, out count);

             return Convert(items); 
        }
``

This calls the web service via the proxy class and returns your query.  This will also convert the items back into a TList<Orders> instead of returning an array of proxy Orders.