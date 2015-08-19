## Business Component Layer

### About: Business Component Layer
The Business Component Layer should be thought of the force field of your application.  Ok, maybe not a force field, but any request to the API should go through this layer.  The component layer, simply put, defines the boundaries for your entire business logic and data API.  

The Component Layer in a nutshell then is where you will find code that controls: business processes, workflow, authorization, application health, and your data API.  Not to pigeon hole this layer too much, it's very possible that you will see many other functionalities in this layer, since it not only drives your application, but also is the lifeline of your entire application.

### Component Layer Roles:

Stay Healthy - It's vastly important to always ensure the health of your application.  This means that this layer is responsible for the calls going into your API and the data or errors coming back out of the lifeline of your application.  It is important that you capture all known errors and handle them appropriately, items such as unhandled exceptions should almost never go back to the consuming layer without the Component Layer knowing about it first.  Things you should consider doing, create an exception policy that logs/emails unexpected exceptions.  While it's very important that the Component Layer knows about every unhandled exception, it's even more important for you to be aware of it.  An application often times can not stay healthy without some type of monitoring by the development team.  
Authorization - Runtime authorization is very important in an application where the data is sensitive.  Take for instance if you were writing an HR application, you would not want to reveal anyone's salary information unless the SecurityPrincipal in question was authorized to.  Keeping your authorization in your entry point helps keep your application safe from lurkers.

Business Process & Workflow - The crux of any application is to manage the business processes and workflow in a functional and secure manner.  Many many technology generations ago, so that makes it 5 years ago, many applications were built with the workflow right in the UI, or the workflow would not account for authorization or security.  Our focus as developers has shifted to become more focused on quite a few more requirements of a business application.  Meaning, it's extremely important to keep your applications flexible enough for sudden changes in workflow and business processes, while maintaining the proper security and authorization. This is not always a trivial task with some very complex requirements.  

#### .netTiers Business Component Layers
There are two primary different types of business component layers that .netTiers will generate out of the box for you based on frequent patterns found in enterprise applications.  The ServiceLayer and DomainModel,  are two patterns that are frequently used when creating and manipulating object domains.  There are many things to keep in mind when choosing a Business Component Layer. We will discuss each of them to a further extent, but please read a primer on these patterns. 

[ServiceLayer](http://martinfowler.com/eaaCatalog/serviceLayer.html)
[Domain Model](http://martinfowler.com/eaaCatalog/domainModel.html)

#### Things To Consider:
* Why do I have to use a Business Component Layer?     
* What is a Business Component?
* Which Business Component implementation is the best?
* How can I leverage existing code?

### Service Layer

**Getting Started:**
You can use the Service to manage all of your Create, Read, Update, Delete, DeepLoad/Save
operations without having to get into creating a pipeline for those requests.  We felt we did 
not want to burden the developer in jumping through many hoops to work with his data repository.

Here's a simple sample that gets all of my accounts from an Accounts Table.

```csharp
    AccountService accountsService = new AccountsService();
    TList<Accounts> accountList = accountsService.GetAll();
```

Stepping through the logic, the AccountsService will Authorize the request by the current security
context if authorization is enabled.  It will check to see the current ConnectionScope,  to figure out if 
a Transaction is opened and which dataProvider to use.  There is a simple way to configure the provider you 
would like to use, be it the sqlClientProvider vs webServiceProvider, multiple configured databases for the same 
provider type, or dynamic connection strings  More on this later.  

It will then get the current settings from the ConnectionScope to use to make the correct call for the DataRepository.
The call will be sent into the DataRepository and returned back to the ServiceLayer.  If there is an exception, HandleException is called and checks to see if you've implemented a custom exception handling scheme, i.e. log & rethrow, stop, have a custom handler.  

All of which is done via Configuration in the app/web.config from the ExceptionHandling  Capabilities from Enterprise Library. A full sample entlib.config is generated for you when generating the UnitTests for your application.  You can get a feel for some of the types of options you have.

#### ExceptionHandling Configuration:
```xml
  <exceptionHandling>
    <exceptionPolicies>
      <add name="NoneExceptionPolicy">
        <exceptionTypes>
          <add type="System.Exception, mscorlib, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"
              postHandlingAction="None" name="Exception">
            <exceptionHandlers>
              <add logCategory="Exceptions" eventId="100" severity="Error"
                  title="netTiers.Petshop Exception Handling"
                  formatterType="Microsoft.Practices.EnterpriseLibrary.ExceptionHandling.XmlExceptionFormatter,
                  Microsoft.Practices.EnterpriseLibrary.ExceptionHandling, Version=2.0.0.0, Culture=neutral,
                  PublicKeyToken=null" priority="0"
                  type="Microsoft.Practices.EnterpriseLibrary.ExceptionHandling.Logging.LoggingExceptionHandler,
                  Microsoft.Practices.EnterpriseLibrary.ExceptionHandling.Logging, Version=2.0.0.0,
                  Culture=neutral,
                  PublicKeyToken=null"
                  name="Logging Handler" />
            </exceptionHandlers>

          </add>
        </exceptionTypes>

      </add>
    </exceptionPolicies>
  </exceptionHandling>
```

It's easiest to just point the Enterprise Library Configurator tool to your app/web.config and 
configure your own custom settings.  That way you don't have to mess with the xml yourself.

If there are no exceptions, or you want to continue processing after an exception, the data, your entity or TList<> is returned.

#### Service API Example:

```csharp
    //Create a new Service Workspace object to work with;  
    AccountService accountsService = new AccountsService();
    
    //Create an entity to use in examples;    
    Account accountEntity = new Account();
    accountEntity.AccountName = "MyAccountName";
    accountEntity.CreatedDate = DateTime.Now;

    //GetAll()
    TList<Accounts> accountList = accountsService.GetAll();

    //Find()
    TList<Accounts> accountList = accountsService.Find("IsActive = 1");

    //GetPaged()
    TList<Accounts> accountList = 
    accountsService.GetPaged("IsActive = 1 AND AccountName LIKE 'smi%'");

     //GetByFk()
    TList<Accounts> accountList = accountsService.GetByCustomerId(25);

    //GetIX()
    TList<Accounts> accountList = 
       accountsService.GetByAccountCreatedDate(new DateTime("1/1/2006"));


    //Get()
    Accounts account = accountsService.Get(new AccountsKey(23));

    //Insert()
    accountsService.Insert(accountEntity);
    Response.Write(accountEntity.AccountId); // is now populated

    //Delete()
    bool result = accountsService.Delete(accountEntity);

    //Delete()
    bool result = accountsService.Delete(23);

    //Update()
    accountEntity.AccountName = "MyAccountName 2";
    accountsService.Update(accountEntity);

    //GetByManyToManyl()
    TList<Customers> accountList  = accountsService.GetCustomers_From_AccountsReceivable();

    //GetCustomProcedureName()
    TList<Accounts> accountList = accountsService.GetByAccountMaturationDate();
 

    //DeepLoadByIdl() using PK
    Account account = accountsService.DeepLoadByAccountId(
        id, false, DeepLoadType.IncludeChildren, typeof(Customers), typeof(TList<ChartOfAccounts>));

    //DeepLoadByIdl() using FK
    TList<Account> account = accountsService.DeepLoadByCustomerId(
           id, false, DeepLoadType.IncludeChildren, typeof(Customers), typeof(TList<ChartOfAccounts>));

    //already instatiated objects//DeepLoad
    accountsService.DeepLoad(
        myAccountEntity, false,DeepLoadType.IncludeChildren, typeof(Customers), typeof(TList<ChartOfAccounts>));

    // is now filled
    Response.Write(accountsService.CustomerIdSource.LastName); 

    // is now filled
    Response.Write(accountsService.ChartOfAccountsCollection.Count); 

    //DeepSave
    accountsService.DeepSave(
        myAccountEntity, false, DeepSaveType.IncludeChildren, typeof(Customers), typeof(TList<ChartOfAccounts>));
```

### Workflow Pipeline:
A Service instance serves as a workspace for implementing your types' behavior.  If you were creating a complex Order system, you would have a CreateOrder behavior that would have to do many things.  Let's take this scenario as an example and see how we could leverage the workflow pipeline.

#### Architecture Example:
Take for example a complex b2b and b2c commerce site.  There might be several different 
(((
*check the inventory, 
*validate employee, 
*check employee pricing 
*discover and calculate vendor shipping from 3rd party for a given set of weight of all the products.
)))

#### Processors:
A Processor is considered a logical unit of work and you are responsible for creating the processors or behavior for your application.  Now, it would be overkill if you had to create processors for CRUD as well, so those methods are exposed as part of the API for each service.

[More information on workflow management](http://www.enterpriseintegrationpatterns.com/ProcessManager.html)

[Information about the Processor Command](http://www.dofactory.com/Patterns/PatternCommand.aspx)

[Most Flexible, when using a Strategy for each processor](http://www.dofactory.com/Patterns/PatternStrategy.aspx)

#### Logical Process Flow:
Every Service, is an instance based workspace for managing your application.
ex: 
```csharp
OrdersService ordersService = new OrdersService();
```
In that workspace there is a Pipeline framework for you to add multiple processors to 
conduct your Units of Work.

Every processor is responsible for a single logical business action item(Unit Of Work).

One processor might make several checks to ensure the order is valid.
EX: ValidateInventoryProcessor(Order o)
1. Find if the products in the order are in inventory.
2. Find out which warehouses these items belong to.
3. Calculate a route for supply chain to get these items.
4. Fire off notifications to warehousing, etc.

You would create other processors to ValidateEmployee, Check Employee Processing, 
Get Vendor Shipping Information, Billing, Notifications.

**Example**

```csharp
ordersService.ProcessorList.Add(new InventoryProcessor(o));
ordersService.ProcessorList.Add(new VerifyEmployeeProcessor(o.EmployeeIdSource));
ordersService.ProcessorList.Add(new EmployeeOrderProcessor(o));
ordersService.ProcessorList.Add(new BillingProcessor(o));
ordersService.ProcessorList.Add(new ShippingProcessor(o));
ordersService.ProcessorList.Add(new OrderNotificationProcessor(o));
```

Every processor will return a class that implements IProcessorResult, which there is a GenericProcessorResult 
created one for you.  

Basically, this class is responsible for tracking processor state and aggregates all the 
BrokenRules or that the process has accumulated.  By tracking state here, 
you know where exactly the pipeline failed.  If you do not track state inside the process, the 
Service Pipeline will attempt to do so for you.

```csharp
//Execute Processor List
ServiceResult result = ordersService.Execute();
```

Events will fire before and after any processor execution.  Every processor result will 
be aggregated into the ServiceResult class.  This will let you view all errors that occured, as well as any Exceptions that fired.  If an unhandled exception has 
occured you can stop execution if you set it to AbortOnFailure.

```csharp
if (result.HasErrors)
{
   ShowErrors(result.Error);
   ShowExceptions(result.Exceptions);
}
```

If there are errors, you can tap into the ServiceResult's Error property which is a newline list of all the errors from entity validation. 
I've attached the class diagram in hopes that this would make more sense.  
I'm hoping to finish up a sample app for the community very soon.

For basic CRUD, you could still access it normally, but in most of 
the complex logic, this would lie inside of a processor.

```csharp
ordersService.GetAll();

ordersService.Save(o);
```

#### Processor Example:
An InventoryProcessor sample class.

```csharp
public class InventoryProcessor : ProcessorBase
{
    private Entities.Orders order;
    private GenericProcessorResult genericProcessorResult;
 
    /// <summary>
    /// Inventory Processor
    /// </summary>
    /// <param name="order">Order to process through Inventory</param>
    public InventoryProcessor(Entities.Orders order)
    {
        if (order == null)
            throw new ArgumentNullException("order");
 
        this.order = order;
    }
 
    /// <summary>
    /// Process the IProcessResult
    /// </summary>
    /// <returns></returns>
    public override IProcessorResult Process()
    {
        try
        {
           ///Add  custom validation rules for this processor
            order.AddInventoryRules();

            ProductsService products = new ProductsService();

            //check stock
            foreach (OrderDetails item in order.OrderDetailsCollection)
            {
                item.ProductIDSource = 
                    products.Get(new ProductsKey(item.ProductID));
            }

            order.Validate();

            if (!order.IsValid)
                ProcessResult.AddBrokenRulesList(typeof(Entities.Orders),order.BrokenRulesList);
        }
        catch(Exception exc)
        {
            if (DomainUtil.HandleException(exc, "NoneExceptionPolicy"))
                throw;
        }

        return ProcessResult;
    }
 
    /// <summary>
    /// ProcessResult of this current process to check Inventory on the Order
    /// </summary>
    public override IProcessorResult ProcessResult
    {
        get
        {
            if (genericProcessorResult == null)
            {
                genericProcessorResult = new GenericProcessorResult();
            }
            return genericProcessorResult;
        }
    }
}
```

#### Custom Business Rule:
**Orders.cs**

```csharp
    /// <summary>
    /// Add Extra Custom Validation Rules
    /// </summary>
    public void AddInventoryRules()
    {
        ValidationRules.AddRule(InventoryRuleCheck, 
            new ValidationRuleArgs("UnitsInStock"));
    }

    /// <summary>
    /// Check Inventory
    /// </summary>
    /// <param name="target"></param>
    /// <param name="e"></param>
    /// <returns></returns>
    public bool InventoryRuleCheck(object target, ValidationRuleArgs e)
    {
        foreach(OrderDetails detail in OrderDetailsCollection)
        {
            if (detail.ProductIDSource == null)
                continue;

            if (detail.ProductIDSource.UnitsInStock < detail.Quantity)
            {
                e.Description = 
                    string.Format("{0} - we do not have that much stock for this.",
                    detail.ProductIDSource.ProductName);
                return false;
            }
        }
        return true;
    }
```

**Program.cs**

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Northwind.Data;
using Northwind.Entities;
using Northwind.Entities.Validation;
using Northwind.Services;
using Northwind.Services.Processors.Orders;

namespace NorthwindWebConsole
{
  class Program
  {
    static void Main(string[] args)
    {
        ///Create an Orders Workspace 
        OrdersService service = new OrdersService();
 
        ///Create a simulated Order
        Orders o = new Orders();
        ProductsService products = new ProductsService();
        TList<Products> plist = products.GetAll(); 

         ///Create a fake order to test our validation.
        for(int i=0;i<10;i++)
        {
            OrderDetails detail = new OrderDetails();
            detail.ProductID = plist[i].ProductID;
            detail.ProductIDSource = plist[i];
 
            ///Should trigger an invalid quantity on final loops 
            detail.Quantity = Convert.ToInt16(i * i);
            o.OrderDetailsCollection.Add(detail);
        }
 
        ///For this business process, we want to verify Inventory 
        service.ProcessorList.Add(new InventoryProcessor(o));
        
        ///An object holding the results of the pipeline request.
        ServiceResult result = service.Execute();

        if (result.HasErrors)
            Console.WriteLine(result.Error);

         Console.ReadLine();
     }
  }
}
```