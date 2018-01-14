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