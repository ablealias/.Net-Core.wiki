![](https://github.com/ablealias/.Net-Core/blob/master/dotnetcode_building_blocks.PNG?raw=true)

ASP.NET Core has been engineered with _**dependency injection**_ and a _**modular HTTP middleware pipeline**_ to facilitate the application service. Together these changes affect the way that ASP.NET Core applications are structured and initialized.
![](https://github.com/ablealias/.Net-Core/blob/master/dotnet_core.jpg?raw=true)

ASP.NET Core applications are a .NET Core Console application that calls into _ASP.NET specific libraries_. This is a fundamental change in how ASP.NET Core applications are developed. Instead of the application being hosted by IIS, all of the ASP.NET hosting libraries are executed from within _**Program.cs**_. This means that a single .NET tool chain can be used for both .NET Core Console applications and ASP.NET Core applications. The benefit of the new architecture allows for more control over initialization and the hosting environment.
````
public class Program
    {
        public static void Main(string[] args)
        {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseIISIntegration()
                .UseStartup<Startup>() // Invokes Configure & ConfigureServices on Startup
                .Build();
    
            host.Run();
        }
    }
````

The **Main** method is responsible for initializing the web host, invoking startup and running the app. Additional settings and hosting functionality can be configured and added to the _**WebHostBuilder**_. The host will invoke the _**Configure**_ and _**ConfigService**_ methods on the application's _**Startup**_ class. 

### Startup class
ASP.NET Core provides complete control over the application's life cycle. The Startup class is called by the Main method of the application, this is where configuration takes place and services for the application are specified.

When the _**Startup**_ class is initialized, the _**application's settings**_ are fetched from appsettings by the _**ConfigurationBuilder**_. After the settings are read, the _**ConfigurationServices**_ method is invoked allowing services to be resolved from the dependency injection container and created before the configuration take place.

Next the _**Configure**_ method is invoked. Here application settings are applied and middleware components are registered in the application pipeline.

### ConfigureService Method
The _**ConfigureService**_ method is where services are added to the application's service container. ASP.NET Core uses a dependency injection container to resolve the application dependencies. Middleware, frameworks, authentication services and more can be added to the services container. 
````
public void ConfigureServices(IServiceCollection services)
{
    // Add framework services.
    services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
    
    services.AddIdentity<ApplicationUser, IdentityRole>()
        .AddEntityFrameworkStores<ApplicationDbContext>()
        .AddDefaultTokenProviders();
    
    services.AddMvc();
    
    // Add application services.
    services.AddTransient<IEmailSender, AuthMessageSender>();
    services.AddTransient<ISmsSender, AuthMessageSender>();
}
````
### Configure method
In the request pipeline, middleware components are initialized. The _**Configure**_ method is used to specify how the ASP.NET application will respond to individual HTTP requests in the form of middleware.

Middleware in ASP.NET Core is built from _extension methods_ on _**IApplicationBuilder**_ and give developers direct access to HTTP requests. Typical _**Use**_  middleware will handle requests and responses and pass the request on to the next component in the pipeline for further action. In addition, _**Run**_ and _**Map**_ middleware delegates are used for less common scenarios - these delegates will terminate or branch the request pipeline. Additional services like _**IHostingEnvironment**_ and _**ILoggerFactory**_ may also be configured, these services are initialized in the ConfigureServices method. Each _**Use extension method**_ adds a middleware to the request pipeline. 
````
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
    
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }
    
    app.UseStaticFiles();
    
    app.UseIdentity();    
    
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}
````