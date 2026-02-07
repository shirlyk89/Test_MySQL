# Libreria del mundo de sofia 

## Explicacion diseño de base de datos

## Para esta base de datos se encontraron las entidades: libro, autor, cliente, pedido, transaccion, y registro_libro. Estas estan relacionadas de la siguiente forma:

## Libro - Autor: Las entidades tienen una relacion de muchos a muchos (N:M) porque un libro puede ser escrito por muchos autores y un autor puede escribir muchos libros, por lo tanto se crea la entidad *registro_autor-libro* que haga cumplir la 4FN. Y su relacion con  es de (1:N) porque un libro puede tener muchos registro hechos por difrentes autores pero el registro pertenece a un unico libro con ISBN, y un autor puede tener muchos registros pero un resgistro pertenece a un autor.

## libro - pedido: La relacion entre estas dos entidades es de (1:N) porque un libro puede estar en un pedido porque su ISBN es unico pero en un pedido pueden haber muchos libros.

## cliente - pedido: Las entidades estan relacionadas de (0:N) porque puede que el cliente este registrado pero tenga de 0 a muchos pedidos, y un pedido pertenece a un cliente.

## pedido - transaccion: La relacion es de (1:1) porque en un pedido se puede hacer por un tipo de transaccion y una transaccion puede haberse realizado por un pedido especifico. Y al ser una relacion de uno a uno se añade un nuevo campo, el cual se agrego en la entidad pedido *metodo_pago* como foreign key de transaccion

## se decidio crear un id para la tabla de cliente, autor y libro; y codigo para la tabla transaccion con el fin de establecer una primary key en cada entidad y hacer mas rapida su busqueda 

## se restringio el metodo para eliminar los campos en las foreign key *on delete restrict* en las entidades pedido: id_libro, id_cliente, metodo_pago; y registro_autor-libro: id_libro, id_autor. 