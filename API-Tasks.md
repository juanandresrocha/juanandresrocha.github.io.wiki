Para manejar toda la información referente a las Tasks se realizaran llamadas a la siguiente URL con los metodos designados: 

`https://us-central1-architecture-project-2017.cloudfunctions.net/task`

## Servicios POST:

'/new': crear una nueva Task
> Parametros:

    uid: [alphanumeric]
    title: [alphanumeric]
    description: [alphanumeric]
    dueDate: [JS Date]
    reminder: [boolean]

'/edit': editar una Task existente
> Parametros:

    uid: [alphanumeric]
    tid: [alphanumeric]
    title: [alphanumeric]
    description: [alphanumeric]
    dueDate: [JS Date]
    reminder: [boolean]

'/delete': eliminar una Task existente
> Parametros:

    uid: [alphanumeric]
    tid: [alphanumeric]

'/complete': marcar como completada una Task
> Parametros:

    uid: [alphanumeric]
    tid: [alphanumeric]

## Servicios GET:
'/dueToday': obtener todas las Task del día
> Parametros:

    uid: [alphanumeric]

'/delayed': obtener todas las task anteriores al día de hoy
> Parametros:

    uid: [alphanumeric]

'/all': obtener todas las task
> Parametros:

    uid: [alphanumeric]

'/admin': obtener los contadores de task
