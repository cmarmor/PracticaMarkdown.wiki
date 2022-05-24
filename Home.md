% Carolina Nallely Mariño Moreta 

% Explicación Cifrado César 

% 24 de mayo de 2022, Madrid

# Cifrado Cesar

---

**Índice**
1. Qué es
2. Creación
3. Cómo funciona
   * Ejemplos
4. Bibliografía


---
## Qué es 

El cifrado César, también conocido como cifrado por desplazamiento, código de César o desplazamiento de César, es una de las técnicas de [cifrado](https://es.wikipedia.org/wiki/Cifrado_(criptograf%C3%ADa)) más simples y más usadas. Es un tipo de [cifrado por sustitución](https://es.wikipedia.org/wiki/Cifrado_por_sustituci%C3%B3n) en el que una letra en el texto original es reemplazada por otra letra que se encuentra un número fijo de posiciones más adelante en el [alfabeto](https://es.wikipedia.org/wiki/Alfabeto). Este método debe su nombre a [Julio César](https://es.wikipedia.org/wiki/Julio_C%C3%A9sar), que lo usaba para comunicarse con sus [generales](https://es.wikipedia.org/wiki/General).

<!-- Imagen de Julio César -->

![image](https://user-images.githubusercontent.com/103997859/169703723-d392e551-c676-441d-b5f8-ae5bd3970ba4.png)

 _Julio César_

---
## Creación


Para crear poder realizar la creación de un programa que pudiese funcionar como el [Cifrado César](https://es.wikipedia.org/wiki/Cifrado_C%C3%A9sar), tuvimos que hacer varios pasos.

<!-- Lista de pasos para realizar el programa -->

- Primero utilizamos una herramienta para poder realizar el programa, en este caso, usamos [Visual Code](https://es.wikipedia.org/wiki/Visual_Studio_Code).  (Si hacéis clic [aquí](https://code.visualstudio.com/), podéis acceder a su página oficial para poder descargarlo.)
- Después, creamos un nuevo proyecto, en mi caso, un proyecto [Java](https://es.wikipedia.org/wiki/Java_(lenguaje_de_programaci%C3%B3n)).
- Una vez creamos el proyecto, lo siguiente es crear el código. Personalmente, lo que hice fue crear dos métodos, uno que es el de codificar mensaje, y otro que es el de descodificar.
     - El código que usé para el método de codificar fue el siguiente:

       <!-- Programa para codificar -->

       ~~~
       public static StringBuilder codificar(String mensaje, int clave) {
        StringBuilder mensaje_codificado=new StringBuilder();
        char [] abecedario= {'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'ñ', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z'};
        char [] mensaje_char= mensaje.toCharArray();
        char var;
        for (int i = 0; i < mensaje_char.length; i++) {
            if(mensaje_char[i]==' '){
                mensaje_codificado.append(' ');
            }
            for (int j = 0; j < abecedario.length; j++) {
                if(mensaje_char[i]==abecedario[j]){
                    if(j+clave>abecedario.length){
                        var=abecedario[clave-(27-j)];
                        mensaje_codificado.append(var);
                    }
                    else{
                        var=abecedario[j+clave];
                        mensaje_codificado.append(var); 
                    }                               
                }
            }
        }
        return mensaje_codificado;
    }


    
    - El código que usé para el método de codificar fue el siguiente:

       <!-- Programa para descodificar -->

       ~~~
       public static StringBuilder descodificar(String mensaje2, int clave2) {
        StringBuilder mensaje_descodificado=new StringBuilder();
        char [] abecedario= {'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'ñ', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z'};
        char [] mensaje_char= mensaje2.toCharArray();
        char var;
        for (int i = 0; i < mensaje_char.length; i++) {
            if(mensaje_char[i]==' '){
                mensaje_descodificado.append(' ');}
            for (int j = 0; j < abecedario.length; j++) {
                if(mensaje_char[i]==abecedario[j]){
                    if(j-clave2<0){
                        var=abecedario[27-(clave2-j)];
                        mensaje_descodificado.append(var);
                    }
                    else{
                        var=abecedario[j-clave2];
                        mensaje_descodificado.append(var);
                    }
                    
                }
            }
        }
        return mensaje_descodificado;
    }



- Finalmente, construí un programa principal basado en un menú para poder escoger entre codificar o descodificar. El programa es el siguiente:

<!--Programa principal -->

       ~~~
       public static void main(String[] args) throws Exception {
        try (Scanner scanner = new Scanner(System.in)) {
            //Creamos un buelanos para poder usar el while
            boolean salir = false;
            int opcion; //Guardaremos la opcion del usuario
                    
            while(!salir){
                System.out.println("¿Qué desea hacer? ");
                System.out.println("  1. Opcion 1 Codificar un mensaje");
                System.out.println("  2. Opcion 2 descodificar un mensaje");
                System.out.println("  3. Salir");
                
                System.out.println("Escribe una de las opciones");
                opcion = scanner.nextInt();
                
                switch(opcion){
                    case 1:
                        //Codificar
                        System.out.println("Introduzca en mensaje que desea codificar: ");
                        Scanner sr=new Scanner(System.in);
                        String mensaje=sr.nextLine();
                        System.out.println("Introduzca la clave: ");
                        Scanner sr2= new Scanner(System.in);
                        int clave=sr2.nextInt();

                        StringBuilder texto=codificar(mensaje, clave);
                        System.out.println(texto);
                        break;
                    case 2:
                        //Descodificar
                        System.out.println("Introduzca en mensaje que desea descodificar: ");
                        Scanner srt=new Scanner(System.in);
                        String mensaje2=srt.nextLine();
                        System.out.println("Introduzca la clave: ");
                        Scanner srt2= new Scanner(System.in);
                        int clave2=srt2.nextInt();

                        StringBuilder texto2=descodificar(mensaje2, clave2);
                        System.out.println(texto2);
                        break;
                    case 3:
                        //Salir
                        salir=true;
                        break;
                    default:
                        System.out.println("Solo números entre 1 y 3");
                }
            }
        }
    }





---
## Cómo funciona

Una vez tenemos el código, lo que hacemos es ejecutarlo, os haré una demostración de como debería de funcionar.

Al ejecutarlo os debería de salir lo siguiente:

<!-- Imagen captura de pantalla -->

![image](https://user-images.githubusercontent.com/103997859/169713065-09ebe5d0-63d5-4ae8-b24a-604460e2cdf5.png)

Ese es el menú que hemos creado anteriormente en nuestro programa principal. Como veis tenemos una primera opción que es la de codificar un mensaje, una segunda opción que sería descodificar un mensaje y la última opción que sería para terminar el programa.

En este ejemplo he decidido codificar la frase "Buenos días"

<!-- Imagen captura de pantalla -->

![image](https://user-images.githubusercontent.com/103997859/169713108-ec896114-a935-4ca0-8709-187c74bcbf9e.png)

Y como veis, el programa os preguntará una clave, yo he puesto 4 y os codificará e mensaje.

Para descodificar el mensaje, solo tenéis que seleccionar la opción 2, introducir el mensaje y la clave.

<!-- Imagen captura de pantalla -->

![image](https://user-images.githubusercontent.com/103997859/169712991-a81d20b5-f967-4bda-82ea-d7536d2a40f0.png)

Y para finalizar el programa solo seleccionáis la opción 3.

<!-- Imagen captura de pantalla -->

![image](https://user-images.githubusercontent.com/103997859/169713024-b9c761ca-bd76-43ba-83d8-262f44f1764b.png)


---
### Ejemplos


Aquí podemos ver algunos ejemplos: 

| Palabra | Clave | Opción | Resultado |
|---------|-------|--------|-----------|
|  Casa   |   3   |Codificar|   Fdvd   |
|Ambulancia|  13  |Codificar|Nyñhxnzoun|
|Oijpbikpwu|  8   |Descodificar|Habitación|
| Robkny  |  10   |Descodificar|Cifrado|
| Oikmsq  |   4   |Descodificar|Legión|



---
## Bibliografía

[Cifrado cesar](https://es.wikipedia.org/wiki/Cifrado_C%C3%A9sar)

[Julio César](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.biografiasyvidas.com%2Fmonografia%2Fjulio_cesar%2F&psig=AOvVaw0QBJ86-yKD35qo5wWgOIXJ&ust=1653320420828000&source=images&cd=vfe&ved=2ahUKEwjkiKvUuPP3AhWgYPEDHdbjCtAQr4kDegUIARDbAQ)

[Visual Studio Code](https://code.visualstudio.com/)

[Referencia de como usar Markdown](https://markdown.es/sintaxis-markdown/)

