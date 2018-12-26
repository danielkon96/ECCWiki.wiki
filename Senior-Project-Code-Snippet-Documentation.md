In this wiki, I will be posting code snippets that will give my senior project members a foundation to start from. I will not be using or discussing any design patterns such as the famous MVVM. However, these design patterns may or may not be integrated into this wiki at a later time.

To my team members. Please don't hesitate to ask questions or add your own code examples to this document.
***

# Backend

### Send emails using SMTP through Google.
To send an email to a user, we need to build a method that uses Google's SMTP servers. You will be required to have a Google account setup for SMTP emails. This can be done with a quick Google search.

This code will need to be placed in a try-catch statement to take care of any exception errors that may arise.
```csharp
//Set the from and to email addresses.
var fromEmail = new MailAddress("support_email@googledomain.com", "Display Name");
var toEmail = new MailAddress("to_email@anydomain.com");

//Set the mail message.
MailMessage mail = new MailMessage(fromEmail, toEmail);

//Create a new SMTP client with these settings for Google. 
//Take note of the Credentials variable as we will need to put our support email address there.
SmtpClient client = new SmtpClient
{
	Port = 587,
	EnableSsl = true,
	DeliveryMethod = SmtpDeliveryMethod.Network,
	Host = "smtp.gmail.com",
	UseDefaultCredentials = false,
	Credentials = new NetworkCredential("support_email@googledomain.com", "***PASSWORD***"),
	Timeout = 20000
};

//Here we set the email subject and the message in the body.
mail.Subject = "Reset Password";
mail.Body = "Hello! Here is a link to change your password..."

//Send the mail message to the desired user using the SMTP client.
client.Send(mail);
```

***

### Create an HTTP GET method in ASP.NET using ASP.NET Controllers
This is an abstract example of how to write an HTTP GET method.
```csharp
//This method can only be accessed by using a GET Request: await httpClient.GetAsync(linkAddress);
//Link to access: www.ourapiserver.com/api/HTTP_GET_Example?parameter1=somethingcool

[HttpGet] 				//Set the HTTP request type
Route("api/HTTP_GET_Example")] 		//Set the route to access this call
public string GETExample()
{
	//This variable will now hold a string containing "somethingcool" because of the parameter we passed in using the link above.
	var parameter1 = HttpContext.Current.Request.QueryString["parameter1"];

	//"somethingcool" will be returned as a string from this api.
	return parameter1;

	//*Real Use Case: Get some data from a database and return that data...
}
```

***

### Create an HTTP POST method in ASP.NET using ASP.NET Controllers
This is an abstract example of how to write an HTTP POST method.
```csharp
//This method can only be accessed by using a POST Request: await httpClient.PostAsync(linkAddress, null);
//Link to access: www.ourapiserver.com/api/HTTP_POST_Example?parameter1=somethingcool

[HttpPost] 				//Set the HTTP request type
Route("api/HTTP_POST_Example")] 	//Set the route to access this call
public string GETExample()
{
	//This variable will now hold a string containing "somethingcool" because of the parameter we passed in using the link above.
	var parameter1 = HttpContext.Current.Request.QueryString["parameter1"];
	
	//"somethingcool" will be returned as a string from this api.
	return parameter1;

	//*Real Use Case: Do an insertion or update to a database...
}
```

***

### Insert into a database using LINQ to SQL
How to insert a new user into a users table using LINQ to SQL
```csharp
//A dbContext is created in our ASP.NET project. This can be researched as I'm too lazy to document it.
DBNameDataContext dbContext = new DBNameDataContext(sqlConnStr);

//Create a new user object which matches the table schema in the DB.
User new_user = new User
{
	Email = "newEmail@domian.com",
	Password = "newHashedPassword",
	Position = "Salesman or Saleswoman"
};
dbContext.UserTable.InsertOnSubmit(new_user);	 //Prepare to insert this new object here.
dbContext.SubmitChanges(); 			 //Submit all changes which will trigger a insertion for a new user.
```

***

### Retrieve data from a database using LINQ to SQL
How to get an email address from a user table using LINQ to SQL
```csharp
//A dbContext is created in our ASP.NET project. This can be researched as I'm too lazy to document it.
DBNameDataContext dbContext = new DBNameDataContext(sqlConnStr);

var userEmail = "random_email@domain.com"

//Write our LINQ query here
var query =
	from login in dbContext.UserTable
	where login.Email == userEmail
	select login;

//If the email is wrong or doesn't exist, we will have a count of 0 or less.
if (query.Count() > 0)
{
	query.First().Password; 	//Select the first row in the query, and select the password of that row.
}
```

# Fontend

### Create a login page UI using XAML and C#
When we create a page, we get a XAML page with a C# class that Visual Studio automatically links together.
Here is the XAML portion.

```xaml
<ContentPage.Content>
	<StackLayout VerticalOptions="Start" Padding="20, 70, 20, 0">
		<Label x:Name="username" Text="Username" FontAttributes="Bold" />
		<Entry x:Name="usernameEntry"
			Keyboard="Email"
			HorizontalOptions="FillAndExpand"
			Placeholder="Username" />
		<Label Text="Password" FontAttributes="Bold" />
		<Entry x:Name="passwordEntry"
			Keyboard="Text"
			HorizontalOptions="FillAndExpand"
			IsPassword="True"
			Placeholder="Password"
			Completed="PasswordEntry_Completed" />
		<Button Text="Login" 
			Clicked="OnLoginButton_Clicked" /> <!-- This button is linked to the C# code right here -->
	</StackLayout>
</ContentPage.Content>
```

Here is the C# portion.

```csharp
//When we click the login button, this method fires.
private async void OnLoginButton_Clicked(object sender, EventArgs e)
{
	//Grab the username and password from the XAML page through x:Names
	var username = usernameEntry.Text;
	var password = passwordEntry.Text;

	//Validation checks. Make sure the user has entered a username and password.
	if (username == null || password == null)
	{
		await DisplayAlert("", "Please enter a username and password.", "Ok");
		return;
	}
	//If the user is not connected to the internet, through an error.
	else if (!CrossConnectivity.Current.IsConnected)
	{
		await DisplayAlert("", "No internet connection found!", "Ok");
		return;
	}

	//Secure our password by using SHA512Hash. This method is custom made and I'll post it below.
	var securePassword = SHA512Hash(password);

	//When the button is pressed, we load a new job and show a custom loading dialog.
	var loading = UserDialogs.Instance.Loading("Logging In");
	await Task.Run(() => loading.Show() );

	//loginMethod code is also posted below.
	string loginResult = await LoginMethod(username, securePassword);

	//If our login was successful, change our applications MainPage to something else.
	if (loginResult.Equals("true"))
	{
		Xamarin.Forms.Application.Current.MainPage = new SelectionPage();
		App.HideCustomLoadingDialog(loading);
	}
	else
	{
		App.HideCustomLoadingDialog(loading);
		await DisplayAlert("", "Login Failed. Invalid username or password.", "Ok");
		return;
	}
}
```

Sha512 Hash Code:

```csharp
/// <summary>
///     Source: https://stackoverflow.com/a/22050933
/// </summary>
public static string SHA512Hash(string text)
{
        SHA512 alg = SHA512.Create();
        byte[] result = alg.ComputeHash(Encoding.UTF8.GetBytes(text));
        return Convert.ToBase64String(result);
}
```

LoginCode method:

```csharp
public async Task<string> Login(string username, string password)
try
{
	//Set our query string parameters.
	string queryString = "username=" + username + "&";
	queryString += "password=" + HttpUtility.UrlEncode(password);

	//Create the HttpClient that we are going to use.
	HttpClient httpClient = new HttpClient();
	httpClient.Timeout = TimeSpan.FromSeconds(900); //Set connection timeout to 15 Minutes.

	//Setup and send a GET request to our API on the server.
	var baseAddress = http://ourapi.com:portnumber/api/Login?" + queryString;
	var httpResponseMessage = await httpClient.GetAsync(baseAddress);

	//Get the response and return that response.
	var responseStr = await httpResponseMessage.Content.ReadAsStringAsync();
	return responseStr.Substring(1, responseStr.Length - 2); //Returns true on success! I take a substring so that we don't get a string with "" in it.
}
catch (Exception ex)
{
	return "ERROR";
}
```

Here is what the page looks like on Android:

![](http://i68.tinypic.com/10crjmu.png)

