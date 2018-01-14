### Create AppDbContext Class

````
public class AppDbContext : DbContext
{
     public AppDbContext(DbContextOptions options) : base(options)
     {
        
     }
     public DbSet<Customer> Customers { get; set; }   // Create a DbSet of Customer entity
}
````

### Add DbContext service into Service Configuration of Startup.cs

````
    public void ConfigureServices(IServiceCollection services)
    {
       services.AddDbContext<AppDbContext>(options => 
                                           options.UseInMemoryDatabase("MyLocalDB"));
       services.AddMvc();
    }
````

### To Connect SQL Server

````
services.AddDbContext<MovieContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("MovieContext")));
````
The ASP.NET Core Configuration system reads the **ConnectionString**. For local development, it gets the connection string from the **`appsettings.json`** file:
````
"ConnectionStrings": {
  "MovieContext": "Server=(localdb)\\mssqllocaldb;Database=Movie-1;Trusted_Connection=True;MultipleActiveResultSets=true"
}
````