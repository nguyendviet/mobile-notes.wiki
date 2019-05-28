### Tue May 28 2019 15:34:19 GMT-0400
- Roles and Policies created by `apigateway.2.json` don't have names as expected.
```
{ "Fn::ImportValue": {"Fn::Sub": "${DynamoDBStack}-DDBTableARN"}}
```
did not work => Stack won't work as expected.

***

### Tue May 28 2019 15:02:42 GMT-0400
- Able to create stack with `apigateway.2.json`, after adding `BaseLambdaExecutionPolicy`.
- Able to get `const tableName = process.env.TABLE_NAME;` from stack created with `dynamodb-table.2.json`, using cross-stack reference.
- Next: edit `apigateway.2.json` to make sure roles have custom names.
- Next: test GET and POST for Lambda functions and API Gateway.
