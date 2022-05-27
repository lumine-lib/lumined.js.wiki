# Get Started!!
Wellcome To Lumine.js, Packages Easy To Access Messaging Platform API

--------------------
Platform ```DISCORD```

## How To Login

We Provide Two Ways To Login
> ### **1. Login By Entering Token On Client**
> ```js
> const { Client } = require('lumine.js')
> const client = new Client({
>    intents:[],
>    token:"YOUR BOT TOKEN"
> })
> 
> client.login()
> ```
> ### **2. Login By Entering Token In The Login Method**
> ```js
> const { Client } = require('lumine.js')
> const client = new Client({
>    intents:[]
> })
> 
> client.login("YOUR BOT TOKEN")
> ```