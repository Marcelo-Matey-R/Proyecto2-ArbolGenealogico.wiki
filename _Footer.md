# 1. Ventana de añadir familiares
1. Al entrar a la ventana mediante el menu principal, el usuario se va a encontrar con el formulario que aparece en la imagen y con un espacio en blanco a la derecha, ese espacio en blanco corresponde a la visualizacion del arbol a medida que este se modifica en la misma ventana.
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/a1826a99-4b29-4bea-973e-7e707200f013" />

***

2. En el primer espacio, el cual corresponde al nombre, solo se pueden colocar letras, no se acepta ningun numero que se encuentre en este espacio.
<img width="518" height="76" alt="image" src="https://github.com/user-attachments/assets/4b963983-ea99-4055-8ee1-eaefdd5ffd09" />

***

3. En el segundo espacio, el cual corresponde a la cedula, solo se pueden colocar numeros, no se va a aceptar cualquier otro tipo de caracter que se encuentre en este espacio.
<img width="512" height="66" alt="image" src="https://github.com/user-attachments/assets/2fa1f21e-1ea1-4bc0-a1ef-97d75a9172e7" />

***

4. En el tercer y cuarto espacio, se tiene la fecha de nacimiento y el espacio para colocar la edad, si el usuario lo desea, se puede colocar solamente la fecha de nacimiento o la edad, en el caso de que se coloquen los dos, la edad y la fecha de nacimiento deben tener coherencia, si no es el caso, aparecera un mensaje de error que notificara al usuario de su error.
<img width="508" height="100" alt="image" src="https://github.com/user-attachments/assets/92f27ac8-2309-47b1-b254-9f4919b06f2f" />

***

5. El quinto espacio corresponde a las coordenadas del familiar, en este espacio se debe colocar coordenadas que se encuentren en un formato plus code, por ejemplo, 66XRGG73+JH, si el usuario ingresa cualquier otro tipo de coordenada que no tenga similitudes con el ejemplo dado, aparecerá un mensaje informandole sobre el error, el botón de convertir otorga las coordenadas en formato lon, lat.
<img width="507" height="90" alt="image" src="https://github.com/user-attachments/assets/bb276e17-3fb0-44f7-a258-711b7f99ea9e" />

***

6. El sexto espacio corresponde a la descripción del familiar, este espacio es completamente opcional, no es necesario rellenarlo.
<img width="513" height="143" alt="image" src="https://github.com/user-attachments/assets/de04091d-a9eb-4b7a-a859-fa181dfefe27" />

***

7. El séptimo espacio corresponde a la selección de padre/madre, en este espacio se puede seleccionar el padre o madre del familiar que se esta creando, para que comiencen a aparecer opciones para rellenar el espacio primero se deben crear otros familiares.
<img width="507" height="63" alt="image" src="https://github.com/user-attachments/assets/a474182d-d297-40da-8018-4fd591b138af" />

Al presionar este espacio la manera de selección es por medio de una lista con todos los individuos presentes en el árbol genealógico.

<img width="402" height="107" alt="image" src="https://github.com/user-attachments/assets/384cf2e3-aa38-491b-863e-2f9f6646b7b4" />

***

8. En el octavo espacio se tiene la opción de colocar una imagen para el familiar, esta opción es totalmente opcional, en caso de que no se ponga una imagen, aparecerá la inicial del familiar en la representación visual del árbol.
<img width="341" height="166" alt="image" src="https://github.com/user-attachments/assets/aae6841d-61ce-40f9-ba51-58d2c44df685" />

***

9. Al presionar el botón de cargar foto, se abrirá el explorador de archivos, en ese momento el usuario debe buscar la imagen que desea colocar para el familiar que se esta creando.
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/352c9fb2-a241-43ba-8842-230e6dc2ee8d" />

***

10. En el noveno espacio se tiene la selección de pareja, esto tiene un funcionamiento similar a la selección de padre/madre, eso significa que comenzaran a aparecer opciones a medida que se creen familiares.
<img width="491" height="42" alt="image" src="https://github.com/user-attachments/assets/c3b09b5e-a06c-44d5-8f21-22dd03ae8002" />

***

11. Por ultimo, se tienen 3 botones, regresar, cancelar y guardar, la función del botón regresar consiste en volver al menú principal, la función del boton cancelar consiste en cancelar la edición de un familiar y la función del botón de guardar corresponde a crear el familiar, además, también se verificara si los datos ingresados respetan las condiciones mencionadas anteriormente, en caso contrario, se le pide al usuario seguir las indicaciones que se dan en el mensaje de error.
<img width="506" height="58" alt="image" src="https://github.com/user-attachments/assets/1c0360e2-3761-4a74-8094-1870be2497b2" />

***

12. El lado derecho corresponde a la visualización grafica del árbol genealógico, este árbol va a ir variando su estructura a medida que se añadan o se editen los familiares.
<img width="1367" height="1036" alt="image" src="https://github.com/user-attachments/assets/df5e4f33-db11-475f-89d7-c64199a42fb9" />

***

13. Para entrar al modo edición, se debe presionar a uno de los familiares que se muestran en la visualización del árbol, para salir del modo edición, se deben guardar los cambios o presionar el botón de cancelar como se menciono anteriormente.
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/f5b31ead-fa5b-4a4b-86fa-f7b56d650da4" />


# 2. Ventana de estadísticas
1. Al entrar a esta ventana, el usuario se va a encontrar con 3 datos sobre el mapa y una tabla con pares de personas y distancias, todos estos datos se actualizan a medida que cambia el árbol genealógico.
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/45e4eff7-8075-44ab-829a-394d3cd029d4" />

***

2. En la parte superior, el usuario va a encontrar los 3 datos, uno corresponde al par de familiares que se encuentran a mayor distancia entre ellos, el segundo corresponde al par de familiares que se encuentran a menor distancia entre ellos y el tercero corresponde al promedio de todas las distancias de todos los familiares.
Cabe aclarar que el cálculo de los familiares más cercanos no considera a quienes viven en la misma ubicación. En cambio, el promedio sí incluye a todas las parejas posibles, es decir, se obtiene sumando las distancias de cada combinación de dos personas (nC2) y dividiéndolo entre el total de estas parejas. 
<img width="952" height="146" alt="image" src="https://github.com/user-attachments/assets/95f14c54-a333-4467-a420-166a43f9727d" />

***

3. El botón de recalcular ahora tiene como función realizar otra vez todos los cálculos en caso de que hayan resultados erróneos o directamente en el caso en el que no se este tomando en cuenta algun par de familiares.
<img width="191" height="61" alt="image" src="https://github.com/user-attachments/assets/c61bd71c-53f6-4715-ac17-666156441746" />

***

4. El usuario se va a encontrar con una tabla que muestra todos los pares de familiares con sus respectivas distancias en km y en m, ademas, hay un contador que indica cuantos pares hay presentes en el momento.
<img width="1903" height="822" alt="image" src="https://github.com/user-attachments/assets/eb800b9a-a419-4a27-9ec8-68dbd60f5139" />

***

5. El botón de volver al menú principal, como dice su nombre, vuelve al menú principal cerrando la ventana de estadísticas.
<img width="245" height="72" alt="image" src="https://github.com/user-attachments/assets/6c1baae8-b810-4f82-a331-13e8dedacf14" />

# 3. Ventana de mapa

***

1. En esta ventana se va a poder visualizar el mapa del mundo donde se van a poder ver a sus familiares en donde sus locaciones puestas en la ventana para añadir a los familiares. Sin embargo, en el caso que se decida ingresar antes de añadir un familiar esta va a ser la vista propuesta de la ventana donde se muestra un mapa del mundo vacío con un botón de regreso de color azul en la parte superior izquierda como se muestra a continuación:

<img width="1913" height="1123" alt="Screenshot 2025-11-21 231043" src="https://github.com/user-attachments/assets/4a0448b1-fb15-422c-b16f-2f87b203a83b"/>

***

2. Pero, al ir añadiendo familiares estos van a ir apareciendo en el mapa como se muestra a continuación:

**Ingreso de familiares:**

<img width="386" height="346" alt="Screenshot 2025-11-21 231842" src="https://github.com/user-attachments/assets/ed98b9bb-e2bf-48ab-9e47-fd3bb190a2d6" />

**Mapa después del ingreso de familiares:**

<img width="1472" height="656" alt="Screenshot 2025-11-21 230814" src="https://github.com/user-attachments/assets/b64541fe-fcf2-4a5f-910e-37a40d455cfa" />

(Para los casos que hayan más de un familiar que viva en la misma locación se va a visualizar a la primera persona puesta en dicha locación, sin embargo, en caso que la locación de un familiar se actualice a la misma que otro familiar, la foto se actualizara a la de este ultimo.)

***

3. Por ultimo, el usuario después de ingresar a los familiares y hacer clic en la foto de alguno de ellos el mapa se va actualizar el mapa con un mensaje diciendo cual fue el familiar presionado (en caso que haya más de un familiar en la misma laicalización el mensaje va a mostrar el mensaje con los nombres de todos los que viven en dicho lugar) y líneas que unen a todos los familiares con el familiar presionado, donde cada línea se van a poder visualizar la distancia que hay entre el familiar y las personas (en este caso también aparece la distancia de 0 sobre el familiar presionado).

<img width="1471" height="414" alt="Screenshot 2025-11-21 230912" src="https://github.com/user-attachments/assets/469610da-97c2-4c81-8509-6276f0df759d" />
