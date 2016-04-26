### Definicion Proxy 

> _Un proxy de una manera general es una clase que funciona como interfaz a otra cosa. El proxy podria tener una interfaz para cualquier cosa; como una conexion a red, poseer gran objeto en memoria, archivo, o algun otro recurso que sea costoso o imposible de duplicar. Un ejemplo conocido del patron proxy es un puntero de recuento de referencias de objeto._


![Patron Proxy](http://2.bp.blogspot.com/-_h43iToJzxU/T4EEMULJFJI/AAAAAAAAAcA/LoLCM6eG1HQ/s400/Proxy_example1%255B1%255D.gif)


### Cuenta con 3 elementos esenciales:

* Sujeto real: Realiza los objetivos del negocio, representada por Proxy
* Clase proxy: 
* Cliente: es el que realiza las peticiones para hacer el trabajo

Este patrón de diseño se utiliza en situaciones cuando:

1. La creación de objeto para un sujeto de clase real es costosa en términos de recursos y una creación de un objeto simple por parte de la clase del patrono Proxy puede resultar una opción mas barata. 
2. Surge la necesidad de que un objeto debe estar protegido de un uso directo por parte de sus clientes. 
3. Existe la necesidad de creación de un objeto para el sujeto real clase puede ser retrasada en un punto cuando realmente sea necesario 

Algunos ejemplos de la vida real son como el descrito por userpages de un patrón :
* Un sitio web donde la caché del Proxy puede determinar el conjunto de paginas web determinadas que son solicitadas con frecuencia para atender a las solicitudes de clientes. 
* Esto ayuda a evitar muchas peticiones recibiendo un golpe en el servidor y mejora en el rendimiento 
* El cuadro de mensaje que indica el estado de una operación de copia de archivo dando el progreso en términos de porcentaje completado 

   