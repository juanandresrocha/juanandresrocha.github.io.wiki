La forma en cómo se ingresan y se acceden a los datos de los hábitos es a través de los siguientes métodos, los cuales deberán ser invocados a la URL mostrada a continuación: 
`http://67.205.133.19`

## Post Services:
'/habit/{userID}/new' --> Para crear un nuevo hábito
> Parámetros:

    userID: [alphanumeric]
    name: [alphanumeric]
    difficulty: [alphanumeric]

## Post Services:
'/habit/update/{userID}/{id}' --> Para actualizar un hábito
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]
    name: [alphanumeric]
    difficulty: [alphanumeric]
    score: [int]
    range: [alphanumeric]

## Get Services:
'/habits/{userID}' --> Para obtener todos los hábitos de un usuario
> Parámetros:

    userID: [alphanumeric]

'/habit/{userID}/{id}' --> Para un hábito en específico de un usuario
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]

