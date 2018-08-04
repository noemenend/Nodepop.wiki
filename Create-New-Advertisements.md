[Home](https://github.com/noemenend/Nodepop/wiki)

### Create New Advertisement
The API allow create new adverts with these parameters:
* nombre: String (required)
* venta : Boolean (required)
* price : Numeric (required)
* foto: String (required)
* tags: tag that belongs to one of these categories ['Lifestyle', 'work', 'mobile', 'motor'] - required.

If one of these tags is missed on the request or contains an incorrect value the API will return an error in **JSON** format and the advert will not be created. If all was ok, the API return the advertisement created in **JSON** format

#### Example of creating an advert with Postman tool:




