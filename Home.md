Welcome to the Practica_OCP wiki!

Resumen:

Se implementa el patrón de estrategia para mejorar la flexibilidad y extensibilidad del cálculo de impuestos. Este patrón permite agregar nuevas estrategias de cálculo de impuestos para diferentes países sin modificar el código existente.

Detalles:

* Se crea una interfaz ICountryTaxCalculatorStrategy que define el método CalculateTaxAmount.
* Se crean clases concretas para las estrategias de cálculo de impuestos para EE. UU., Reino Unido e India.
* Se modifica la clase Program para utilizar el patrón de estrategia para calcular el monto del impuesto.

Beneficios:
* Mayor flexibilidad para agregar nuevos países.
* Mayor extensibilidad para adaptar el cálculo de impuestos a diferentes necesidades.
* Mejor separación de responsabilidades entre el código del cliente y las estrategias de cálculo de impuestos.
* Código más fácil de mantener y comprender.