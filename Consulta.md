## JUnit
JUnit se trata de un Framework Open Source para la automatización de las pruebas (tanto unitarias, como de integración) en los proyectos Software. El framework provee al usuario de herramientas, clases y métodos que le facilitan la tarea de realizar pruebas en su sistema y así asegurar su consistencia y funcionalidad.


Ejemplo 
clase principal
```
package paqueteuno
	public class Operaciones{

		public static int suma(int num1,int num2){
			return num1 + num2;
		}
		
		public static int resta(int num1, int num2){
			return num1 - num2;
		} 
	}

```

clase test

```
package paqueteuno;

import static org.junit.Assert.*;

public class OperacionesTest {
	@Test
	public void testSuma(){
		int resultado = Operaciones.suma(2,3);
		int esperado = 5;
		assertEquals(esperado,resultado)
	}

	@Test
	public void testResta(){
		int resultado = Calculadora.resta(3,2);
		int esperado = 1;
	}
} 
```

En este ejemplo la prueba unitaria arrojara todo como correcto


**Nota**
Si se escribe una llamada a ```fail()``` dentro del test automaticamente la prueba fallara