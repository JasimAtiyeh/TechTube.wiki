# Database Schema
### users

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_pigest | string | not null |
| session_token | string | not null, indexed, unique |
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
| video_link | string | not null, unique |
| user_id | integer | not null, unique, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on title
* index on user_id, unique: true
* user_id references users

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
| video_id | integer | not null, unique, indexed, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on user_id 
* index on video_id, unique: true
* user_id references users
* video_id references videos 

### likes

| column name	| data type     | details  |
| ------------- |:-------------:| --------:|
| id | integer | not null, primary key|
| user_id | integer | not null, indexed, unique, foreign key |
| video_id | integer | not null, indexed, unique, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* index on user_id, unique: true
* index on video_id, unique: true
* user_id references users
* video_id references videos

