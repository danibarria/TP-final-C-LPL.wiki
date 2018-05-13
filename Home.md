# Welcome to the TP-final-C-LPL wiki!



## lista de funciones utiles

`int id_tabla(char *)`

recibe un puntero a caracteres (idealmente argv[2]), devuelve un numero si la cadena recibida pertenece a alguna tabla dentro de la base de datos. -1 en caso de error.

**utils.c / utils.h**
***
`int id_comando(char **)`

recibe un puntero de punteros a caracteres (idealmente argv) y evalua cual comando debe ejecutarse. -1 en caso de error.

**utils.c / utils.h**
***
