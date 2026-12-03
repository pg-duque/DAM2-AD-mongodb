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
db.productos.find({ descuento: { $exists: true } })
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
db.productos.find({ $expr: { $gt: ["$precioVenta", "$coste"] } })

```

## 23. Ordena los productos del más barato al más caro.

```js
db.productos.find().sort({ precio: 1 })
```

## 24. Obtén los tres productos más caros.

```js
db.productos.find().sort({ precio: -1 }).limit(3)
```

## 25. Muestra los tres productos más baratos que tengan stock.

```js
db.productos.find({ stock: { $gt: 0 } })
    .sort({ precio: 1 }).limit(3)
```

## 26. Implementa una paginación que muestre tres productos por página, ordenados por _id. Obtén las páginas 1, 2 y 3.

### Pagina 1

```js
db.productos.find().sort({ _id: 1 }).skip(0).limit(3)
```

### Pagina 2

```js
db.productos.find().sort({ _id: 1 }).skip(3).limit(3)
```

### Pagina 3

```js
db.productos.find().sort({ _id: 1 }).skip(6).limit(3)
```

## 27. Inserta un producto nuevo con código, nombre, categoría, precio, coste, stock y etiquetas.

```js
db.productos.insertOne({
    codigo: "P777",
    nombre: "Teclado",
    categoria: "informatica",
    precio: 40,
    coste: 20,
    stock: 10,
    etiquetas: ["gaming", "oficina"]
})
```

## 28. Inserta cinco productos adicionales en una única operación.

```js
db.productos.insertMany([
    {
        codigo: "P778",
        nombre: "Ratón",
        categoria: "informatica",
        precio: 25,
        coste: 10,
        stock: 15,
        etiquetas: ["gaming"]
    },
    {
        codigo: "P779",
        nombre: "Auriculares",
        categoria: "audio",
        precio: 60,
        coste: 30,
        stock: 8,
        etiquetas: ["musica"]
    },
    {
        codigo: "P780",
        nombre: "Móvil",
        categoria: "movil",
        precio: 300,
        coste: 200,
        stock: 5,
        etiquetas: ["tecnologia"]
    },
    {
        codigo: "P781",
        nombre: "Altavoz",
        categoria: "audio",
        precio: 80,
        coste: 45,
        stock: 0,
        etiquetas: ["musica", "bluetooth"]
    },
    {
        codigo: "P782",
        nombre: "Monitor",
        categoria: "informatica",
        precio: 150,
        coste: 90,
        stock: 12,
        etiquetas: ["gaming", "oficina"]
    }
])
```

## 29. Cambia el precio de uno de los productos insertados.

```js
db.productos.updateOne(
    { codigo: "P777" },
    { $set: { precio: 45 } }
)
```

## 30. Incrementa en 20 unidades su stock.

```js
db.productos.updateOne(
    { codigo: "P777" },
    { $inc: { stock: 20 } }
)
```

## 31. Reduce el precio de todos los productos de una categoría multiplicándolo por 0.9.

```js
db.productos.updateMany(
    { categoria: "informatica" },
    { $mul: { precio: 0.9 } }
)
```

## 32. Añade un campo activo con valor true a todos los productos.

```js
db.productos.updateMany(
  {},
  {
        $set: {
        activo: true
    }
  }
)
```

## 33. Cambia el nombre del campo activo por disponible.

```js
db.productos.updateMany(
    {},
    {
        $rename: {
            activo:"disponible"
        }
    }
)
```

## 34. Elimina el campo disponible de un producto.

```js
db.productos.updateOne(
    { codigo: "P777"},
    { $unset: {disponible: ""}}
)
```

## 35. Realiza una operación upsert sobre un producto con código P999: si existe, actualízalo; si no, insértalo.

```js
db.productos.updateOne(
    { codigo: "P999" },
    {
        $set: {
            nombre: "Webcam",
            categoria: "informatica",
            precio: 50,
            coste: 25,
            stock: 10,
            etiquetas: ["oficina"]
        }
    },
    { upsert: true }
)
```
## 36. Sustituye completamente uno de los documentos de prueba, conservando su _id.

```js
db.productos.replaceOne(
    {codigo: "P001"},
    {
        codigo: "P001",
        nombre: "Ratón inalámbrico",
        categoria: "informatica",
        precio: 35,
        coste: 15,
        stock: 20,
        etiquetas: ["oficina", "inalambrico"]
    }
)
```

## 37. Elimina un producto concreto utilizando su código.

```js
db.productos.deleteOne(
    { codigo: "P001"}
)
```

## 38. Elimina todos los productos de prueba cuyo stock sea cero.

```js
db.productos.deleteMany(
    {stock: 0}
)
```

## 39. Crea una colección temporal, inserta varios documentos y vacíala sin eliminar la colección.

```js
db.createCollection("temporal")

db.temporal.insertMany([
    {nombre: "TemporalUno"},
    {nombre: "TemporalDos"}
])

db.temporal.deleteMany({})
```

## 40. Elimina completamente la colección temporal.

```js
db.temporal.drop()
```

## 41. Busca todos los productos que tengan la etiqueta gaming.

```js
db.productos.find({ etiquetas: "gaming" })
```

## 42. Encuentra productos que tengan simultáneamente las etiquetas gaming y oficina.

```js
db.productos.find(
    {
        etiquetas: { $all: ["gaming", "oficina"] }
    }
)
```

## 43. Busca productos que tengan exactamente dos etiquetas.

```js
db.productos.find(
    {
        etiquetas: {$size: 2}
    }
)
```

## 44. Añade una etiqueta destacado a un producto.

```js
db.productos.updateOne(
    {
        codigo: "P780"
    },
    { $push: { etiquetas: "destacado"}}
)
```

## 45. Intenta añadir de nuevo destacado, evitando duplicados.

```js
db.productos.updateOne(
    {
        codigo: "P780"
    },
    {
        $addToSet: { etiquetas: "destacado"}
    }
)
```

## 46. Elimina la etiqueta destacado.

```js
db.productos.updateMany(
    {},
    { $pull: {etiquetas: "destacado"}}
)
```

## 47. Añade varias etiquetas en una única operación.

```js
db.productos.updateMany(
  {},
  { $addToSet:
    { etiquetas: {
        $each: ["oferta", "tecnologia"]
        }
    }
  }
)

```

## 48. Añade al producto P001 dos valoraciones, cada una con usuario y nota.

```js
db.productos.updateOne(
    { codigo: "P780" },
    {
        $set: {
            valoraciones:
                [
                    { usuario: "ana", nota: 6 },
                    { usuario: "juan", nota: 5 }
                ]
        }
    }
)

```

## 49. Busca productos con alguna valoración de nota igual o superior a 4.

```js
db.productos.find(
    {
    "valoraciones.nota": {
            $gte: 4
        }
    }
)
```

## 50. Busca productos que tengan una valoración realizada por ana con nota superior o igual a 4, asegurándote de que ambas condiciones se cumplen en la misma valoración.

```js
db.productos.find(
    {
        valoraciones: {
            $elemMatch: {
                usuario: 'ana', nota: {
                    $gte: 4
                }
            }
        }
    }
)
```

## 51. Modifica la nota de una valoración concreta dentro del array

```js
db.productos.updateOne(
    { codigo: "P001", "valoraciones.usuario": "ana" },
    { $set: { "valoraciones.$.nota": 5 } }
)
```

## 52. Incrementa en una unidad las notas de todas las valoraciones de un producto de prueba, sin superar el valor máximo permitido que hayas establecido.

```js
db.productos.updateOne(
    { codigo: "P001" },
    { $inc: { "valoraciones.$[valoracion].nota": 1 } },
    {
        arrayFilters: [
            { "valoracion.nota": { $gte: 0, $lte: 4 } }
        ]
    }
)
```

## 53. Calcula el número de productos, el precio medio y el stock total de cada categoría.

```js
db.productos.aggregate([
    {
        $group: {
            _id: "$categoria",
            numeroProductos: { $sum: 1 },
            precioMedio: { $avg: "$precio" },
            stockTotal: { $sum: "$stock" }
        }
    }
])
```

## 54. Obtén el precio máximo y mínimo de cada categoría.

```js
db.productos.aggregate([
    {
        $group: {
            _id: "$categoria",
            precioMaximo: { $max: "$precio" },
            precioMinimo: { $min: "$precio" }
        }
    }
])
```

## 55. Calcula el margen de beneficio de cada producto (precio - coste).

```js
db.productos.aggregate([
    {
        $project: {
            _id: 0,
            nombre: 1,
            precio: 1,
            coste: 1,
            margen: { $subtract: ["$precio", "$coste"] }
        }
    }
])
```

## 56. Calcula el valor total del inventario por categoría (precio × stock).

```js
db.productos.aggregate([
    {
        $group: {
            _id: "$categoria",
            valorInventario: {
                $sum: { $multiply: ["$precio", "$stock"] }
            }
        }
    }
])
```

## 57. Ordena las categorías según su precio medio, de mayor a menor.

```js
db.productos.aggregate([
    {
        $group: {
            _id: "$categoria",
            precioMedio: { $avg: "$precio" }
        }
    },
    { $sort: { precioMedio: -1 } }
])
```

## 58. Obtén una lista de los nombres de los productos agrupados por categoría.

```js
db.productos.aggregate([
    {
        $group: {
            _id: "$categoria",
            productos: { $push: "$nombre" }
        }
    }
])
```

## 59. Descubre qué etiquetas son las más utilizadas.

```js
db.productos.aggregate([
    { $unwind: "$etiquetas" },
    {
        $group: {
            _id: "$etiquetas",
            veces: { $sum: 1 }
        }
    },
    { $sort: { veces: -1 } }
])
```

## 60. Genera un informe que incluya, en una única consulta:
### El número total de productos.
### Las estadísticas de productos por categoría.
### La cantidad de productos en los intervalos de precio 0–50 €, 50–200 € y 200 € o más.

```js

```

## 61. Muestra cada pedido junto con los datos del cliente que lo realizó.

```js

```

## 62. Obtén todos los pedidos de Ana, mostrando también la información del cliente.

```js

```

## 63. Muestra cada línea de pedido junto con el nombre del producto, su precio, la cantidad solicitada y el importe total de esa línea (precio × cantidad).

```js

```

## 64. Obtén los cinco clientes que más dinero han gastado en pedidos no cancelados, mostrando su nombre y el importe total gastado.

```js

```

## 65. Consulta los índices existentes en productos. Ejecuta una búsqueda por categoría y examina su plan de ejecución utilizando explain("executionStats").

```js

```

## 66. Crea un índice compuesto sobre categoria y precio. Ejecuta una consulta que filtre por categoría y ordene por precio. Compara el plan de ejecución antes y después de crear el índice.

```js

```

## 67. Crea un índice único sobre codigo e intenta insertar un producto con un código duplicado. Explica qué ocurre.

```js

```

## 68. Crea una colección usuarios con las siguientes reglas de validación:
### nombre: obligatorio y de tipo texto.
### email: obligatorio y de tipo texto.
### edad: número entre 0 y 120.
### rol: únicamente puede ser alumno o profesor.

```js

```

## 69. Comprueba las reglas de validación:
### Intenta insertar un usuario sin email.
### Intenta insertar un usuario con edad fuera del intervalo permitido.
### Intenta insertar un usuario con un rol no permitido.
### Inserta un usuario válido.
### Comprueba qué operaciones se han realizado correctamente y cuáles han fallado.

```js

```

## 70. Modifica la validación mediante collMod para añadir el campo obligatorio activo de tipo booleano. Comprueba que la nueva restricción funciona.

```js

```