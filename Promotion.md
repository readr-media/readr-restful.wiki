# Promotion API
In this pull request, I implemented the promotion API with new package layout, introduced gomock usage for mocks in http handler unit test, and bumped golang to `1.12` therefore start the use of Go Module.

## Changelog
### Promotion API
Promotion API was implemented in path `pkg/promotion`. `pkg` directory is use for public services. Therefore `promotion` package was designed to be independent and capable of being hosted as an individual service.

#### Package structure
`promotion.go` hosts the domain data structure for this package. The `Promotion` struct maps to the schema in database. In `validator.go` there are function that could validate the correctness of Promotion struct in database `INSERT` and `UPDATE`.

There are three subpackages in this package: `mysql`, `http`, and `mock`:
- `mysql` implements the DataLayer interface, which provide the methods to manipulate MySQL database. The functions to transform query parameters to SQL statements are also put here. It might be replaceable if there are other package also implements this interface
- `http` handles router part. All the controllers are in `handler.go`.  The exposed function `SetRoutes` will be imported in `routes/routes.go` to register all the controllers in promotion API
- `mock` was generated using Gomock. The mock struct that implements DataLayer interface is put here. It will be injected in `handler_test.go` to mock the behavior of database.

#### How to use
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

Now there are four methods provided:
1. `GET /promotions?max_result=20&page=1&sort=created_at`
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

2. `POST /promotions`
**accepts**: a Promotion in payload
**status code**:
- success: `201 created`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`
**rules**:
- The `title` is mandatory or return `400`
- If `created_at` and `updated_at` are not set, it will be set to current time here.

3. `PUT /promotions`
**accepts**: a Promotion in payload
**status code**:
- success: `204 no content`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`
**rules**:
- `id` is mandatory or return `400`
- `updated_at` will be set to now if not set in payload

4. `DELETE /promotions/{id}`
**accepts**: `id` in request path
`id` is a unsigned integer. Strings are not accepted and will return `400`
**status code**:
- success: `200 ok`
- error in payload: `400 bad request`
- unknown error: `500 internal server error`

### Gomock's debut
Gomock is the core mock package maintained by Golang team. It could help us to generate struct implementing the methods to fulfill the denoted interfaces, which is very useful when doing unit test. We could also test the invocation of mocked methods to assert the relationship between our http handlers and database methods.

#### How to generate
Below will take promotion as an example.

1. Use `mockgen` CLI
```bash
mockgen -package=mock -destination=mock/mock.go github.com/readr-media/readr-restful/pkg/promotion DataLayer
```
This could generate mocked DataLayer struct directly into `mock.go`

2. Write the generate instructions in *.go files
In `promotion.go` you could find the line
```golang
//go:generate mockgen -package=mock -destination=mock/mock.go github.com/readr-media/readr-restful/pkg/promotion DataLayer
```
**notice there is no space between `//` and `go:generate...`
Then you could use `go generate ./...` under the root path of the service. This will find every interface denoted to be mocked and generate the mock files in the assigned path

#### How to use
I used the mocked struct in `handler_test.go` to replace the database layer. You could find more about gomock in this file.

### Bumped Golang version to 1.12
#### Removed gin version hack in Makefile
In Golang 1.12 there is go module support, which means we do not need the Makefile hack to keep gin in v.1.13 anymore.

#### Updated `.drone.yml`
The build and publish base image were changed to `golang:1.12-alpine` now. `GO111MODULE` is enabled in these steps, too.

#### Disabled `cgo` when testing
Because the natural restriction in go 1.12, it will try to recompile the `net/http` package when run go test. This will fail on alpine images because of the lack of `gcc`. I have to disable `cgo` when testing. This is hacked in the `test` part in Makefile, too.
