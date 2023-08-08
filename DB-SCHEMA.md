# **Database Schema for IMCritic**

## `users`
| Users       | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null,                 |
| email       | string    | not null, indexed, unique |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `movies`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null                  |
| release_year| integer   | not null                  |
| genre       | string    | not null                  |
| director    | string    | not null                  |
| writer      | string    | not null                  |
| description | text      | not null                  |
| trailer     | string    |                           |

## `reviews`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| movie_id    | integer   | not null, foreign key     |
| rating      | integer   | not null                  |
| content     | string    |                           |

## `actors`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | integer   | not null                  |
| img_url     | string    | not null                  |

## `watchlists`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| name        | integer   | not null, foreign key     |

## `movie_watchlist`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| watchlist_id| integer   | not null, foreign key     |
| movie_id    | integer   | not null, foreign key     |

# Bonus
## `favorites`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| movie_id    | integer   | not null, foreign key     |

