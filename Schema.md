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
| id     | integer | not null, primary key   |
| author_id    | integer      |   not null, indexed, foreign key   |
| category | string      |    not null   |
| project_title | string      | not null, indexed, unique    |
| project_img_url | string      |  not null   |
| project_description | string      |  not null   |
| funding_goal | integer      |  not null   |
| deadline | datetime      |  not null   |
| backers | integer      |  not null   |
| money_raised | integer      |  not null   |
| created_at | datetime      |  not null   |
| updated_at | datetime      |  not null   |

## Rewards
| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| id     | integer | not null, primary_key   |
| project_id    | integer      |   not null, indexed, foreign key   |
| reward_title | string      |    not null   |
| reward_description | string      |  not null   |
| pledge_amount | integer      |  not null   |
| created_at | datetime      |  not null   |
| updated_at | datetime      |  not null   |