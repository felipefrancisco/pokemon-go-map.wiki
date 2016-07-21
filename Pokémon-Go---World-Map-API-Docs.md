# Pokémon Go - World Map API Docs

## Request Types Defnition

Each endpoint receives a different type of request. The definition of each one of these types can be seen as follow:

---

### AuthRequest Definition
This request is received by the `/api/auth` endpoint.

`name : string`

Both user's first and last name.

`email : string`

Valid user's E-mail adress.

`id : string`

Both Facebook and Google+ authentication returns an user's social network id. This id is required by this request.

`accessToken : string`

Both Facebook and Google+ authentication returns an Access Token as result of the authentication proccess. This access token is required by this request.

`network : enum`

Accepts both `facebook` or `google`.

---

### MarkerRequest Definition
This request is received by the `/api/marker` endpoint.


`lat : float`

Marker Latitude.

`lng : float`

Marker Longitude.

`number : integer`

Pokémon number.

`token : string`

JSON web token.

`uuid : string`

Marker identifier.

---

### Endpoints

All endpoints require the `api_key` parameter as part of the request.

### Authentication
This endpoint authenticates an existing user and returns the json web token.
If the user don't exists, it attempts to create the user and a new token is generated right away.
```
# POST /api/auth
```
```
+ Request (application/x-www-form-urlencoded : AuthRequest)
name: 'Felipe Francisco'
email: 'felipefrancisco@outlook.com'
id: 6479865465
accessToken: 'naOIJHo82hioOIAOIJoieNKLANME...'
network: 'facebook'
```
```
+ Response 200 (application/json)
{
    token: "as0eXAiOiJKV1QiLCJhbGci..."
} 
```
---

### Add Marker
This endpoint add new markers on the map.

```
# POST /api/marker
```

```
+ Request (application/x-www-form-urlencoded : MarkerRequest)
lat: 53.32400392648013
lng: -6.224613189697266
number: 7
token: "sdasEADaJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiMSJ9.h1sfvPKYZ9I-2R..."
```

```
+ Response 200 (application/json)
{
    date: "Jul 12, 01:49:44",
    formated_number: "096",
    location: "U2FsdGVkX1+I3Rba31g+hh8PoJb7uuUpA+AvwrYuGqTs13NKG6sj4TWSIiJqimhbnYYDvZsYbKtA70gLqEG1cg==",
    number: 96,
    reports: 0,
    sights: 1,
    src: "http://www.pokemon-map.com/images/pokemon/96.png",
    uuid: "bfe133ca-e54f-4a87-a287-32698cebc2b2"
}

```

---

### Update Marker
This endpoint updates existing markers on the map.

```
# POST /api/marker
```

```
+ Request (application/x-www-form-urlencoded : MarkerRequest)
lat: 53.32400392648013
lng: -6.224613189697266
number: 7
token: "sdasEADaJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiMSJ9.h1sfvPKYZ9I-2R..."
uuid: "56fb4421-cb8e-4cff-8016-0ada4628437b"
```

```
+ Response 200 (application/json)
{
    date: "Jul 12, 01:49:44",
    formated_number: "096",
    location: "U2FsdGVkX1+I3Rba31g+hh8PoJb7uuUpA+AvwrYuGqTs13NKG6sj4TWSIiJqimhbnYYDvZsYbKtA70gLqEG1cg==",
    number: 96,
    reports: 0,
    sights: 1,
    src: "http://www.pokemon-map.com/images/pokemon/96.png",
    uuid: "bfe133ca-e54f-4a87-a287-32698cebc2b2"
}
```

---

### List Markers
This endpoint provides a list of all marker objects. No filtering is available as of now.

```
# GET /api/markers
```

```
+ Response 200 (application/json)
[
    {
        date: "Jul 12, 01:49:44",
        formated_number: "096",
        location: "U2FsdGVkX1+I3Rba31g+hh8PoJb7uuUpA+AvwrYuGqTs13NKG6sj4TWSIiJqimhbnYYDvZsYbKtA70gLqEG1cg==",
        number: 96,
        reports: 0,
        sights: 1,
        src: "http://www.pokemon-map.com/images/pokemon/96.png",
        uuid: "bfe133ca-e54f-4a87-a287-32698cebc2b2"
   } 
]
```