# `users`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer| not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `:username`, `:email`, and `:session_token`
* uniqueness on `:username`, `email`, `session_token`

# `folders`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer| not null, primary key|
|`title`|string|not null|
|`author_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `:author_id`
* `author_id` references `users`

# `decks`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer| not null, primary key|
|`title`|string|not null|
|`author_id`|integer|not null, indexed|
|`sub_category_id`|integer|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `:author_id`
* index on `:sub_category_id`
* `author_id` references `users`
* `sub_category_id` references `sub_categories`

# `cards`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer| not null, primary key|
|`front_text`|string||
|`back_text`|string||
|`front_image`|string||
|`back_image`|string||
|`deck_id`|integer|not null, indexed, foreign_key|
|`author_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `:deck_id`, `:author_id`
* `deck_id` references `decks`
* `author_id` references `users`
* not null on `front_text` ^ `back_text`

# `decks_joins_folders`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer| not null, primary key|
|`deck_id`|integer|not null, indexed, foreign_key|
|`folder_id`|integer|not null, indexed, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `deck_id` references `decks`
* `folder_id` references `folders`

# `categories`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `:name`
* uniqueness on `:name`

# `sub_categories`
| column_name| data_type| details|
| ------------- |:-------------:| -----:|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed|
|`category_id`|integer|not null, foreign_key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `category_id` references `categories`
* index on `:name`