# Users

|   Column Name   |   Data   |          Details          |
|:---------------:|:--------:|:-------------------------:|
|        id       |    int   |     prim.key, not null    |
|       name      |    str   | not null, indexed, unique |
|      email      |    str   | not null, indexed, unique |
| password_digest |    str   |          not null         |
|  session-token  |    str   |     not null, indexed     |
|    created at   | datetime |          not null         |
|    updated at   | datetime |          not null         |

* Index on name, email, and session-token


# Films & Shows
| Column Name |    Data   |       Details       |
|:-----------:|:---------:|:-------------------:|
|      id     |    int    | prime.key, not null |
|    Title    |    str    |  not null, indexed  |
|  Lead Actor |    str    |       indexed       |
| Date Filmed |  datetime |                     |
|  Created At |  datetime |       not null      |
|  Updated At |  datetime |       not null      |

* index on Title
* index on Lead Actor

# Favorited Movies
| Column Name |   Data   |       Details       |
|:-----------:|:--------:|:-------------------:|
|      id     |    int   | prime.key, not null |
|   user_id   |    int   |       not null      |
|   movie_id  |    int   |       not null      |
|  Created at | datetime |       not null      |
|  Updated at | datetime |       not null      |

*References users and movies