# Portfolio API
A REST API designed to read, create, update and delete Projects that are shown on the Portfolio website. 

## ProjectController

### **GET** `/api/v1/projects/{id}`
Returns projects with requested ID.

#### Request
| Parameter | Type | Description | Required |
|---------|----------|-------------|-------------|
| `id` | Long | ID of Project to fetch | Yes |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `id` | `Long` | Project ID |
| `name` | `String` | Name of Project |
| `desc` | `String` | Project description |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository |
| `tags` | `List<String>` | List of tags containing info about technical attributes |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Project not found | The requested ID does not exist |
| `400 Bad Request` | Validation failed | Invalid input parameters |

### **GET** `/api/v1/projects/`

Returns a list of projects.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `id` | `Long` | Project ID |
| `name` | `String` | Name of Project |
| `desc` | `String` | Project description |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository |
| `tags` | `List<String>` | List of tags containing info about technical attributes |

#### Response (204 NO CONTENT)

### **GET** `/api/v1/projects/find/{tag}`

Returns a list of projects containing the requested tag.

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `id` | `Long` | Project ID |
| `name` | `String` | Name of Project |
| `desc` | `String` | Project description |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository |
| `tags` | `List<String>` | List of tags containing info about technical attributes |

#### Response (204 NO CONTENT)

### POST `/api/v1/projects/create`

Creates new Project object and saves to database.

#### Request

| Field  | Type | Description | Required |
|--------------|------------|------------|------------|
| `name` | `String` | Project name | Yes |
| `desc` | `String` | Project description | Yes |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository | Yes |
| `tags` | `List<String>` | List of tags containing info about technical attributes | No |

#### Response (201 CREATED)

| Field  | Type | Description |
|--------------|------------|------------|
| `id` | `Long` | Project ID |
| `name` | `String` | Name of Project |
| `desc` | `String` | Project description |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository |
| `tags` | `List<String>` | List of tags containing info about technical attributes |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `400 Bad Request` | Validation failed | Invalid input parameters |
| `409 Conflict` | Resource conflict | Project name already exists |

### PUT `/api/v1/projects/update/{id}`

Updates one or more fields in a project and saves it to the database.

#### Request

| Field  | Type | Description | Required |
|--------------|------------|------------|------------|
| `id` | `Long` | Id of project to update | Yes |
| `name` | `String` | Name of Project | No |
| `desc` | `String` | Project description | No |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository | No |
| `tags` | `List<String>` | List of tags containing info about technical attributes | No |

#### Response (200 OK)

| Field  | Type | Description |
|--------------|------------|------------|
| `id` | `Long` | Project ID |
| `name` | `String` | Name of Project |
| `desc` | `String` | Project description |
| `link` | `List<String>` | List of links related to Project, ex. GitHub Repository |
| `tags` | `List<String>` | List of tags containing info about technical attributes |

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `400 Bad Request` | Validation failed | Invalid input parameters |
| `404 Not Found` | Project not found | The requested ID does not exist |

### DELETE `/api/v1/projects/delete/{id}`

Deletes project with requested ID.

#### Response (204 NO CONTENT)

#### Possible Errors

| Status | Meaning | Description |
|---------|----------|-------------|
| `404 Not Found` | Project not found | The requested ID does not exist |
