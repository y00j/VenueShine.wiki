# Users
|column name    |data type|details                  |
|---------------|---------|-------------------------|
|`id`             |integer  |not null, primary key    |
|`username`       |string   |not null, indexed, unique|
|`profile_image`  |string   |                       |
|`email`          |string   |not null, indexed, unique|
|`password_digest`|string   |not null                 |
|`session_token`  |string   |not null, indexed, unique|

# Events
|column name    |data type|details                  |
|---------------|---------|-------------------------|
|`id`             |integer  |not null, primary key    |
|`title`          |string   |not null, indexed, unique|
|`address`        |string   |not null                 |
|`image_url`      |string   |not null                 |
|`description`    |text     |not null                 |
|`tickets_available`|integer |not null                 | 
|`start_date`     |date     |not null                 |
|`end_date`       |date     |not null                 |
|`organizer_id`   |integer  |not null, indexed        |

# Tickets
|column name    |data type|details                  |
|---------------|---------|-------------------------|
|`id`             |integer  |not null, primary key  |
|`name`           |string   |not null               |
|`price`          |float  |not null                 |
|`notes`          |string  |not null                |
|`event_id`       |integer  |not null, indexed      |

# Ticket Orders 
|column name       |data type|details                 |
|------------------|---------|------------------------|
|`id`                |integer  |not null, primary key |
|`user_id`           |integer  |not null, indexed              | 
|`ticket_id`        |integer  |not null, indexed                |
|`quantity`       |integer  |not null                 |

# Categories
|column name       |data type|details                 |
|------------------|---------|------------------------|
|`id`                |integer  |not null, primary key   |
|`name`              |string   |not null, unique        |

# Event Categorization
|column name       |data type|details                 |
|------------------|---------|------------------------|
|`id`                |integer  |not null, primary key   |
|`category_id`       |integer  |not null, indexed                |
|`event_id`          |integer  |not null, indexed                |

# Bookmarkings
|column name       |data type|details                 |
|------------------|---------|------------------------|
|`id`                |integer  |not null, primary key   |
|`user_id`           |integer  |not null, indexed                |
|`event_id`          |integer  |not null, indexed                |