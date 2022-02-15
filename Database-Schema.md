**Database Schema**

![Database Schema](https://i.ibb.co/ggqt2Qz/Groggo-2.png)

DB diagram link: [here]

## `Users`

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | integer   | not null, primary key |
| email          | string    | not null, unique      |
| username       | string    | not null              |
| hashedPassword | string    | not null              |
| createdAt      | date      | not null              |
| udpatedAt      | date      | not null              |

## `Maps`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| ownerId     | integer   | not null              |
| createdAt   | date      | not null              |
| udpatedAt   | date      | not null              |

-   ownerId references `Users` table

## `Features`

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | integer   | not null, primary key |
| startLatitude  | integer   | not null              |
| startLongitude | integer   | not null              |
| stopLatitude   | integer   |                       |
| stopLongitude  | integer   |                       |
| featureTypeId  | integer   | not null              |
| mapId          | integer   | not null              |

-   mapId references `Maps` table
-   featureTypeId references `FeatureTypes` table

## `FeatureTypes`

| column name          | data type | details               |
| -------------------- | --------- | --------------------- |
| id                   | integer   | not null, primary key |
| type                 | string    | not null              |
| travelSpeed          | integer   | not null              |
| minimumPerMap        | integer   |                       |
| maximumPerMap        | integer   |                       |
| isCrossable          | boolean   |                       |
| isOriginFeature      | boolean   |                       |
| isDestinationFeature | boolean   |                       |

[here]: https://dbdiagram.io/d/620ac27185022f4ee5921b12