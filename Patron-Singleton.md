**Singleton**
La idea del patrón Singleton es proveer un mecanismo para limitar el número de instancias de una clase. Por lo tanto el mismo objeto es siempre compartido por distintas partes del código. Puede ser visto como una solución más elegante para una variable global porque los datos son abstraídos por detrás de la interfaz que publica la clase singleton.
Dicho de otra manera, esta patrón busca garantizar que una clase sólo tenga una instancia y proporcionar un punto de acceso global a ella.

**Usaremos este patrón cuando:**
* Debe haber exactamente una instancia de una clase y deba ser accesible a los clientes desde un punto de acceso conocido.
* Se requiere de un acceso estandarizado y conocido públicamente.

**Diagrama UML**

<img src="https://o3xajq-sn3302.files.1drv.com/y3mAbQ_PmS3cCKvaE7KR8tHrD35CBogoLBMjv-TWutn8d1kptaQrLEbFHvuBALPhsNxaZMz08hEBeFTEHgoC2MrW0_nQZ0POf0z_pxL-fILqQQnU9Vc4S257CQALr2uJAQ0wIaBapIT7VWCgDgzmdm96hO0haK_GLj41Sp_o_vQjIM?width=177&height=154&cropmode=none" width="177" height="154" />

En el diagrama, la clase que es Singleton define una instancia para que los clientes puedan accederla. Esta instancia es accedida mediante un método de clase.
Los clientes (quienes quieren acceder a la clase Singleton) acceden a la única instancia mediante un método llamado getInstance().

