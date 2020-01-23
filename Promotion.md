`promotion` is created to provide data for components showing the articles/projects to be promoted. It stores the preferences setup by editors. The APIs could be edited by [readme](https://github.com/readr-media/readme), and consumed by [readr-site](https://github.com/readr-media/readr-site).

# Table of Contents
- [Package Layout](#Package-layout)
  - [Domain-Concerns](#domain-concerns)
  - [mysql](#mysql)
  - [http](#http)
  - [mock](#mock)
- [Usage](#Usage)

## Package layout
`promotion` is the first package I tried the Golang [standard package layout](https://medium.com/@benbjohnson/standard-package-layout-7cdbc8391fc1). The directory structure looks like this:

```
promotion
├── http
│   ├── filter.go
│   ├── handler.go
│   └── handler_test.go
├── mock
│   └── mock.go
├── mysql
│   ├── mysql.go
│   └── query.go
├── promotion.go
└── validator.go
```

### Domain-Concerns
`promotion.go` hosts the domain data structure for this package. The `Promotion` struct maps to the schema in database. In `validator.go` there are function that could validate the correctness of Promotion struct in database `INSERT` and `UPDATE`.

There are three subpackages in this package: `mysql`, `http`, and `mock`.

### mysql
`mysql` implements the DataLayer interface, which provide the methods to manipulate MySQL database. The functions to transform query parameters to SQL statements are also put here. It might be replaceable if there are other package also implements this interface

### http
`http` handles router part. All the controllers are in `handler.go`.  The exposed function `SetRoutes` will be imported in `routes/routes.go` to register all the controllers in promotion API

### mock
`mock` was generated using Gomock. The mock struct that implements DataLayer interface is put here. It will be injected in `handler_test.go` to mock the behavior of database.

## Usage
The basic Promotion data looks like this:
```json
{
	  "id": 1,
	  "status": 1,
	  "active": 1,
	  "title": "Fa Da Cai",
	  "description": null,
	  "image": null,
	  "link": null,
	  "order": 0,
	  "created_at": "2019-05-09T18:11:16Z",
	  "updated_at": "2019-05-09T10:11:17Z",
	  "updated_by": null,
	  "published_at": null
}
```

There are four methods provided:

### GET `/promotions`

example: 
```
GET /promotions?max_result=20&page=1&sort=created_at
```
**accepts**: query parameters
- `max_result`: default = 15
- `page`: default =1
- `sort`: default = -created_at

**status code**:
- success: `200 ok`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`

The results will be return in format like:
```json
{  "_items": [
    {
      "id": 1,
      "status": 1,
      "active": 1,
      "title": "Fa Da Cai",
      "description": null,
      "image": null,
      "link": null,
      "order": 0,
      "created_at": "2019-05-09T18:11:16Z",
      "updated_at": "2019-05-09T10:11:17Z",
      "updated_by": null,
      "published_at": null
    }
  ]
}
```

### POST `/promotions`

**accepts**: a Promotion in payload

**status code**:
- success: `201 created`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`

**rules**:
- The `title` is mandatory or return `400`
- If `created_at` and `updated_at` are not set, it will be set to current time here.

### PUT `/promotions`

**accepts**: a Promotion in payload

**status code**:
- success: `204 no content`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`

**rules**:
- `id` is mandatory or return `400`
- `updated_at` will be set to now if not set in payload

### DELETE `/promotions/{id}`

**accepts**: `id` in request path
`id` is a unsigned integer. Strings are not accepted and will return `400`

**status code**:
- success: `200 ok`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`
