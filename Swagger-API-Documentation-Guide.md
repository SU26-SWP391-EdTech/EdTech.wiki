## Purpose

Swagger provides interactive API documentation for our NestJS backend.

Benefits:

* View all available endpoints
* See request and response formats
* Test APIs directly from the browser
* Understand required parameters and request bodies
* Generate frontend API clients from OpenAPI specs

---

# Accessing Swagger

Run the backend:

```bash
npm run start:dev
```

Open:

```text
http://localhost:3000/api
```

Swagger JSON:

```text
http://localhost:3000/api-json
```

---

# Controller Documentation

## Group Endpoints

Use `@ApiTags()` to group related endpoints.

```ts
@ApiTags('Users')
@Controller('users')
export class UsersController {}
```

Swagger:

```text
Users
 ├─ GET /users
 ├─ POST /users
```

---

## Describe an Endpoint

Use `@ApiOperation()`.

```ts
@ApiOperation({
  summary: 'Get all users',
  description: 'Returns all users in the system'
})
@Get()
findAll() {}
```

---

## Document Responses

```ts
@ApiResponse({
  status: 200,
  description: 'Users retrieved successfully'
})
```

Multiple responses:

```ts
@ApiResponse({
  status: 200,
  description: 'Success'
})
@ApiResponse({
  status: 404,
  description: 'User not found'
})
```

---

# DTO Documentation

## Basic Example

```ts
export class CreateUserDto {
  @ApiProperty({
    example: 'Sushi',
    description: 'Username'
  })
  name: string;

  @ApiProperty({
    example: 20,
    description: 'Age of user'
  })
  age: number;
}
```

Swagger automatically displays:

```json
{
  "name": "Sushi",
  "age": 20
}
```

---

## Optional Fields

```ts
@ApiProperty({
  required: false,
  example: 'Vietnam'
})
country?: string;
```

---

# Route Parameters

Document URL parameters.

```ts
@ApiParam({
  name: 'id',
  description: 'User ID',
  example: 1
})
@Get(':id')
findOne() {}
```

---

# Query Parameters

Document query strings.

```ts
@ApiQuery({
  name: 'page',
  example: 1,
  required: false
})
@Get()
findAll() {}
```

Request:

```text
GET /users?page=1
```

---

# Authentication

Endpoints requiring JWT authentication:

```ts
@ApiBearerAuth()
@UseGuards(JwtAuthGuard)
@Get('profile')
profile() {}
```

Swagger will display the lock icon.

After logging in:

1. Copy JWT token
2. Click "Authorize"
3. Enter:

```text
Bearer <token>
```

Example:

```text
Bearer eyJhbGciOiJIUzI1Ni...
```

---

# Example Controller

```ts
@ApiTags('Users')
@Controller('users')
export class UsersController {
  @Get()
  @ApiOperation({
    summary: 'Get all users'
  })
  @ApiResponse({
    status: 200,
    description: 'Success'
  })
  findAll() {}

  @Post()
  @ApiOperation({
    summary: 'Create user'
  })
  @ApiResponse({
    status: 201,
    description: 'User created'
  })
  create(@Body() dto: CreateUserDto) {}
}
```

---

# Team Standards

## Required

Every endpoint should have:

* `@ApiTags()`
* `@ApiOperation()`
* `@ApiResponse()`

Every DTO field should have:

* `@ApiProperty()`
* Example value
* Description

---

## Good Example

```ts
@ApiProperty({
  example: 'Sushi',
  description: 'Username'
})
name: string;
```

---

## Bad Example

```ts
name: string;
```

No example and no description.

---

# Checklist Before Creating a PR

* [ ] New endpoints documented
* [ ] DTO fields documented
* [ ] Query parameters documented
* [ ] Route parameters documented
* [ ] Response status documented
* [ ] Swagger page loads correctly

[For More Detail](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Checklist-Swagger-tr%C6%B0%E1%BB%9Bc-khi-t%E1%BA%A1o-Pull-Request-(PR))