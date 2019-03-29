### Step 1
Create an **AccountController**

First, create a very basic Model class for `Credentials` properties such as Username (Email) and Password. 
````
public class Credentials
{
   public string Email { get; set; }
   public string Password { get; set; }
}
````
Typically, authentication is usually done with token or cookies. Cookies are the more traditional method and can be slightly more complex. Tokens, on the other hand, is the more modern authentication and we will be using that, specifically JSON web tokens or JWT for short. So, we will need to create and then return a JSON web token. When user Register an account the Identity framework Core will then create an account for us. If everything goes fine with Identity framework we will then generate that token and send it back to our front-end app or client app. Then our client web app will be programmed to store that token in the browser, specifically the browser local storage. When we send a secure request such adding a new form data or updating an existing data that the particular user owns we should pass this token through request authorization header. Our backend will then decode that authorization header data and inside it might be the user id and some other information. From that, the server app  can then double-check this is the user that should be making this request and they are validated and authorized.

Next we need to setup the Identity framework, so open the startup.cs and inside of ConfigureServices method add a new DBContext for user,


then create a Register action method with [HttpPost] attribute in the AccountController.
