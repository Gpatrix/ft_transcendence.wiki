As we have to translate the error messages, we need to define a "table".
The backend will return an id, which would correspond to a specific error / return message in a given context.

# 0000 : General
| Code |     Context    |   Error
| 0000  |   *          |   Generic internal server error
# 1000: Auth
| Code |     Context    |   Error  
| ---  |   ---          |   ---    
| 1001 | Register       |          Password must contain lowercases, uppercases, digits 
| 1002 | Register       |          Password too short 
| 1003 | Register       |          User already exists 
| 1004 | Register       |          Invalid email format (regex) 
| 1005 | Register       |          Invalid username format (regex) 
| 1006 | Login          |          Invalid username/Password 

# 2000: User
| Code |     Context    |   Error  
| ---  |   ---          |   ---    
| 2001 | isBlockedBy    |   target do not exist
| 2002 | isBlockedBy    |   by do not exist