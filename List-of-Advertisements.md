[Home](https://github.com/noemenend/Nodepop/wiki)

### List of Advertisements
    Result: List of advertisements paginated that meet the filter criteria specificated in the request.

**URL** : /api/v1/anuncios

**Method**: GET

**Parameters**:

    start: optional, 0 by default
    limit: optional, null by default. If this parameter is not specificated in the request, the api will return 20    
            elements in each call.
    sort: sort=precio, by example, return the ads list ordered by price.
    venta: true/false, optional
    precio: optional,
        precio=10-50: Adverts which price is >= 10 y <= 50
        precio=10-: Adverts which price is >= 10
        precio=10: Adverts which price is = 10
        precio=-50: Adverts which price is <= 50
    nombre: filter by ads name , optional. The api will return all adverts from the collection which name starts by  
            the value of the parameter.
    tag: optional, tag=mobile returns all adverts that contain this tag.
    includeTotal: optional, provides all records in the collection that meet the entry criteria. If no limit is specified, it would return an additional total attribute with the number of total records.

### Example:
`http://localhost:3000/api/v1/advertisements?precio=200-&start=2&sort=precio`
`success	true
number	2
result	
0	
foto	"http://localhost:3000/images/anuncios/moto.jpeg"
tags	
0	"lifestyle"
1	"motor"
_id	"5b5abba89bad1d32c4125a61"
nombre	"Motocicleta Scooter Roja"
venta	true
precio	567.45
__v	0
1	
foto	"http://localhost:3000/images/anuncios/van.jpeg"
tags	
0	"lifestyle"
1	"motor"
_id	"5b5abba89bad1d32c4125a65"
nombre	"Volkswagen van"
venta	false
precio	4500
__v	0`