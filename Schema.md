# Schema
## Users

| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| id     | integer | not null, primary key   |
| username    | string      |   not null, indexed, unique   |
| email | string      |    not null, indexed, unique   |
| user_img_url | string      |     |
| password_digest | string      |  not null   |
| session_token | string      |  not null   |
| created_at | datetime      |  not null   |
| updated_at | datetime      |  not null   |

## Projects
| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| id     | integer | not null, indexed, unique   |
| author_id    | integer      |   not null, indexed, foreign key   |
| category | string      |    not null   |
| project_title | string      | not null    |
| project_img_url | string      |  not null   |
| project_description | string      |  not null   |
| project_description | string      |  not null   |
| project_description | string      |  not null   |
| created_at | datetime      |  not null   |
| updated_at | datetime      |  not null   |