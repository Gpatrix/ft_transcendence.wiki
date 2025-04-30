As we have to translate the error messages, we need to define a "table".
The backend will return an id, which would correspond to a specific error / return message in a given context.

# 0000 : General
| Code  |     Context    |   Error
| ---   |   ---          |   ---  
| 0500  |   *            |   Generic internal server error

# 0001 : Auth
Code | Context | Error
-- | -- | --
1001 | Register | Password must contain lowercase letters, uppercase letters, and digits
1002 | Register | Password is too short
1003 | Register | User already exists
1004 | Register | Invalid email format (regex)
1005 | Register | Invalid username format (regex)
1006 | Login    | Invalid username or password
1007 | Register | Please specify an email
1008 | Register | Please specify a name
1009 | Register | Please specify a password
1011 | General  | Missing argument
1012 | General  | Argument is too long
1013 | Login    | User is banned
1014 | Login    | Account was created using an external provider
1015 | Oauth    | Failed to log in with Google
1016 | Login    | Invalid token provided
1017 | 2FA      | Invalid code
1018 | Login    | Already logged in
1019 | *        | User not logged in
1020 | 2FA      | User not logged in with 2fa

# 2000: User
| Code |     Context    |   Error  
| ---  |   ---          |   ---    
| 2001 | isBlockedBy    |   target do not exist
| 2002 | isBlockedBy    |   by do not exist
| 2011 | BlockUser      |   User is yourself
| 2012 | BlockUser      |   User doesn't exists
| 2013 | BlockUser      |   User is admin

# 3000: Chat
| Code |     Context    |   Error  
| ---  |   ---          |   ---    
| 3001 | msg            |   target blocked you