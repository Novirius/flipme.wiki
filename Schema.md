# users
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* Index on :username, :email, and :session_token
* Uniqueness on :username, email, session_token

# folders
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|title|string|not null|
|author_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* Index on :author_id
* author_id references Users

# sets
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|title|string|not null|
|author_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* Index on :author_id
* author_id references Users

# cards
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|front|string|not null|
|back|string|not null|
|set_id|integer|not null, indexed, foreign_key|
|author_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* Index on :set_id, :author_id
* author_id references Users
* set_id references Sets

# reviews
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|rating|integer|not null|
|user_id|integer|not null, indexed, foreign_key|
|set_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

1. user_id references Users
2. set_id references Sets

# sets_joins_folders
| Column Name| Data Type| Details|
| ------------- |:-------------:| -----:|
|id|Integer| not null, primary key|
|set_id|Integer|not null, foreign_key|
|folder_id|Integer|not null, foreign_key|