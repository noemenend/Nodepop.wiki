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

### Example:
`http://localhost:3000/api/v1/advertisements?precio=200-&start=2&sort=precio`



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
