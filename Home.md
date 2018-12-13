## What is NovusConsulting.Processor?

**NovusConsulting.Processor** is a C# .NET Framework class library. It is a data processing library.
It contains the following types:

* **NovusConsulting.Processor.V1**
  * NovusConsulting.Processor.V1.ProcessorDataTable
  * NovusConsulting.Processor.V1.Processor
  * NovusConsulting.Processor.V1.ProcessRequestModel
  * NovusConsulting.Processor.V1.ProcessResponseModel

## Where can I get NovusConsulting.Processor?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Processor/

## How do I use NovusConsulting.Processor?
```cs
using NovusConsulting.Processor.V1;
using System;

namespace Test.Processor
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                //Processing a database using Microsoft SQL Server Analysis Services
                using (var processor = new NovusConsulting.Processor.V1.Processor())
                {
                    var model = new ProcessRequestModel();
                    model.Type = "process";
                    model.Url = "http://localhost/olap/msmdpump.dll";
                    model.Database = "MyDatabase";
                    var responseModel = processor.Process(model);
                    if (!responseModel.Success) { throw new Exception(responseModel.Message); }
                }
                //Executing XMLA script using Microsoft SQL Server Analysis Services
                using (var processor = new NovusConsulting.Processor.V1.Processor())
                {
                    var model = new ProcessRequestModel();
                    model.Type = "execute";
                    model.Url = "http://localhost/olap/msmdpump.dll";
                    model.Query = System.IO.File.ReadAllText(@"C:\script.xmla");
                    var responseModel = processor.Process(model);
                    if (!responseModel.Success) { throw new Exception(responseModel.Message); }
                }
                //Dropping a database using Microsoft SQL Server Analysis Services
                using (var processor = new NovusConsulting.Processor.V1.Processor())
                {
                    var model = new ProcessRequestModel();
                    model.Type = "drop";
                    model.Url = "http://localhost/olap/msmdpump.dll";
                    model.Database = "MyDatabase";
                    var responseModel = processor.Process(model);
                    if (!responseModel.Success) { throw new Exception(responseModel.Message); }
                }
                //Executing MDX query using Microsoft SQL Server Analysis Services
                using (var processor = new NovusConsulting.Processor.V1.Processor())
                {
                    var model = new ProcessRequestModel();
                    model.Type = "microsoftsqlserveranalysisservices";
                    model.ConnectionString = "Data Source=localhost;Initial Catalog=MyDatabase;";
                    model.Query = "SELECT {[Measures].[Sales Amount], [Measures].[Tax Amount] } ON COLUMNS...";
                    var responseModel = processor.Process(model);
                    if (!responseModel.Success) { throw new Exception(responseModel.Message); }
                }
                //Executing SQL query using Microsoft Access
                using (var processor = new NovusConsulting.Processor.V1.Processor())
                {
                    var model = new ProcessRequestModel();
                    model.Type = "microsoftaccess";
                    model.ConnectionString = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source=C:\\data.accdb;";
                    model.Query = "SELECT * FROM [Table]";
                    var responseModel = processor.Process(model);
                    if (!responseModel.Success) { throw new Exception(responseModel.Message); }
                }
                Console.WriteLine("Finished.");
                Console.ReadLine();
            }
            catch (Exception exception)
            {
                var message = string.Format("{0}: {1}", exception.Message, exception.StackTrace);
                Console.WriteLine(message);
                Console.ReadLine();
            }
        }
    }
}
```