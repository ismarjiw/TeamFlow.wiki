# API Data Types

### CredentialsDto
``` javascript
{
  username: string,
  password: string
}
```

### ProfileDto
``` javascript
{
  firstname: string,
  lastname: string,
  email:string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string,
  companies: [CompanyDto],
  teams: [TeamDto]
}
```

### UserRequestDto
``` javascript
{
  credentials: CredentialsDto,
  profile: ProfileDto,
  isAdmin: boolean,
}
```

### TeamDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  users: [BasicUserDto]
}
```

### CompanyDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teams: [TeamDto],
  users: [BasicUserDto]
}
```

### AnnouncementDto
``` javascript
{
  id: long,
  date: timestamp,
  title: string,
  message: string,
  author: BasicUserDto
}
```

### ProjectDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  active: boolean,
  team: TeamDto
}
```

---

# API Endpoints

### `POST /users/login`
Logs a user into the application. If any required fields are missing or the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```
### `GET /companys`

#### Response
``` javascript
['CompanyDTO']
```

### `GET company/{id}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['FullUserDto']
```
### `POST company/{id}/users`
Create new user in company.
#### Request
``` javascript
'BasicUserDto'
```

#### Response
``` javascript
'FullUserDto'
```
### `DELETE company/{id}/user/{id}`
Create new user in company.

#### Response
``` javascript
'FullUserDto'
```
### `GET company/{id}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```

#### `POST company/{id}/announcements`
Create new announcement.
#### Request
``` javascript
'AnnouncementDto'
```

#### Response
``` javascript
'AnnouncementDto'
```
### `GET company/{id}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['TeamDto']
```
### `POST company/{id}/teams`
#### Request
``` javascript
'TeamDto'
```

#### Response
``` javascript
'TeamDto'
```
### `GET company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `POST company/{id}/teams/{id}/projects`
Create new project for certain team.
#### Request
``` javascript
'ProjectDto'
```

#### Response
``` javascript
'ProjectDto'
```
### `PATCH company/{id}/teams/{id}/projects/{id}`
Edit project for team.
#### Request
``` javascript
'ProjectDto'
```

#### Response
``` javascript
'ProjectDto'
```