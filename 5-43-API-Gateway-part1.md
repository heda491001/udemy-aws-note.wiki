## API Gateway – Overview


Helps expose Lambda, HTTP & AWS Services as an API

features
    - API versioning
    - authorization
    - traffic management (API keys, throttles)
    - huge scale
    - serverless
    - req/resp transformations
    - OpenAPI spec
    - CORS

Limits to know:
    29 seconds timeout
        # quite importtent , 
        even the lambda has a timeout for 15mins , 
        the API Gateway will be timeout in 29s anyway

    10 MB max payload size