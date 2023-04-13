## 1. Register API -

### Request (POST v1/register) -
`curl --location --request POST 'http://localhost:8081/auth/v1/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "first_name": "Harish",
    "last_name": "Sinha",
    "email_id": "harishSinha@gmail.com",
    "phone_no": "0987654321",``
    "password": "2ghstbnsnsn!"   
}'`

### Response - 
`{
    "id": "75fe64a3-805b-4902-b331-515b30e55dea",
    "first_name": "Harish",
    "last_name": "Sinha",
    "email_id": "harishSinha@gmail.com",
    "phone_no": "0987654321"
}`
