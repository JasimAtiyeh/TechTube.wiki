# Database Schema
### users

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_pigest | string | not null |
| session_token | string | not null, indexed, unique |
| channel_name | string | unique |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### videos

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| title | string | not null, indexed |
| description | string | not null |
| comments | Array | foreign key
| user_id | integer | not null, unique, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on title
* index on user_id, unique: true
* user_id references users
* comments references comments

<!--- ### channels

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| user_id | integer | not null, unique, indexed, foreign key |
| video_id | integer | not null, unique, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on user_id, unique: true
* index on video_id, unique: true
* user_id references users
* video_id references videos
--->
### comments

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| body | string | not null |
| user_id | integer | not null, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on user_id 
* user_id references users

### likes

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| user_id | integer | not null, indexed, unique, foreign key |
| likable_id | integer | not null, indexed, foreign key |
| likable_type | string | not null |
| like | boolean | polymorphic |
| dislike | boolean | polymorphic |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on user_id, unique: true
* index on likable_id
* user_id references users
* likable_type references videos or comments table
* likable_id references video or comment

