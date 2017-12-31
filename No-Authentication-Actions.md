No-Authentication Actions are used if not all parameters that identify a user are known. For example, registration does not require any user credentials, because the user does not exist yet.

# Register
```java
AemsRegisterAction register = new AemsRegisterAction();
register.setUsername("Username");
register.setPassword("secret");
register.setEmail("useremail@mail.com");
register.setPlz("4673");		// Postal code
```
Result: 
```json
{
  "action": "REGISTER",
  "data": {
    "username": "Username",
    "password": "secret",
    "email": "useremail@mail.com",
    "postcode": "4673"
  }
}

```

# Login
```java
// could also use AemsLoginAction(username, password);
AemsLoginAction login = new AemsLoginAction();
login.setUsername("Username");
login.setPassword("secret");
```
Result: 
```json
{
  "action": "LOGIN",
  "data": {
    "username": "Username",
    "auth_str": "42efe5628b388e35040d71a946a6afca080f3b491306528404de212b9466159ef5433ac2a6042a42c98c672ed236e78eff40462d56f1a37b9a26537685ba9422",
    "salt": "xLGLjq2umvobmeIr"
  }
}

```