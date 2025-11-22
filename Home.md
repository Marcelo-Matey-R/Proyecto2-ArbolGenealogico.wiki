# 1. Introducción:
Los ingenieros hoy en día se enfrentan a diferentes retos que buscan resolver problemáticas reales con las que lidiamos todos los días. Para ello se necesita creatividad para crear programas capaces de atender esas necesidades. Parte de este trabajo consiste en abstraer la problemática y llevarla a un entorno de programación, lo que obliga a innovar en las formas de almacenar datos de manera eficiente y óptima según el problema. Un ejemplo claro es la geolocalización, donde para facilitar cálculos y procesos (como encontrar la distancia más corta o ubicar lugares) se utilizan grafos como estructura de datos.

En este proyecto se trabaja precisamente con ese tipo de ideas. Se busca representar información familiar y geográfica usando estructuras que permitan organizar datos de forma clara y útil. El árbol genealógico sirve para mostrar cómo se conectan los miembros de una familia, siguiendo un orden lógico de padres, hijos y descendientes. Esto permite entender la estructura del linaje sin complicaciones, aprovechando la manera en que los árboles modelan relaciones jerárquicas.

Por otro lado, el análisis geográfico se realiza utilizando un único grafo, el cual concentra toda la información relacionada con las coordenadas de cada familiar. Esto permite centralizar los cálculos de distancia, encontrar quién vive más cerca o más lejos y mantener un modelo simple pero eficiente que facilita todos los recorridos y procesos necesarios. Al tener un solo grafo, la aplicación evita duplicación de datos y simplifica la lógica interna del sistema.

Además, al combinar estos datos geográficos con un mapa interactivo, la información deja de ser solo números y se vuelve visual e intuitiva. El usuario puede ver dónde vive cada persona, seleccionar fotos y obtener datos relevantes sin dificultad.

En conjunto, estas estructuras de datos permiten construir una aplicación que no solo almacena información, sino que la presenta de una manera coherente, útil y fácil de entender. A lo largo del proyecto se integran conceptos de algoritmos, programación orientada a objetos, visualización y análisis de datos, demostrando cómo las estructuras correctas pueden transformar problemas reales en soluciones funcionales y claras.

***

## 1.1. Objetivos:
### 1.1.1. Objetivo General:
* Implementar árboles y grafos mediante una aplicación de árbol genealógico en C#. 
### 1.1.2. Objetivos específicos:
* Modelar el linaje familiar como árbol y grafo coherentes.
* Gestionar los datos esenciales de cada integrante del árbol genealógico.
* Visualizar y analizar la red familiar en un mapa, incluyendo distancias, proximidad y direcciones geográficas. 

***



# 2. Diagramas:
## 2.1. Diagrama de arquitectura:
<img width="1600" height="485" alt="image" src="https://github.com/user-attachments/assets/29c88996-2bc6-47e6-a01f-6d8ec6f79b46" />


## 2.2. Diagrama de clases:
<img width="2908" height="2103" alt="image" src="https://github.com/user-attachments/assets/4185c985-695a-48b0-a1c5-5923447e8aab" />

***



# 3. Aprendizaje aplicado en la vida académica:
Este proyecto nos permitió ver cómo los conceptos que se enseñan en el curso dejan de ser teoría y se convierten en herramientas reales para resolver problemas. Trabajar con árboles y grafos no fue solo implementar estructuras de datos, sino aprender a elegirlas, adaptarlas y usarlas de forma que realmente aportaran a la solución. Entendimos mejor la importancia de abstraer un problema, modelarlo y transformarlo en algo que una computadora pueda procesar de manera eficiente.

Además, tuvimos que integrar lógica, interfaz gráfica y organización de datos, lo que nos mostró que en proyectos reales no basta con que el código funcione: también debe ser claro, usable y sostenible. Implementar un grafo único para manejar toda la parte de geolocalización nos enseñó a pensar en soluciones más simples pero efectivas, y a evitar estructuras innecesarias que aumentan la complejidad sin aportar valor.

Este trabajo también reforzó habilidades que son fundamentales en la vida académica, como planificar, dividir un problema grande en partes manejables, depurar errores, documentar y realizar pruebas. Todo esto hace que pueda enfrentar con más seguridad otros cursos y proyectos futuros, entendiendo que la programación no es solo escribir código, sino diseñar soluciones que funcionen, sean claras y tengan sentido para el usuario final.