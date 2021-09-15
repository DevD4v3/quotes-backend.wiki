## Endpoints
| Verb             | URI                 | Actions                                       |
|------------------|---------------------|-----------------------------------------------|
| POST             | /api/v1/quotes      | Send a medical appointment                    |
| GET              | /api/v1/quotes      | Get all medical appointments                  |
| GET              | /api/v1/quotes/{id} | Get a medical appointment by ID               |
| PUT              | /api/v1/quotes/{id} | Update a medical appointment by ID            |
| DELETE           | /api/v1/quotes/{id} | Delete a medical appointment by ID            |
| POST             | /api/v1/login       | Send credentials for authentication           |
| PUT              | /api/v1/logout      | Log out and update the user token to NULL     |
| GET              | /api/v1/user        | Get the current user                          |

## Provider
You can consume the API with this provider: 
```
https://quotes-back.herokuapp.com/
```

## Login

The first thing you must do is to authenticate yourself, so you must send in the body of the HTTP request the credentials:
```json
{
    "username": "admin",
    "password": "1234"
}
```
And the URL:
```
https://quotes-back.herokuapp.com/api/v1/login
```

## Attributes

The valid attributes (fields) that may appear in the HTTP request when sending or updating a medical appointment are:
| Atributte        |
|------------------|
| client_name      |
| issue            |
| observation      |
| target_date      |

## Create a medical appointment

The URL to create a medical appointment would be:
```
https://quotes-back.herokuapp.com/api/v1/quotes
```
The following must be included in the body of the request:
```json
{
    "client_name": "Test",
    "issue" : "Test",
    "observation": "Test",
    "target_date": "2021-01-20 11:20"
}
```
**Note:** The body must be in JSON format.

## Update a medical appointment

To update a medical appointment is simple:
```
//Body:
{
    "client_name": "test_update",
    "target_date": "2020-02-20 20:10"
}

//URL:
https://quotes-back.herokuapp.com/api/v1/quotes/1
```
In this example, only the client's name and the datetime of the appointment are updated.
