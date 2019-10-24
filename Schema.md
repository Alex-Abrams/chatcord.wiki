## Users

| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id            | integer       | not null, primary key |
| username      | string        | not null, unique, indexed |
| email         | string        | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique|
| created_at	| datetime	| not null |
| updated_at	| datetime	| not null |

## Servers
| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id            | integer       | not null, primary key |
| title      | string        | not null |
| image_url         | string        | n/a |
| admin_id | integer | not null, indexed |
| link | string | not null |
| created_at	| datetime	| not null |
| updated_at	| datetime	| not null |

## Server Members
| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id            | integer       | not null, primary key |
| user_id     | integer        | not null |
| server_id         | integer    | not null, indexed |
| admin_id | integer | not null, indexed |
| created_at	| datetime	| not null |
| updated_at	| datetime	| not null |

## Channels
| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id | integer | not null, primary key|
| server_id | integer | not null, indexed|
| created_at	| datetime	| not null |
| updated_at	| datetime	| not null |

## Comments
| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id            | integer       | not null, primary key |
| user_id     | integer        | not null, indexed |
| body        | text    | not null, indexed |
| username | string | not null |
| channel_id | id | not null |
| created_at	| datetime	| not null |
| updated_at	| datetime	| not null |

## fofflines
| Column Name   |   Data Type   | Details |
| ------------- | ------------- |---------|
| id            | integer       | not null, primary key |
|name           |  string       | faker names|