To enable **CORS** in .NET Core, we need to add a new service **`AddCors`** in `ConfigureService` function of _Startup class_ presented in _Startup.cs_

````
services.AddCors(options => options.AddPolicy("Cors", builder =>
                       {
                           builder
                           .AllowAnyOrigin()
                           .AllowAnyMethod()
                           .AllowAnyHeader();
                       }));
````

We could enable our policy per controller with a decorator or we can enable it globally in our **_Configure function_** by calling **`app.UseCors`** and passing the policy name of our **Cors**.

`app.UseCors("Cors");`