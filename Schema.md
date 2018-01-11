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
| category_id | integer      |    not null, indexed, foreign key   |
| title | string      | not null, indexed, unique    |
| img_url | string      |  not null   |
| description | string      |  not null   |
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
| title | string      |    not null   |
| description | string      |  not null   |
| pledge_amount | integer      |  not null   |
| created_at | datetime      |  not null   |
| updated_at | datetime      |  not null   |

## Backings
| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| backer_id    | integer      |   not null, indexed, foreign key   |
| project_id    | integer      |   not null, indexed, foreign key   |
| reward_id    | integer      |   not null, indexed, foreign key   |
| amount | integer      |    not null   |

## Categories
| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| id     | integer | not null, primary_key   |
| category_name    | string      |   not null  |

## **Bonus**
## Bonus: SubCategories
| column name   | data type     | details |
| ------------- |:-------------:| -------:|
| id     | integer | not null, primary_key   |
| category_id     | integer | not null, indexed, foreign key   |
| sub_category_name    | string      |   not null  |

# Associations
### User
* has many backings
* has many projects
* has many backed projects through backings
### Projects
* belongs to user
* belongs to category
* belongs to subcategory
* has many rewards
* has many backings
* has many backers through backings
### Rewards
* belongs to project
### Backings
* belongs to user
* belongs to project
### Categories
* has many projects
* has many subcategories

### Bonus: SubCategories
* belongs to category
* has many projects