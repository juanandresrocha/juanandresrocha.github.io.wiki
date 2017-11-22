La forma en cómo se ingresan y se acceden a los datos de los hábitos es a través de los siguientes métodos, los cuales deberán ser invocados a la URL mostrada a continuación: 
`http://67.205.133.19`

## Post Services:
'/habit/{userID}/new' --> Para crear un nuevo hábito
> Parámetros
    
     userID: [alphanumeric]

> Body:

    userID: [alphanumeric]
    name: [alphanumeric]
    difficulty: [alphanumeric]

'/habit/update/{userID}/{id}' --> Para actualizar un hábito
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]

> Body:

    name: [alphanumeric]
    difficulty: [alphanumeric]

'/habit/markAsBad/{userID}/{id}' --> Para marcar el hábito de un usuario como Malo (O que no se cumplió)
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]


'/habit/markAsGood/{userID}/{id}' --> Para marcar el hábito de un usuario como Bueno (O que sí se cumplió)
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]

## Get Services:
'/habits/{userID}' --> Para obtener todos los hábitos de un usuario
> Parámetros:

    userID: [alphanumeric]

'/habit/{userID}/{id}' --> Para un hábito en específico de un usuario
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]

## Delete Services:
'/habit/delete/{userID}/{id}' --> Borra el hábito de un usuario
> Parámetros:

    userID: [alphanumeric]
    id: [alphanumeric]

## Admin Get Services:
'/admin/habits/perRange' --> Extrae el número de apariciones por cada rango en los hábitos de los usuarios
> Parámetros:

    ninguno

'/admin/habits/getWorst' --> Devuelve el hábito con menos score en toda la base de datos
> Parámetros:

    ninguno

/admin/habits/getHighest --> Devuelve el hábito con mayor score en toda la base de datos
> Parámetros:

    ninguno