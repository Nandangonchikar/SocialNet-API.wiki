This page provides an overview of the API endpoints available in the SocialNet-API application. Below you will find details on each endpoint, including their functionality, request/response models, and any required dependencies.

## Table of Contents

- [Posts](#posts)
  - [Get All Posts](#get-all-posts-get-posts)
  - [Create Post](#create-post-post-posts)
  - [Get Post](#get-post-get-postid)
  - [Update Post](#update-post-put-postid)
  - [Delete Post](#delete-post-delete-postid)

- [Users](#users)
  - [Create User](#create-user-post-users)
  - [Get User](#get-user-get-userid)

- [Vote](#vote)
  - [Vote on Post](#vote-post-vote)

## Posts

### Get All Posts [GET /posts]

This endpoint retrieves all posts.

#### Request

- Method: GET
- Path: /posts
- Query Parameters:
  - `limit` (optional): The maximum number of posts to retrieve (default: 10).
  - `skip` (optional): The number of posts to skip (default: 0).
  - `search` (optional): A search query to filter posts by title (default: "").

#### Response

- Status Code: 200 OK
- Response Model: List[schemas.PostResponseVotes]

### Create Post [POST /posts]

This endpoint creates a new post.

#### Request

- Method: POST
- Path: /posts
- Body:
  - `title` (string): The title of the post.
  - `content` (string): The content of the post.
  - `published` (bool): Whether the post is published or not.
- Headers:
  - Authorization: Bearer {access_token}

#### Response

- Status Code: 201 Created
- Response Model: schemas.PostResponse

### Get Post [GET /posts/{id}]

This endpoint retrieves a specific post by its ID.

#### Request

- Method: GET
- Path: /posts/{id}
- Path Parameters:
  - `id` (integer): The ID of the post.

#### Response

- Status Code: 200 OK
- Response Model: schemas.PostResponseVotes

### Update Post [PUT /posts/{id}]

This endpoint updates a specific post.

#### Request

- Method: PUT
- Path: /posts/{id}
- Path Parameters:
  - `id` (integer): The ID of the post to update.
- Body:
  - `title` (string): The updated title of the post.
  - `content` (string): The updated content of the post.
  - `published` (bool): The updated published status of the post.
- Headers:
  - Authorization: Bearer {access_token}

#### Response

- Status Code: 200 OK
- Response Model: schemas.PostResponse

### Delete Post [DELETE /posts/{id}]

This endpoint deletes a specific post.

#### Request

- Method: DELETE
- Path: /posts/{id}
- Path Parameters:
  - `id` (integer): The ID of the post to delete.
- Headers:
  - Authorization: Bearer {access_token}

#### Response

- Status Code: 204 No Content

## Users

### Create User [POST /users]

This endpoint creates a new user.

#### Request

- Method: POST
- Path: /users
- Body:
  - `username` (string): The username of the user.
  - `password` (string): The password of the user.

#### Response

- Status Code: 201 Created
- Response Model: