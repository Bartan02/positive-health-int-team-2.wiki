# API gateway microservice

/auth - proxy to Authentication microservice

/activities - proxy to Activities microservice

GET /test - simple test path

>   REQ: ---
>
>   RES: BODY:: "Api gateway works!"

# Authentication microservice

POST /register
> REQ: BODY: { email, username, password}
>
> RES: BODY: { token, redirect: "/logintest"}

POST /login
> REQ: BODY: { email, username, password}
>
> RES: BODY: { token, redirect: "/logintest", user;id: user.id}

POST /logout
> REQ: HEADER: Authorization
>
> RES: BODY: { message: "Logout successful", redirect: "/"}

GET /logintest
> REQ: HEADER: Authorization
>
> RES: BODY: {message: 'Profile accessed successfully',  redirect: '/logintest'}

GET /test
> REQ : ---
>
> RES: BODY: It works


# Activities microservice
> POST /activity/start/ 
>
> POST /activity/stop/
>
> POST /activity/update-location/
