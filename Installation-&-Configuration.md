# Swagger
### Activate Swagger Environment
1. Open the project.
2. Open .env file
if you don't have .env file you need to run this command below : 
```
cp .env.example .env
```
3. Edit `SWAGGER_ENABLED` value to true

### Swagger Controller Example
if you confused how to use the swagger on controller you can read this documentation from official : [Swagger Example](https://github.com/DarkaOnLine/L5-Swagger/wiki/Examples)

### Generate Swagger Documentation
to generate swagger documentation you need to run generate commmand below :
```
php artisan l5-swagger:generate
```
Note: before you run command above you need to activate swagger environment first
### Access The Documentation
1. Run the Project
```
php artisan serve
```
2. you can access documentation on this link : 
http://127.0.0.1:8000/api/documentation

# JWT
### Generate JWT Secret
```
php artisan jwt:secret
```