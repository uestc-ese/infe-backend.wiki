Models for data we are working on.
We are determined to use `MongoDB` as the database,
so the models are presented as some form like `JSON` and `GraphQL`.

`_id` field of all models are omitted.
`!` means that the field can not be `null`.

### user
```
{
  name: String!,
  salt: String!,
  password: String!,
  role: Enum!,  // Admin, Teacher, Student
  meta: Mixed,  // extra information: studentId, grade, OpenID, ... or more
}
```
