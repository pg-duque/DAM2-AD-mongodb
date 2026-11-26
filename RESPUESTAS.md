## 1. Muestra todas las bases de datos disponibles

```js
show dbs

```

## 2. Selecciona la base de datos tienda

```js
use tienda
```

## 3. Lista todas sus collecciones

```js
show collections
```

## 4. Averigua cuántos documentos tiene cada colección

```js
db.productos.count()
db.clientes.count()
db.pedidos.count()
```

## 5. Muestra todos los productos registrados

```js
db.productos.find()
```

## 6. Obten un único producto

```js
db.productos.find({codigo: 'P006'})
```

## 7. Descubre qué categorías de productos existen.

```js
db.productos.distinct('categoria')
```

## 8. Muestra únicamente el nombre y el precio de todos los productos, sin mostrar su _id 

```js
db.productos.find({}, { _id: 0, nombre: 1, precio: 1 })
```
## 9. Busca todos los productos de informática

```js
db.productos.find({categoria: 'informatica'})
```
## 10. Encuentra los productos cuyo precio sea superior a 100

```js
db.productos.find({precio: { $gt: 100}})
```
## 11. Localiza los productos que cuestan entre 50€ y 100€

```js
db.productos.find({precio: { $gte: 50, $lte: 500 }})
```
## 12. Localiza los productos que no tienen stock

```js
db.productos.find({ stock: 0 })
```
## 13. Encuentra los productos con stock superior a 10 unidades y precio inferior a 100€

```js
db.productos.find({ stock: { $gte: 10 }, precio: { $gte: 0, $lte: 100 } })
```
## 14. Busca productos pertenecientes a las categorías audio o movil

```js
db.productos.find({ categoria: {$ne: informatica} })
```
## 15. Encuentra los productos que no pertenecen a la categoría informática. Esta no la sabía hacer sin IA

```js
db.productos.aggregate([{ $match: { categoriaId: { $ne: "CAT01" } } }])
```
## 16. Busca productos que cuesten menos de 30€ o tengan más de 50 unidades en stock

```js
db.productos.find({$or: [{ precio: { $lt: 30 } }, { stock: { $gt: 50 } } ]})
```
## 17. Encuentra productos cuyo precio sea superior a 100 €

```js
db.productos.find({ precio: { $gt: 100} })
```
## 18. Localiza todos los productos cuyo nombre contenga la palabra movil, sin distinguir mayúsculas de minúsculas

```js
db.productos.find({ nombre: { $regex: "movil"} })
```
## 19. Encuentra los productos que tienen el campo descuento

```js
db.productos.find({ descuento: { $exists: true } });
```
## 20. Busca los productos que no tienen descuento definido
```js
db.productos.find({ descuento: null });
```

## 21. Comprueba qué productos tienen el precio almacenado como número

```js
db.productos.find({ precio: { $type: "number" } })
```

## 22. Encuentra los productos cuyo precio de venta sea superior a su coste

```js
db.productos.find({ $expr: { $gt: ["$precioVenta", "$coste"] } });

```

## 23.

```js

```

## 24.

```js

```

## 25.

```js

```

## 26.

```js

```

## 27. 

```js

```

## 28.

```js

```

## 29.

```js

```

## 30.

```js

```
