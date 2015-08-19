Displaying related data in a Windows GridView is similar to ASP.Net, but because of the way the Windows DataGridView works our approach is slightly different.{BR}
Just like with the ASP.Net Gridview we have some choices on how we approach the display of the related data in our DataGridView. There are 2 techniques for this. We can use a stored procedure and specifically call the columns we need or we can use the deepload method of our entity.{BR}
(Don't forget to add your references as well as the apropriate config files to your windows application.){BR}

## 1. Custom Stored Procedure
NetTiers allows you to write custom stored procedures which are translated into methods that return a standard DataSet. The stored procedure must be named _Table_Method (Substituting Table with the name of the table where you want to method to appear). In our example we are going to create a stored procedure with our related data for the Northwinds Orders table. Our stored procedure looks like the following:

```sql
CREATE PROCEDURE [dbo].[_Orders_OrderListJoined] 

AS

SELECT{BR} 
Orders.[OrderID],{BR} 
Orders.[CustomerID],{BR} 
Customers.CompanyName,{BR}
Customers.ContactName,{BR}
Orders.[EmployeeID],{BR} 
Orders.[OrderDate],{BR} 
Orders.[RequiredDate],{BR} 
Orders.[ShippedDate],{BR} 
Orders.[ShipVia],{BR} 
Orders.[Freight],{BR} 
Orders.[ShipName],{BR} 
Orders.[ShipAddress],{BR} 
Orders.[ShipCity],{BR} 
Orders.[ShipRegion],{BR} 
Orders.[ShipPostalCode],{BR} 
Orders.[ShipCountry]{BR} 
FROM [dbo].[Orders]{BR}
LEFT OUTER JOIN Customers on [dbo].[Orders].CustomerID = Customers.CustomerID{BR}

GO
```

Notice the name of our stored procedure "_Orders_OrderListJoined", this will create a method under our "OrdersProvider" which we can access by using "DataRepository.OrdersProvider.OrderListJoined()".{BR}
Be sure that when you create the procedure that there are no spaces in front of the procedure and that the word "AS" is on its own line. 

If you get the error "Custom sp_TABLE_METHOD is not in the expected format." it is likely due to the way the stored procedure is formatted. SQL server may allow it, but NetTiers is a bit more particular.{BR}
To create the DataRepository.OrdersProvider.OrderListJoined() method regrnerate your code again. This method, like all custom methods, will return a DataSet which can be assigned to a GridView in the normal way.{BR}
Next drag a DataGridView to the form:

```csharp
// 
// dataGridView1 from the designer file (generated when you drag the GridView to the form)
// 
this.dataGridView1.ColumnHeadersHeightSizeMode = System.Windows.Forms.DataGridViewColumnHeadersHeightSizeMode.AutoSize;
this.dataGridView1.Location = new System.Drawing.Point(23, 27);
this.dataGridView1.Name = "dataGridView1";
this.dataGridView1.Size = new System.Drawing.Size(611, 294);
this.dataGridView1.TabIndex = 0;
```

Right-click and view the code of your form and add your "using" statements:

```csharp
using NetTiersDoc.Data;
using NetTiersDoc.Entities;
```

Next create a method for binding your DataGridView:

```csharp
private void BindDataGridView()
{
    //Create the Dataset from the custom method
    DataSet dsOrderList = DataRepository.OrdersProvider.OrderListJoined();

    //Assign the dataset to the gridview
    dataGridView1.DataSource = dsOrderList.Tables[0];
    
}
```

Call your method during form load and it wil fill your grid:

```csharp
protected void Page_Load(object sender, EventArgs e)
private void DataGridCustomStoredProcedure_Load(object sender, EventArgs e)
{
    BindDataGridView();
}
```

![DatagridView populated by our custom stored procedure](https://raw.githubusercontent.com/wiki/netTiers/netTiers/images/WinFormJoinedList1.jpg)

## 2. Adding a property to your base class
This method is not nescessarily easier than using a custom stored procedure, but it might be more repeatable. Every entity generated in NetTeirs has a base class file which is only generated once. Using our Northwinds example, our "Orders" entity has 3 files: Orders.cs, IOrders.cs and OrdersBase.generated.cs. The later 2 of the 3 files are rewritten every time you generate code. The first one "Orders.cs" is only written the first time code is generated. We will be using this file to add in some custom code, in this case a property to hold our related record data.

We open the Orders.cs file and add a using statement for System.ComponentModel at the top

```csharp
using System.ComponentModel;
```

This allows us to use the attributes that mark this property as "Bindable". Next we add our property

```csharp
[DescriptionAttribute(""), System.ComponentModel.Bindable(System.ComponentModel.BindableSupport.Yes)]
[DataObjectField(false, false, false)]
public string ContactName
{
    get
    {
        if (this.CustomerIdSource != null)
        {
            return this.CustomerIdSource.ContactName;
        }
        else
        {
            return string.Empty;
        }
    }
}
```

Repeat this for any related data columns that you want to include.

Once you've added the properties to the class drag a dataGridView to the form and bind it to your "Orders" object as usual.

First we add our using statements for NetTiers
```csharp
using NetTiersDoc.Data;
using NetTiersDoc.Entities;
```

Next we add our binding method calling the deepload function to get the related data:

```csharp
private void BindDataGridView()
{
    //get the Orders
    TList<Orders> orderList = DataRepository.OrdersProvider.GetAll();

    //Deepload our order list
    DataRepository.OrdersProvider.DeepLoad(orderList,true,DeepLoadType.IncludeChildren,typeof(Customers));

    //Bind the order list to the datagridview
    dataGridView1.DataSource = orderList;
}
```

The last parameter of the Deepload method `typeof(Customers)` is simply the list of entities you want to explicity deepload. To add more just seperate the list with commas. Don't forget that if your adding a related collection that you'll need to use the collection type like: `typeof(TList<Customers>)` There is also a DeepLoadType.ExcludeChildren for times when it might be easier just to exclude the one or two entitites you don't want to deepload.

Now add the BindDataGridView method to your form load code
```csharp
private void DataGridAddedProperty_Load(object sender, EventArgs e)
{
    BindDataGridView();
}
```

You'll see your grid loaded and displaying the related data columns.

![DatagridView populated with Deepload and additional properties](https://raw.githubusercontent.com/wiki/netTiers/netTiers/images/WinFormJoinedList2.jpg)