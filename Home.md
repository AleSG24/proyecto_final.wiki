Wiki del buscaminas!

# Resumen
Para este proyecto se buscó desarrollar un juego estilo buscaminas en el lenguaje C utilizando **SDL2** para desarrollar una interfaz gráfica atractiva para el usuario. Con el fin de desarrollar exitosamente este proyecto se optó por trabajar de manera modular para mantener el orden y las buenas prácticas, además, se utilizaron los conocimientos obtenidos durante el semestre en el curso de **Programación Bajo Plataformas Abiertas** con el propósito de desarrollar la lógica del buscaminas. 

# Introducción

El desafío en el desarrollo de este proyecto radica en el hecho de tener que aprender a utilizar una nueva biblioteca en especial una tan extensa como lo es SDL2. Además de esto, se debe señalar también la dificultad que genera el hecho de crear la lógica de las celdas, ya que las mismas deben detectar las minas cercanas e interactuar con el usuario de acuerdo a las reglas del buscaminas. 

## Objetivo General
- Desarrollar un juego de buscaminas clásico con casillas y minas definidas además de una interfaz gráfica desarrollado en C.
### Objetivos Específicos
- Utilizar los conocimientos adquiridos en el curso con el fin de desarrollar  la lógica del buscaminas clásico.  
- Mostrar una interfaz gráfica interactiva en la cual, además de lograrse jugar al buscaminas, aparezca el tiempo que se tarda resolviendo el juego.  
- Lograr una generación aleatoria automática de los mapas de buscaminas que tenga por defecto 10 minas en un tablero de 10 x 8. 

# Metodología
Se realizará un programa que cuente con 3 módulos entre los cuales están tablero, celdas y main. Estos modulos son los que se encargaran de dar la lógica al proyecto y ejecutar de la manera más adecuada posible los algoritmos necesarios para una jugabilidad óptima. Además de esto, las celdas se manejaran de la misma manera que con un array y se recorrerán, de ser necesario, utilizando for loops y while loops. 

# Implementación

### Tablero:
Este módulo se encargará de cargar la imagen de fondo del tablero y manejar las pantallas de victoria y de fin del juego. Además, en este se encontrará el cronómetro, el generador de ventana y el renderer para cargar las imágenes en pantalla. Es el modulo en el cual se implementan la gran mayor[ia de funciones de interfaz visual que brinda SDL2.

**Ejemplo del struct de tablero:**
```c
struct Tablero{
	SDL_Window *window;
	SDL_Renderer *renderer;
	SDL_Texture *background;
};
```
En este struct es donde se declaran las funciones de SDL2 que luego se implementan dentro del código para generar ventanas, texturas y renderizar imágenes y colores. 

### Celdas:
Este módulo es el más complejo de los 3 y en el se encuentra la lógica base del juego de buscaminas, es decir, las celdas. Con el fin de implementar de manera adecuada las celdas al buscaminas se optó por generar cada una individualmente con su hitbox propia, para ello se utilizaron structs. El struct de las celdas maneja si es una mina, si está marcada, si está descubierta y la cantidad de minas que tiene cerca. 

**Ejemplo del struct:**
```c
struct Celdas{
	int pos_fila;
	int pos_columna;
	bool es_mina;
	bool descubierta;
	bool marcada;
	int minas_cercanas;
	SDL_Rect hitbox;
	SDL_Texture *bandera;
	
	
};

```

**Para la detección de minas cercanas se optó por utilizar el siguiente algoritmo:**

```c
void minas_vecinas(){
    for (int fila = 0; fila < FILAS; fila++){
        for(int col = 0; col < COLUMNAS; col++){
            if (tablero[fila][col].es_mina) continue;

            int conteo = 0;
            for (int dy = -1; dy <= 1; dy++) {
                for (int dx = -1; dx <= 1; dx++) {
                    int ny = fila + dy;
                    int nx = col + dx;

                    if (nx >= 0 && nx < COLUMNAS && ny >= 0 &&
                        ny < FILAS) {
                        if (tablero[ny][nx].es_mina)
                            conteo++;
                    }
                }
            }

            tablero[fila][col].minas_cercanas = conteo;
        }
    }
}
```


Este algoritmo detecta las minas alrededor de la casilla que se encuentre analizando y para ello utiliza dy y dx que se mueven una unidad arriba, una unidad abajo y una unidad a la izquierda y a la derecha conforme se van atravesando las celdas.

### Main:
Este módulo se encarga de juntar los dos anteriores y utilizar sus funciones para generar un flujo adecuado en la ejecución de las mismas y dar una experiencia disfrutable a la persona que esté utilizando el programa. Este loop no contiene agregados de lógica importantes para el programa, simplemente contiene una función int main en la cual se corre un ciclo while que ejecuta las funciones clave que el buscaminas utiliza para funcionar. 

**Ejemplo del while:**

```c
while (true){
		SDL_Event event;
		while (SDL_PollEvent(&event)){
			switch(event.type){
				case SDL_QUIT:
					liberar_interfaz(&tablero, EXIT_SUCCESS);
					break;
				default:
					break;
			}
		}

		if (event.type == SDL_MOUSEBUTTONDOWN){
			detect_click(event.button.x, event.button.y, event.button.button);
		}

		SDL_RenderClear(tablero.renderer);

		
		SDL_RenderCopy(tablero.renderer, tablero.background, NULL, NULL);

		actualizar_temp();

		renderizar_celdas(tablero.renderer);

		check_color(tablero.renderer);

	//	check_mina(tablero.renderer); //esto era solamente para mostrar la aleatoriedad de las minas y la pantalla de victoria

		cargar_numeros(tablero.renderer);

		colocar_contador(tablero.renderer);

		colocar_temporizador(tablero.renderer);

		gameover_check(&tablero, tablero.renderer);

		check_ganador();
		
		texture_winner(&tablero, tablero.renderer);

	
	
		
		SDL_RenderPresent(tablero.renderer);
	

		
		SDL_Delay(16);
		
	}
	

	liberar_interfaz(&tablero, EXIT_SUCCESS);

	printf("BIEEEEEN\n");
	
	return 0;
}
```


# Conclusiones:

- SDL2 es una herramienta sumamente útil para desarrollar aplicaciones interactivas como un juego de buscaminas, esto debido a la facilidad de creación de texturas, ventanas, hitbox, renderizado, entre otras funciones determinantes en la creación de un entorno agradable a la vista e interactivo para el usuario. 
- Los conocimientos adquiridos en el curso fueron de gran ayuda a la hora de realizar la lógica basada en arrays de las celdas del buscaminas.
- El lenguaje C brinda una versatilidad incomparable en el manejo de recursos a la hora de desarrollar un programa.

# Recomendaciones:

- Es recomendable tener un conocimiento previo de la librería SDL2 antes de desarrollar un aplicación con interfaz gráfica interactiva en C.
- A pesar de que es posible desarrollar juegos en C, no es el lenguaje más recomendable para este fin debido a su falta de librerías útiles si se compara con otros lenguajes dedicados a este fin.

# Referencias

- SDL2 - Simple DirectMedia Layer. [https://www.libsdl.org/](https://www.libsdl.org/)
 











