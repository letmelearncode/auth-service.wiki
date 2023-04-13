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

## 2. Get By UserId -
### Request -
`curl --location --request GET 'http://localhost:8081/auth/v1/user/806e1c24-78c5-46d0-82b0-e0ff351a7c02' \
--header 'accept: */*'
`
 
### Response - 
`{
    "id": "806e1c24-78c5-46d0-82b0-e0ff351a7c02",
    "first_name": "Sonu",
    "last_name": "Motu",
    "email_id": "sonuChhapri@gmail.com",
    "phone_no": "1111111111"
}`


