### Uno - Step 3

Our implementation here will fall into two broad categories - defining the configurable connection and table/index checking code that we can run at startup, and configuring ASP.NET Core's DI container to wire it all up.  Before we get to that, though, we need to add a few packages to `project.json` (under `dependencies`) for this step.

    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.Extensions.Options.ConfigurationExtensions": "1.0.0",
    "RethinkDb.Driver": "2.3.15"

#### Configurable Connection / Tables and Indexes

Many of the new APIs that are provided within .NET Core are implemented as extension methods on existing objects.  As the RethinkDB driver provides an `IConnection` object that we'll need, we'll write our extension methods on it.  Before we can use it, though, we need to be able to construct an instance of it.  To support our configuration options, we will make a POCO called `DataConfig`, under a new `Data` directory in our project, and also give it an instance method to create the connection with the current values.

    namespace Uno.Data
    {
        using RethinkDb.Driver;
        using RethinkDb.Driver.Net;
        
        public class DataConfig
        {
            public string Hostname { get; set; }
            
            public int Port { get; set; }
            
            public string AuthKey { get; set; }
            
            public int Timeout { get; set; }
            
            public string Database { get; set; }
            
            public IConnection CreateConnection()
            {
                var conn = RethinkDB.R.Connection();
                
                if (null != Hostname) { conn = conn.Hostname(Hostname); }
                if (0 != Port) { conn = conn.Port(Port); }
                if (null != AuthKey) { conn = conn.AuthKey(AuthKey); }
                if (null != Database) { conn = conn.Db(Database); }
                if (0 != Timeout) { conn = conn.Timeout(Timeout); }
                
                return conn.Connect();
            }
        }
    }

A few notes here:
- The connection builder uses a fluent interface.  We just as well could have chained all of these together, using defaults where we had no data, like so:

    RethinkDB.R.Connection()
        .Hostname(null == Hostname ? RethinkDBConstants.DefaultHostname : Hostname)
        .Port(0 == Port ? RethinkDBConstants.DefaultPort : Port)
        ...etc...
        .Connect();

We could then actual define this as a fat-arrow (`=>`) function and omit the return.  If C# were our final destination, that's a fine implementation; of course, it's not, and I've structured it this way to illustrate that we really only have to call the configuration methods that we've defined in our JSON file.
- We are mutating the `conn` variable with the result of each builder call.  Do we need to do this?  I have no idea; if the C# driver is (under the hood) mutating itself, we don't; if it's returning a new version of the builder with a change made (the F#/immutable way of doing things), we do.  I certainly could find out, but it's an implementation detail we don't need to know.  It's not wrong to do it this way, and in future implementations, we will be accomplishing the same thing without using mutation - at least in our code.

_TODO: stopped here_