### Patron Command
<hr>

<b>Objetivo:</b>
<p>
tiene como objetivo transformar una consulta en un objeto,  facilitando operaciones como la 
anulación, la actualización de consultas y su seguimiento;
</p>

<p>
“Encapsular una petición como un objeto, de modo que puedan parametrizarse otros objetos con distintas peticiones o colas de peticiones y proporcionar soporte para realizar operaciones que puedan deshacerse”.
</p>

<b>Propósito:</b>
<p>Encapsula un mensaje como un objeto, con lo que permite gestionar colas o registro de mensaje y deshacer operaciones.
Soportar restaurar el estado a partir de un momento dado.
Ofrecer una interfaz común que permita invocar las acciones de forma uniforme y extender el sistema con nuevas acciones de forma más sencilla.</p>

<b>Aplicaciones</b>
<ul>
<li>Soportar el "deshacer".</li>
<li>Facilitar la parametrización de las acciones a realizar.</li>
<li>Independizar el momento de petición del de ejecución.</li>
<li>Implementar CallBacks, especificando que órdenes queremos que se ejecuten en ciertas situaciones de otras órdenes. Es decir, un parámetro de una orden puede ser otra orden a ejecutar.</li>
</ul>


<img src="https://upload.wikimedia.org/wikipedia/commons/8/8e/Command_Design_Pattern_Class_Diagram.png">

<ul>
<li>ICommand: interfaz que expone el método genérico (execute()).</li>
<li>CommandGenerico: implementa ICommand y posee una referencia al objeto cuyo método execute() tendrá que encapsular. Este objeto recibe el nombre de Receiver.</li>
<li>Receiver: como acabamos de decir, es el objeto que implementa la funcionalidad real. Alguno de sus métodos será encapsulado por ICommand.execute().</li>
<li>Invoker: clase encargada de invocar el método ICommand.execute(). Posee una referencia (o varias) a ICommand, y su método SetCommand le permite cambiar su funcionalidad en tiempo de ejecución. Ofrecerá también un método que invoque el método ICommand.Execute() que, a su vez, invocará Receiver.MetodoAEncapsular().</li>
</ul>

<b>Heroku App:</b>
<a href="http://commandpattern.herokuapp.com" target="_blank">Command Pattern</a>


