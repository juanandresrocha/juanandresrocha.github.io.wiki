La forma en para registrar, borrar y entrar de los usuarios será con llamadas usando los siguientes métodos con la respectiva información de cada uno.

http://10.43.45.86:8080/userms/

POST

/NewUser --> Crear un nuevo usuario
Parámetros:
email: [alphanumeric]
password: [alphanumeric]
name: [alphanumeric]
birthday: [alphanumeric]

/LoginUser --> Permite la entrada del usuario al sistema
Parámetros:
email: [alphanumeric]
password: [alphanumeric]

/DeleteUser --> Permite borrar un usuario del sistema
Parámetros:
email: [alphanumeric]