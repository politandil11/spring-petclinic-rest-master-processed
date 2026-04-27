## Caso de uso: Listar propietarios

**Objetivo**: Obtener una lista de todos los propietarios o filtrar por apellido.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud para listar propietarios, opcionalmente especificando un apellido.
2. El sistema busca en la base de datos los propietarios que coinciden con el apellido o todos los propietarios si no se especifica.
3. El sistema devuelve la lista de propietarios.

**Postcondiciones**: Se devuelve una lista de propietarios o un mensaje de error si no se encuentran.

**Errores posibles**:
- 404 Not Found: No se encontraron propietarios.

**Endpoint relacionado**:
### GET /api/owners
_Devuelve una lista de propietarios, filtrando por apellido si se proporciona._

**Request:**



```json
{
  "lastName": "Smith"
}
```


**Response:**



```json
[
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "address": "123 Main St",
    "city": "Springfield",
    "telephone": "555-1234"
  },
  ...
]
```


---

## Caso de uso: Obtener propietario por ID

**Objetivo**: Obtener los detalles de un propietario específico.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario.
2. El sistema busca el propietario en la base de datos.
3. El sistema devuelve los detalles del propietario.

**Postcondiciones**: Se devuelve la información del propietario o un mensaje de error si no se encuentra.

**Errores posibles**:
- 404 Not Found: No se encontró el propietario.

**Endpoint relacionado**:
### GET /api/owners/{ownerId}
_Devuelve los detalles de un propietario específico._

**Request:**



```json
{
  "ownerId": 1
}
```


**Response:**



```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Smith",
  "address": "123 Main St",
  "city": "Springfield",
  "telephone": "555-1234"
}
```


---

## Caso de uso: Agregar propietario

**Objetivo**: Crear un nuevo propietario en el sistema.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con los datos del nuevo propietario.
2. El sistema crea un nuevo propietario en la base de datos.
3. El sistema devuelve los detalles del propietario creado.

**Postcondiciones**: Se crea un nuevo propietario y se devuelve su información.

**Errores posibles**:
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### POST /api/owners
_Crea un nuevo propietario en el sistema._

**Request:**



```json
{
  "firstName": "John",
  "lastName": "Smith",
  "address": "123 Main St",
  "city": "Springfield",
  "telephone": "555-1234"
}
```


**Response:**



```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Smith",
  "address": "123 Main St",
  "city": "Springfield",
  "telephone": "555-1234"
}
```


---

## Caso de uso: Actualizar propietario

**Objetivo**: Modificar la información de un propietario existente.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario y los nuevos datos.
2. El sistema busca el propietario en la base de datos.
3. El sistema actualiza la información del propietario.

**Postcondiciones**: Se actualiza la información del propietario.

**Errores posibles**:
- 404 Not Found: No se encontró el propietario.
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### PUT /api/owners/{ownerId}
_Modifica la información de un propietario existente._

**Request:**



```json
{
  "firstName": "John",
  "lastName": "Doe",
  "address": "456 Elm St",
  "city": "Springfield",
  "telephone": "555-5678"
}
```


**Response:**



```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "address": "456 Elm St",
  "city": "Springfield",
  "telephone": "555-5678"
}
```


---

## Caso de uso: Eliminar propietario

**Objetivo**: Eliminar un propietario del sistema.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario a eliminar.
2. El sistema busca el propietario en la base de datos.
3. El sistema elimina al propietario.

**Postcondiciones**: Se elimina el propietario del sistema.

**Errores posibles**:
- 404 Not Found: No se encontró el propietario.

**Endpoint relacionado**:
### DELETE /api/owners/{ownerId}
_Elimina un propietario del sistema._

**Request:**



```json
{
  "ownerId": 1
}
```


**Response:**



```json
{}
```


---

## Caso de uso: Agregar mascota a un propietario

**Objetivo**: Asociar una nueva mascota a un propietario existente.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario y los datos de la nueva mascota.
2. El sistema crea una nueva mascota y la asocia al propietario.
3. El sistema devuelve los detalles de la mascota creada.

**Postcondiciones**: Se crea una nueva mascota asociada al propietario.

**Errores posibles**:
- 404 Not Found: No se encontró el propietario.
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### POST /api/owners/{ownerId}/pets
_Asocia una nueva mascota a un propietario existente._

**Request:**



```json
{
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": {
    "name": "Dog"
  }
}
```


**Response:**



```json
{
  "id": 1,
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": {
    "name": "Dog"
  }
}
```


---

## Caso de uso: Obtener mascota de un propietario

**Objetivo**: Obtener los detalles de una mascota específica de un propietario.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario y el ID de la mascota.
2. El sistema busca la mascota asociada al propietario.
3. El sistema devuelve los detalles de la mascota.

**Postcondiciones**: Se devuelve la información de la mascota o un mensaje de error si no se encuentra.

**Errores posibles**:
- 404 Not Found: No se encontró la mascota o el propietario.

**Endpoint relacionado**:
### GET /api/owners/{ownerId}/pets/{petId}
_Devuelve los detalles de una mascota específica de un propietario._

**Request:**



```json
{
  "ownerId": 1,
  "petId": 1
}
```


**Response:**



```json
{
  "id": 1,
  "name": "Fido",
  "birthDate": "2020-01-01",
  "type": {
    "name": "Dog"
  }
}
```


---

## Caso de uso: Actualizar mascota de un propietario

**Objetivo**: Modificar la información de una mascota existente de un propietario.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario, el ID de la mascota y los nuevos datos.
2. El sistema busca la mascota en la base de datos.
3. El sistema actualiza la información de la mascota.

**Postcondiciones**: Se actualiza la información de la mascota.

**Errores posibles**:
- 404 Not Found: No se encontró la mascota o el propietario.
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### PUT /api/owners/{ownerId}/pets/{petId}
_Modifica la información de una mascota existente de un propietario._

**Request:**



```json
{
  "name": "Fido",
  "birthDate": "2019-01-01",
  "type": {
    "name": "Dog"
  }
}
```


**Response:**



```json
{
  "id": 1,
  "name": "Fido",
  "birthDate": "2019-01-01",
  "type": {
    "name": "Dog"
  }
}
```


---

## Caso de uso: Eliminar mascota de un propietario

**Objetivo**: Eliminar una mascota asociada a un propietario.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario y el ID de la mascota a eliminar.
2. El sistema busca la mascota en la base de datos.
3. El sistema elimina la mascota.

**Postcondiciones**: Se elimina la mascota del propietario.

**Errores posibles**:
- 404 Not Found: No se encontró la mascota o el propietario.

**Endpoint relacionado**:
### DELETE /api/owners/{ownerId}/pets/{petId}
_Elimina una mascota asociada a un propietario._

**Request:**



```json
{
  "ownerId": 1,
  "petId": 1
}
```


**Response:**



```json
{}
```


---

## Caso de uso: Agregar visita a un propietario

**Objetivo**: Registrar una nueva visita para una mascota de un propietario.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID del propietario, el ID de la mascota y los detalles de la visita.
2. El sistema crea una nueva visita y la asocia a la mascota.
3. El sistema devuelve los detalles de la visita creada.

**Postcondiciones**: Se crea una nueva visita asociada a la mascota.

**Errores posibles**:
- 404 Not Found: No se encontró el propietario o la mascota.
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### POST /api/owners/{ownerId}/pets/{petId}/visits
_Registra una nueva visita para una mascota de un propietario._

**Request:**



```json
{
  "date": "2023-10-01",
  "description": "Chequeo general"
}
```


**Response:**



```json
{
  "id": 1,
  "date": "2023-10-01",
  "description": "Chequeo general"
}
```


---

## Caso de uso: Listar visitas

**Objetivo**: Obtener una lista de todas las visitas registradas.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud para listar visitas.
2. El sistema busca en la base de datos todas las visitas registradas.
3. El sistema devuelve la lista de visitas.

**Postcondiciones**: Se devuelve una lista de visitas o un mensaje de error si no se encuentran.

**Errores posibles**:
- 404 Not Found: No se encontraron visitas.

**Endpoint relacionado**:
### GET /api/visits
_Devuelve una lista de todas las visitas registradas._

**Request:**



```json
{}
```


**Response:**



```json
[
  {
    "id": 1,
    "date": "2023-10-01",
    "description": "Chequeo general"
  },
  ...
]
```


---

## Caso de uso: Obtener visita por ID

**Objetivo**: Obtener los detalles de una visita específica.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID de la visita.
2. El sistema busca la visita en la base de datos.
3. El sistema devuelve los detalles de la visita.

**Postcondiciones**: Se devuelve la información de la visita o un mensaje de error si no se encuentra.

**Errores posibles**:
- 404 Not Found: No se encontró la visita.

**Endpoint relacionado**:
### GET /api/visits/{visitId}
_Devuelve los detalles de una visita específica._

**Request:**



```json
{
  "visitId": 1
}
```


**Response:**



```json
{
  "id": 1,
  "date": "2023-10-01",
  "description": "Chequeo general"
}
```


---

## Caso de uso: Actualizar visita

**Objetivo**: Modificar la información de una visita existente.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID de la visita y los nuevos datos.
2. El sistema busca la visita en la base de datos.
3. El sistema actualiza la información de la visita.

**Postcondiciones**: Se actualiza la información de la visita.

**Errores posibles**:
- 404 Not Found: No se encontró la visita.
- 400 Bad Request: Datos de entrada inválidos.

**Endpoint relacionado**:
### PUT /api/visits/{visitId}
_Modifica la información de una visita existente._

**Request:**



```json
{
  "date": "2023-10-02",
  "description": "Chequeo general actualizado"
}
```


**Response:**



```json
{
  "id": 1,
  "date": "2023-10-02",
  "description": "Chequeo general actualizado"
}
```


---

## Caso de uso: Eliminar visita

**Objetivo**: Eliminar una visita registrada.

**Actores**: Administrador de propietarios.

**Precondiciones**: El usuario debe tener el rol de `OWNER_ADMIN`.

**Flujo principal**:
1. El administrador envía una solicitud con el ID de la visita a eliminar.
2. El sistema busca la visita en la base de datos.
3. El sistema elimina la visita.

**Postcondiciones**: Se elimina la visita del sistema.

**Errores posibles**:
- 404 Not Found: No se encontró la visita.

**Endpoint relacionado**:
### DELETE /api/visits/{visitId}
_Elimina una visita registrada._

**Request:**



```json
{
  "visitId": 1
}
```


**Response:**



```json
{}
```