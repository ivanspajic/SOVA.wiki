## Retrieve connection settings from appsettings.json

This documents how to setup `appsettings.dbConnectionString.json` which houses the database connection string. This string is read by the server to connect to database. This file is added on to `.gitignore` file, meaning it won't be pushed to GitHub and only lives on your computer.

Click to enlarge images.

----

#### 1. Add new item to the `1. SOVA` project:

[![image](https://user-images.githubusercontent.com/9460504/68415369-84051500-0192-11ea-9bae-aee82ff3bc57.png)](https://user-images.githubusercontent.com/9460504/68415369-84051500-0192-11ea-9bae-aee82ff3bc57.png)

#### 2. Add app settings JSON file and name it: `appsettings.dbConnectionString.json`. Make sure the spelling is correct.
[![image](https://user-images.githubusercontent.com/9460504/68415341-6d5ebe00-0192-11ea-8f04-965dc4b1b8ba.png)](https://user-images.githubusercontent.com/9460504/68415341-6d5ebe00-0192-11ea-8f04-965dc4b1b8ba.png)

#### 3. Add the connection string and update the password on the string.
```json
{
  "StackOverflow": {
    "ConnectionString": "host=localhost;db=stackoverflow;uid=postgres;pwd="
  }
}
```
[![image](https://user-images.githubusercontent.com/9460504/68415305-5750fd80-0192-11ea-9b59-ce6f910e1118.png)](https://user-images.githubusercontent.com/9460504/68415305-5750fd80-0192-11ea-9b59-ce6f910e1118.png)
----

#### 4. Does it work?

To test, start the server and update the browser URL to hit the endpoint `/api/questions`

[![image](https://user-images.githubusercontent.com/9460504/68415102-e14c9680-0191-11ea-81e9-425e4efb80a1.png)](https://user-images.githubusercontent.com/9460504/68415102-e14c9680-0191-11ea-81e9-425e4efb80a1.png)

