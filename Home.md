% Carolina Nallely Mariño Moreta


# Cifrado Cesar

---

**Índice**
1. Qué es
2. Creación
3. Cómo funciona
4. Forma de uso
5. Bibliografía
6. Comentarios


---
# Qué es 

El cifrado César, también conocido como cifrado por desplazamiento, código de César o desplazamiento de César, es una de las técnicas de [cifrado](https://es.wikipedia.org/wiki/Cifrado_(criptograf%C3%ADa)) más simples y más usadas. Es un tipo de [cifrado por sustitución](https://es.wikipedia.org/wiki/Cifrado_por_sustituci%C3%B3n) en el que una letra en el texto original es reemplazada por otra letra que se encuentra un número fijo de posiciones más adelante en el [alfabeto](https://es.wikipedia.org/wiki/Alfabeto). Este método debe su nombre a [Julio César](https://es.wikipedia.org/wiki/Julio_C%C3%A9sar), que lo usaba para comunicarse con sus [generales](https://es.wikipedia.org/wiki/General).


![image](https://user-images.githubusercontent.com/103997859/169703723-d392e551-c676-441d-b5f8-ae5bd3970ba4.png)

 _Julio César_

---
# Creación


Para crear poder realizar la creación de un programa que pudiese funcionar como el [Cifrado César](https://es.wikipedia.org/wiki/Cifrado_C%C3%A9sar), tuvimos que hacer varios pasos.
- Primero utilizamos una herramienta para poder realizar el programa, en este caso, usamos [Visual Code](https://es.wikipedia.org/wiki/Visual_Studio_Code).  (Si hacéis clic [aquí](https://code.visualstudio.com/), podéis acceder a su página oficial para poder descargarlo.)
- Después, creamos un nuevo proyecto, en mi caso, un proyecto [Java](https://es.wikipedia.org/wiki/Java_(lenguaje_de_programaci%C3%B3n)).
- Una vez creamos el proyecto, lo siguiente es crear el código. Personalmente, lo que hice fue crear dos métodos, uno que es el de codificar mensaje, y otro que es el de descodificar.
    - El código que usé para el método de codificar fue el siguiente:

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
# Cómo funciona

---
# Forma de uso

---
# Bibliografía

---
# Comentarios