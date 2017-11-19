Database Schema:

## Users:
| Column Name | Data Type | Details   |
|-------------|:---------:|:----------|
|id           |integer    |primary key|
|username     |string     |           |
|password_digest|string   |           |
|session_token  |string   |           |
|image_url    |string     |           |

## Artists
| Column Name | Data Type | Details   |
|-------------|:---------:|:----------|
|id           |integer    |primary key|
|name         |string     |           |
|image_url    |string     |           |

## Artists
| Column Name | Data Type | Details   |
|-------------|:---------:|:----------|
|id           |integer    |primary key|
|title        |string     |           |
|year         |string     |           |
|genre        |string     |model validation of certain types|
|image_url    |string     |           |
|artist_id    |integer    |foreign key|

* Albums:
  * id: integer (primary)
  * title: string
  * year: integer
  * genre: string #model validation of certain type
  * image_url: string
  * artist_id: integer #foreign_key

* Songs:
  * id: integer (primary)
  * song_name: string
  * length: integer #Not sure this is needed...
  * album_id: integer #foreign_key

* Playlists:
  * id: integer (primary)
  * song_ids: integer #foreign_key
  * owner_id: integer #foreign_key #user
  * follower_id: integer #foreign_key #user