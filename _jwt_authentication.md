

#
* [Go Back](https://github.com/mdshahadothosen2001/Project-List/wiki)
## jwt_authentication

**FUNCTION**
>+ make custom user model
>+ make api for token
>+ use jwt authentication system
>+ make home view with permission
>+ authorization can by bearer token
>+ send otp to email
>+ set otp validation time
>+ token save in user request session
>+ can access token or payload data from anywhere
>+ change password just give new_password
>+ recover account password by email and first name

**USE**
>+ RESTFull API
>+ user can use postman app for API hit
>+ first register with data request and hit api
(http://127.0.0.1:8000/api/register/) method is POST and data
like
{"email":"test@gmail.com",
  "first_name":"test",
  "last_name":"test",
  "password":"test"
}
>+ then activate account with otp and API
 (http://127.0.0.1:8000/api/activate/) and method is PATCH and data
 like
{"email":"test@gmail.com",
"otp":9070}
>+ token for (http://127.0.0.1:8000/api/token/) method is POST and data
like
{"email":"test@gmail.com",
"password":"test"
}
>+ refresh token for (http://127.0.0.1:8000/api/token/refresh/) method is POST and data like
{"access":"....."}
>+ then need to login with token
(http://127.0.0.1:8000/api/home/) method is GET and give token at postman app auth -> bearer option
>+ for change password (http://127.0.0.1:8000/api/reset/) method is PATCH and with new password
 like
{"new_password":"......"}
>+ forgotten password (http://127.0.0.1:8000/api/recover/) method is PATCH and with data like
{"email":".......",
"first_name":"....."
}