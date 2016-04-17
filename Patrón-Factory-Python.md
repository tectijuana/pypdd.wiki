Patrón de Diseño Factory en Python!
===================

#### <i class="icon-refresh"></i> Patrón de Diseño Factory Consiste:
En utilizar una clase constructora (al estilo del Abstract Factory) abstracta con unos cuantos métodos definidos y otro(s) abstracto(s): el dedicado a la construcción de objetos de un subtipo de un tipo determinado. Es una simplificación del Abstract Factory, en la que la clase abstracta tiene métodos concretos que usan algunos de los abstractos; según usemos una u otra hija de esta clase abstracta, tendremos uno u otro comportamiento.

#### <i class="icon-refresh"></i> Propósito:
>Definir una interfaz para la creación de un objeto, pero permitiendo a las subclases decidir de que clase instanciarlo. Permite, por tanto, que una clase difiera la instanciación en favor de sus subclases.

_________

#### <i class="icon-refresh"></i> Porque utilizar el Patrón de Diseño Factory:

>Una clase no puede anticipar el tipo de objeto que debe crear y quiere que sus subclases especifiquen dichos objetos.
>Hay clases que delegan responsabilidades en una o varias subclases. Una aplicación es grande y compleja y posee muchos patrones creacionales. 

#### <i class="icon-refresh"></i> Cuando utilizar el Patrón de Diseño Factory:
> - Cuando una clase no puede adelantar las clases de objetos que debe crear.
> - Cuando una clase pretende que sus subclases especifiquen los objetos que ella crea.
> - Cuando una clase delega su responsabilidad hacia una de entre varias subclases auxiliares y queremos tener - localizada a la subclase delegada.

_______

#### <i class="icon-refresh"></i> Ventajas:

> - Se gana en flexibilidad, pues crear los objetos dentro de una clase con un método es siempre más flexible que hacerlo directamente, debido a que se elimina la necesidad de atar nuestra aplicación unas clases de productos concretos.
> - Se facilitan futuras ampliaciones, puesto que se ofrece las subclases la posibilidad de proporcionar una versión extendida de un objeto, con sólo aplicar en los Productos la misma idea del método.
> - Se facilita, en cuanto a que se hace natural, la conexión entre jerarquías de clases paralelas, que son aquellas que se generan cuando una clase delega algunas de sus responsabilidades en una clase aparte. Ambas jerarquías de clases paralelas son creadas por un mismo cliente y el patrón  establece la relación entre parejas de subclases concretas en las mismas.

___________

#### <i class="icon-refresh"></i> Participantes del Patrón de Diseño Factory:

- **Producto:** Define la interfaz de los objetos que crea el método de fabricación.
- **ProductoConcreto:** Implementa la interfaz Producto.
- **Creador:** Declara el método de fabricación, el cual devuelve un objeto del tipo Producto. También puede definir una implementación predeterminada del método de fabricación que devuelve un objeto ProductoConcreto. Puede llamar al método de fabricación para crear un objeto Producto.
- **CreadorConcreto:** Redefine el método de fabricación para devolver una instancia de ProductoConcreto.

#### <i class="icon-refresh"></i> Diagrama UML:

![](https://upload.wikimedia.org/wikipedia/commons/8/8e/Factory_Method_UML_class_diagram.svg)

#### <i class="icon-refresh"></i> Codigo de Factory:

	class Person:
		def __init__(self):
			self.name = None
			self.gender = None
		def getName(self):
			return self.name
		def getGender(self):
			return self.gender
			
	class Male(Person):
		def __init__(self, name):
			print "Hello Mr." + name
			
	class Female(Person):
		def __init__(self, name):
			print "Hello Miss." + name
			
	class Factory:
		def getPerson(self, name, gender):
			if gender == 'M':
				return Male(name)
			if gender == 'F':
				return Female(name)

	if __name__ == '__main__':
		factory = Factory()
		person = factory.getPerson("Chetan", "M")

______

#### Link de Heroku Información: http://factory-python.herokuapp.com/
#### Link de Heroku Programa: http://factory-python.herokuapp.com/factory/