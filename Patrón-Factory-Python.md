Patrón de Diseño Factory en Python!
===================

#### <i class="icon-refresh"></i> Patrón de Diseño Factory Consiste:
En utilizar una clase constructora (al estilo del Abstract Factory) abstracta con unos cuantos métodos definidos y otro(s) abstracto(s): el dedicado a la construcción de objetos de un subtipo de un tipo determinado. Es una simplificación del Abstract Factory, en la que la clase abstracta tiene métodos concretos que usan algunos de los abstractos; según usemos una u otra hija de esta clase abstracta, tendremos uno u otro comportamiento.

#### <i class="icon-refresh"></i> Porque utilizar el Patrón de Diseño Factory:

> Una clase no sabe qué tipo de objeto se debe crear a petición de un usuario
>Usted quiere construir una asociación entre esta clase extensible crear y clases correspondientes a los objetos que se supone que debe crear.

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
