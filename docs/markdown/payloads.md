# /api/owners
#### Estructura del recurso:

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Campo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">id</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador único del propietario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">firstName</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Nombre del propietario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">lastName</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Apellido del propietario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">address</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Dirección del propietario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">city</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Ciudad del propietario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">telephone</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Teléfono del propietario</td></tr></tbody></table>
### GET https://api.ejemplo.com/api/owners
Obtiene una lista de propietarios.
Request:



```json
{
  "lastName": "Doe"
}
```

Response:



```json
[
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "address": "123 Main St",
    "city": "Springfield",
    "telephone": "555-1234"
  },
  {
    "id": 2,
    "firstName": "Jane",
    "lastName": "Doe",
    "address": "456 Elm St",
    "city": "Springfield",
    "telephone": "555-5678"
  }
]
```


### POST https://api.ejemplo.com/api/owners
Crea un nuevo propietario en el sistema.
Request:



```json
{
  "firstName": "Alice",
  "lastName": "Smith",
  "address": "789 Oak St",
  "city": "Springfield",
  "telephone": "555-8765"
}
```

Response:



```json
{
  "id": 3,
  "firstName": "Alice",
  "lastName": "Smith",
  "address": "789 Oak St",
  "city": "Springfield",
  "telephone": "555-8765"
}
```


### GET https://api.ejemplo.com/api/owners/{ownerId}
Obtiene un propietario específico por ID.
Request:



```json
{}
```

Response:



```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "address": "123 Main St",
  "city": "Springfield",
  "telephone": "555-1234"
}
```


### PUT https://api.ejemplo.com/api/owners/{ownerId}
Actualiza un propietario existente.
Request:



```json
{
  "firstName": "John",
  "lastName": "Doe",
  "address": "321 Main St",
  "city": "Springfield",
  "telephone": "555-4321"
}
```

Response:



```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "address": "321 Main St",
  "city": "Springfield",
  "telephone": "555-4321"
}
```


### DELETE https://api.ejemplo.com/api/owners/{ownerId}
Elimina un propietario por ID.
Request:



```json
{}
```

Response:



```json
{}
```


# /api/pets
#### Estructura del recurso:

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Campo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">id</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador único de la mascota</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">name</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Nombre de la mascota</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">birthDate</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Fecha de nacimiento de la mascota</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">type</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo de mascota</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">ownerId</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador del propietario</td></tr></tbody></table>
### GET https://api.ejemplo.com/api/pets
Obtiene una lista de mascotas.
Request:



```json
{}
```

Response:



```json
[
  {
    "id": 1,
    "name": "Fido",
    "birthDate": "2020-01-01",
    "type": "Dog",
    "ownerId": 1
  },
  {
    "id": 2,
    "name": "Whiskers",
    "birthDate": "2019-05-15",
    "type": "Cat",
    "ownerId": 2
  }
]
```


### POST https://api.ejemplo.com/api/pets
Crea una nueva mascota en el sistema.
Request:



```json
{
  "name": "Buddy",
  "birthDate": "2021-03-10",
  "type": "Dog",
  "ownerId": 1
}
```

Response:



```json
{
  "id": 3,
  "name": "Buddy",
  "birthDate": "2021-03-10",
  "type": "Dog",
  "ownerId": 1
}
```


### GET https://api.ejemplo.com/api/pets/{petId}
Obtiene una mascota específica por ID.
Request:



```json
{}
```

Response:



```json
{
  "id": 1,
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": "Dog",
  "ownerId": 1
}
```


### PUT https://api.ejemplo.com/api/pets/{petId}
Actualiza una mascota existente.
Request:



```json
{
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": "Dog"
}
```

Response:



```json
{
  "id": 1,
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": "Dog",
  "ownerId": 1
}
```


### DELETE https://api.ejemplo.com/api/pets/{petId}
Elimina una mascota por ID.
Request:



```json
{}
```

Response:



```json
{}
```


# /api/pettypes
#### Estructura del recurso:

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Campo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">id</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador único del tipo de mascota</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">name</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Nombre del tipo de mascota</td></tr></tbody></table>
### GET https://api.ejemplo.com/api/pettypes
Obtiene una lista de tipos de mascotas.
Request:



```json
{}
```

Response:



```json
[
  {
    "id": 1,
    "name": "Dog"
  },
  {
    "id": 2,
    "name": "Cat"
  }
]
```


### POST https://api.ejemplo.com/api/pettypes
Crea un nuevo tipo de mascota en el sistema.
Request:



```json
{
  "name": "Bird"
}
```

Response:



```json
{
  "id": 3,
  "name": "Bird"
}
```


### GET https://api.ejemplo.com/api/pettypes/{petTypeId}
Obtiene un tipo de mascota específico por ID.
Request:



```json
{}
```

Response:



```json
{
  "id": 1,
  "name": "Dog"
}
```


### PUT https://api.ejemplo.com/api/pettypes/{petTypeId}
Actualiza un tipo de mascota existente.
Request:



```json
{
  "name": "Canine"
}
```

Response:



```json
{
  "id": 1,
  "name": "Canine"
}
```


### DELETE https://api.ejemplo.com/api/pettypes/{petTypeId}
Elimina un tipo de mascota por ID.
Request:



```json
{}
```

Response:



```json
{}
```


# /api/vets
#### Estructura del recurso:

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Campo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">id</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador único del veterinario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">firstName</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Nombre del veterinario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">lastName</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Apellido del veterinario</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">specialties</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">List</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Lista de especialidades del veterinario</td></tr></tbody></table>
### GET https://api.ejemplo.com/api/vets
Obtiene una lista de veterinarios.
Request:



```json
{}
```

Response:



```json
[
  {
    "id": 1,
    "firstName": "Alice",
    "lastName": "Johnson",
    "specialties": []
  },
  {
    "id": 2,
    "firstName": "Bob",
    "lastName": "Smith",
    "specialties": []
  }
]
```


### POST https://api.ejemplo.com/api/vets
Crea un nuevo veterinario en el sistema.
Request:



```json
{
  "firstName": "Charlie",
  "lastName": "Brown",
  "specialties": []
}
```

Response:



```json
{
  "id": 3,
  "firstName": "Charlie",
  "lastName": "Brown",
  "specialties": []
}
```


### GET https://api.ejemplo.com/api/vets/{vetId}
Obtiene un veterinario específico por ID.
Request:



```json
{}
```

Response:



```json
{
  "id": 1,
  "firstName": "Alice",
  "lastName": "Johnson",
  "specialties": []
}
```


### PUT https://api.ejemplo.com/api/vets/{vetId}
Actualiza un veterinario existente.
Request:



```json
{
  "firstName": "Alice",
  "lastName": "Johnson",
  "specialties": []
}
```

Response:



```json
{
  "id": 1,
  "firstName": "Alice",
  "lastName": "Johnson",
  "specialties": []
}
```


### DELETE https://api.ejemplo.com/api/vets/{vetId}
Elimina un veterinario por ID.
Request:



```json
{}
```

Response:



```json
{}
```


# /api/visits
#### Estructura del recurso:

<table style="border-collapse:collapse;width:100%;table-layout:auto"><thead><tr><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Campo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Tipo</th><th style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción</th></tr></thead><tbody><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">id</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador único de la visita</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">date</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Fecha de la visita</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">description</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">String</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Descripción de la visita</td></tr><tr><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">petId</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Integer</td><td style="border:1px solid #444;padding:6px;vertical-align:top;text-align:left;white-space:pre-wrap;word-break:break-word">Identificador de la mascota</td></tr></tbody></table>
### GET https://api.ejemplo.com/api/visits
Obtiene una lista de visitas.
Request:



```json
{}
```

Response:



```json
[
  {
    "id": 1,
    "date": "2022-01-01",
    "description": "Check-up",
    "petId": 1
  },
  {
    "id": 2,
    "date": "2022-02-01",
    "description": "Vaccination",
    "petId": 2
  }
]
```


### POST https://api.ejemplo.com/api/visits
Crea una nueva visita en el sistema.
Request:



```json
{
  "date": "2022-03-01",
  "description": "Dental cleaning",
  "petId": 1
}
```

Response:



```json
{
  "id": 3,
  "date": "2022-03-01",
  "description": "Dental cleaning",
  "petId": 1
}
```


### GET https://api.ejemplo.com/api/visits/{visitId}
Obtiene una visita específica por ID.
Request:



```json
{}
```

Response:



```json
{
  "id": 1,
  "date": "2022-01-01",
  "description": "Check-up",
  "petId": 1
}
```


### PUT https://api.ejemplo.com/api/visits/{visitId}
Actualiza una visita existente.
Request:



```json
{
  "date": "2022-01-02",
  "description": "Follow-up",
  "petId": 1
}
```

Response:



```json
{
  "id": 1,
  "date": "2022-01-02",
  "description": "Follow-up",
  "petId": 1
}
```


### DELETE https://api.ejemplo.com/api/visits/{visitId}
Elimina una visita por ID.
Request:



```json
{}
```

Response:



```json
{}
```