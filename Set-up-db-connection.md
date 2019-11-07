## Retrieve connection settings from appsettings.json

This documents how to setup `appsettings.dbConnectionString.json` which houses the database connection string. This string is read by the server to connect to database. This file is added on to `.gitignore` file, meaning it won't be pushed to GitHub and only lives on your computer.

Click on the image to enlarge it.

----

### 1. Add new item to the `1. SOVA` project:

<img src="https://user-images.githubusercontent.com/9460504/68413466-95e4b900-018e-11ea-88f3-cfd161becf8f.png" width=500px>

### 2. Add app settings JSON file and name it: `appsettings.dbConnectionString.json`. Make sure the spelling is correct.
<img src="https://user-images.githubusercontent.com/9460504/68413579-cd536580-018e-11ea-8f37-9be8e9b272a3.png" width=500px>

### 3. Add the connection string and update the password on the string.
```json
{
  "StackOverflow": {
    "ConnectionString": "host=localhost;db=stackoverflow;uid=postgres;pwd="
  }
}
```
<img src="https://user-images.githubusercontent.com/9460504/68413677-f8d65000-018e-11ea-9b43-b3d2037fab2f.png" width=500px>

----

### 4. Does it work?

To test, start the server and update the browser URL to hit the endpoint `/api/questions`

<img src="https://user-images.githubusercontent.com/9460504/68414061-c547f580-018f-11ea-82c3-cf7d97882a6d.png" width=500px>
