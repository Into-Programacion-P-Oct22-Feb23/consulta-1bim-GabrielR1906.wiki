Para ingresar datos por teclado usando Python, se debe usar **input()** que permite el ingreso de texto a través del teclado. De modo en que cuando el programa llegue a esa parte, se quede esperando a que el usuario escriba algo y luego presione la tecla **enter**

    print("¿Cuál es tu nombre?")
 
    nombre = input()


**input()**  hará que los datos ingresados sean de tipo cadena, si se quiere ingresar datos de tipo numérico se deberá escribir de la siguiente manera **int(input())** Pero esto solo funcionará con los números enteros.

    print("¿Cuántos años tienes?")

    edad = int(input())


Si lo que se desea es ingresar datos de tipo decimal, se lo deberá escribir de la siguiente forma: **float(input())**

    print("¿Cuánto mides?")

    estatura = float(input())


En el caso de que se ingrese texto dentro de la función **int(imput())** o **float(input())** se producirá un error. Si se ingresan número decimales dentro de la función **int(input())** se producirá un error, peros i se ingresan numeros enteros dentro de la función **float(input())** no habrá ningún error, pero el número se mostrará con decimales. Y en caso de que ingresemos números dentro de la función **input()** se las guardará como datos de tipo cadena y en caso de que se llegue a realizar una operación con dichos datos aparecerá un error.