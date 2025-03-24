All data used to communicate between client & server should be as a JSON datatype.
Date strukture
Command Field: The first field in the JSON object is reserved for the command. This field specifies the action to be performed or the type of data being sent.
Data Fields: The subsequent fields contain the actual data relevant to the command. These fields can include various types of data such as strings, numbers, arrays, or nested JSON objects.
Example:
`{`
`  "command": "login_ID",`
  `"date": "2023-12-01",`
  `"user_id": 15`
`}`

**Field "command" is mandatory!**