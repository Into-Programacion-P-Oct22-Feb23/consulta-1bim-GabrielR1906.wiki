## If
Para usar esta condicional se debe escribir **if** y acompañarlo de una expresión lógica que será evaluada para revisar si se deben ejecutar las ordenes siguientes, y 2 puntos al final. Es decir, al llegar a esta expresión lógica se verificará si se cumple o no y será identificada como verdadera o falsa respectivamente, y dependiendo de eso se ejecutarán los pasos ingresados entro de la condicional. Si la expresión es verdadera, entonces se cumple, y si es falsa, entonces se pasará directamente al final del condicional, omitiendo todos los pasos ingresados dentro de esta. Por ejemplo:


    if 2 > 1:
        print("Si")


En un diagrama de flujo se puede representar de la siguiente manera:

![image](https://user-images.githubusercontent.com/115769618/204202287-8502bf61-62e2-4487-9d50-14475f853d1f.png)

## if...else...
Esta condicional es muy parecida a la mencionada anteriormente, pero con la diferencia de que en lugar de evaluar si la condiciones es verdadera o falsa y en caso de ververdadera ejecutar las lineas dentro del **if** o en caso de ser falsa terminar con la condicional. Esta pasará al else, que vnedría siendo una forma de decir *"si no"*. De tal modo en el que se evaluará si se cunple la condicional, y si no se cumple ejecutará las líenas que están dentro del **else**. Por ejemplo:


    if 2 > 1:
        print("Si")
    else:
        print("No")

En un diagrama de flujo se peude reprensentar de la siguiente manera:

![image](https://user-images.githubusercontent.com/115769618/204203709-9c6b9313-6d14-458e-80df-0aac5b3891ff.png)

## if...elif...else...
Esta condicional se empelea cuando se busca encadenar varias condiciones, de tal manera en la que lo primero que se hará dentro de la condicional será evaluar si es que se cumple la primera condición, y si se cumple entonces se ejecutará lo que esté dentro del **if**. Si no se cumple la primera condición, entonces se pasará directamente a evaluar la segunda, y en caso de que esta sí se cumpla, entonces se ejecutará lo que esté dentro del **elif**. Y en caso de que no se cumpla ninguna de estas 2 condiciones, se pasará entonces al **else**, ejecutando lo que se encuentre adentro.
Se pueden crear tantos **elif** como sea necesario, y el **else** es opcional y se ejecturá cuando no se cumplan las condiciones anteriores. Por ejemplo:

    edad = 18
    if edad >= 18 :
       print("Usted es mayor de edad")
    elif edad < 0 :
       print("No puede ser que usted aún no haya nacido")
    else :
       print("Usted es menor de edad aún")

En un diagrama de flujo se peude reprensentar de la siguiente manera:

![image](https://user-images.githubusercontent.com/115769618/204381494-47aff03f-f02a-4f08-9418-f435c84b39f6.png)
