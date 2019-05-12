First, create a very basic Model class for `Credentials` properties such as Username (Email) and Password. 
````
public class Credentials
{
   public string Email { get; set; }
   public string Password { get; set; }
}
````
Typically, authentication is usually done with token or cookies. Cookies are the more traditional method and can be slightly more complex. Tokens, on the other hand, is the more modern authentication and we will be using that, specifically **JSON web tokens** or **JWT** for short. So, we will need to create and then return a JSON web token. When user Register an account the _Identity framework Core_ will then create an account for us. If everything goes fine with Identity framework we will then generate that token and send it back to our front-end app or client app. Then our client web app will be programmed to store that token in the browser, specifically the browser local storage. When we send a secure request such adding a new form data or updating an existing data that the particular user owns we should pass this token through request **authorization header**. Our backend will then decode that authorization header data and inside it might be the user id and some other information. From that, the server app can then double-check this is the user that should be making this request and they are validated and authorized.

Next, we need to set up the Identity framework, so open the `startup.cs` and inside of `ConfigureServices` method add a new `DBContext` for user, before that we need to create a `UserDbContext` class.
````
public class UserDbContext : IdentityDbContext<IdentityUser>
{
   public UserDbContext(DbContextOptions<UserDbContext> options) : base(options)
   {
   }
}
````
then add the Identity and specify the UserDbContext in `ConfigureServices` method
````
services.AddDbContext<UserDbContext>(opt => opt.UseInMemoryDatabase("user");
services.AddIdentity<IdentityUser, IdentityRole>().AddEntityFrameworkStores<UserDbContext>();
````
Now, create an `AccountController` class to manage the user accounts such as User Registration and User Login.
````
public class AccountController : Controller
{
  readonly UserManager<IdentityUser> userManager;
  readonly SignInManager<IdentityUser> signInManager;
  public AccountController(UserManager<IdentityUser> userManager, SignInManager<IdentityUser> signInManager)
  {
     this.userManager = userManager;
     this.signInManager = signInManager;
  }
  
  public async Task<IActionResult> Register([FromBody] Credentials credentials)
  {
     var user = new IdentityUser { UserName = credentials.Email, Email = credentials.Email };
     var result = await userManager.CreateAsync(user, credentials.Password);
     if(!result.succeeded)
       return BadRequest(result.Errors);

     await signInManager.SignInAsync(user, isPersistent: false);
     var signingKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("this is the secret phrase"));
     var signingCredentials = new SigningCredentials(signingKey, SecurityAlgorithms.HmacSha256);     
     var jwt = JwtSecurityToken(signingCredentials: signingCredentials);
     return Ok(new JwtSecurityTokenHandler().WriteToken(jwt));
  }
}
````
Now we are ready with User Register Action method, if user registeration success the **SignInManager** Sign in the user with the credentials that passed and generate the Authentication Token that returns to the client.

Once the client sent the Register request, the Register action method returns the response with token value. Then the client should store the token value in local storage with a key name. 

Now retrieve the token value from the local storage and attach the authorization token with each request's authorization header. So, we're sending an authorization header with the authorization token to our backend. Now modify our backend to make use of that token to identify and authorize the user. For that, we have to do a bit setup in the Startup.cs to get the authorization token from the authorization header and then eventually decode it so we can get the user from it. So, add below code in the ConfigureServices method in Startup.cs
````
var signingKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("this is the secret phrase"));
services.AddAuthentication( options => 
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer( cfg =>
{
    cfg.RequireHttpsMetadata = false;
    cfg.SaveToken = true;
    cfg.TokenValidationParameters = new TokenValidationParameters()
    {
        IssuerSigningKey = signingKey,
        ValidateAudience = false,
        ValidateIssuer = false,  // this needs to be set true in production 
        ValidateLifetime = false, // this needs to be set true in production because both are important security feature
        ValidateIssuerSigninKey = true
    }
});
````
Now we have configured all the necessary setups for reading, decode and validate the authorization token. Now you can put the [Authorize] annotation on top of the controller action methods to do the authorization. And the final step that we need to do in our Startup.cs file's Configure function add the code,
````
app.useAuthentication();
````
To create a Login action method, use the same signInManager and userManager objects and the token creation process as same as in the Register action method. 

