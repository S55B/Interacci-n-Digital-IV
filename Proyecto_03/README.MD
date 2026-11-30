# Limbo
Es un proyecto de memorial interactivo en torno a la memoria del golpe de Estado de 1973 en Chile. Situado en el Estadio nacional, buscamos crear generar refleexion y conversacion.

Una línea que sintetiza qué es el proyecto y para quién: artefacto o interfaz \+ usuario \+ situación de uso. Máximo dos líneas.
![proyecto](imagenes/LIMBO1.png)

## Acerca del proyecto
- **Grupo III**  
- Curso: Taller 4: Problema y concepto, DIS09221\_C07, 2026-2  
- Docentes: Carolina Pino y Felipe Roa  
- Ayudante: Santiago Gaete  
- Tema asignado: Seguridad y Deporte  
- Lugar asignado: Estadio Nacional
### Integrantes
| Nombre | GitHub | Rol |
| :---- | :---- | :---- |
| Skarlette Legal | https://github.com/skarlettelegal | Código |
| Valentina Alvarez | Valentina-Alvarez3 | Prototipo físico |
| Bruno Jara | 1bbruno | diseño gráfico |
| Sebastian Mejías | S55B | Investigación |

### Entregables !!
- [Video](https://youtube.com/)  
- [Ficha tabloide](./entregables/ficha-tabloide.pdf)  
- [Código](./entregables/codigo/)

## Concepto
**Memoria y contraste**
### Descripción
Es una proyeccion interactiva, que busca hacer participe al usuario y generar conciencia de los hechos ocurridos en 1973 especificameentee en el estadio nacional, entregar relatos e imagenes que viven en la historia y en eel lugar.
Qué es el proyecto y qué experiencia propone.
### Implementación
El usuario entrara en el espacio determinado para el proyecto, donde se encontrara laminas de las poses que estan disponibles, se vera el titulo "limbo" con la frase de "un pueblo sin memoria es un pueblo sin futuro", al ubicarse frente la camara se vera lo que la camara detecta, la persona se vera a si misma con los puntos que detecta mediapipe, leera las instrucciones y se toma una foto de la pose que haga el usuario, la imagen de su pose se veera al costado y se vera contrastada con una imagen del estadio nacional en 1973, mostrando la dualidad de la existencia de nosotros hora mismo y lo que paso en el lugar hace 50 años. Luego de la imagen contrastada se mostrará un relato de lo que se vivia, y finalmente se vera 
Cómo se usa, paso a paso, desde que la persona lo ve hasta que se va.
- **Input**: La cámara web entrega imágenes en vivo de la persona. El programa detecta los puntos de su cuerpo, como hombros, codos y muñecas.
 código: cap.read() y analyzer.detect(frame)
- **Procesamiento**: si hay una persona, si su pose es clara y cuál de las fotos disponibles es la más similar. También decide cuándo pasar de una etapa a otra.
 código: update_match(), pose_clara() y avanzar()
- **Output**: Suena el obturador, aparece un destello rojo (como una fotografía) y se proyecta la foto elegida con su esqueleto marcado, junto a la imagen de la persona. Después se muestran el relato junto a su titulo y luego el titulo del proyecto.
 código: play_sound(), componer() y cv2.imshow()

### Fundamentación
Qué nos motivó y por qué es relevante.

### Persona Usuaria Objetivo
Quién lo usa y en qué situación.
## Contexto y problema
### Trabajo de campo
Cuándo fuimos al lugar asignado, qué observamos, con quiénes hablamos y qué encontramos.
![trabajo de campo](./imagenes/campo.jpg)
### Problema u oportunidad
Problemática identificada en un párrafo: qué pasa, dónde, a quién afecta y qué evidencia lo demuestra.
### Objetivos
Qué busca lograr el proyecto, en uno a tres puntos.
### Objetivos de Desarrollo Sostenible
- [**ODS 4: Educación de calidad Promueve el aprendizaje y la reflexión sobre la memoria histórica.**](https://globalgoals.org/goals/4-quality-education/). Nuestro proyecto promueve el aprendizaje y la reflexión sobre la memoria histórica fuera de la sala de clases y de un metodo común. La personas que participan de este proyecto no solo mira un archivo histórico, usan su cuerpo para acceder a la historia. Al hacer una pose, el programa le devuelve una fotografía parecida, con su relato.

- [**ODS 16: Paz, justicia e instituciones sólidas. Contribuye a mantener viva la memoria y los derechos humanos.**](https://globalgoals.org/goals/16-peace-justice-and-strong-institutions/). Limbo contribuye a mantener viva la memoria al hacer que las fotografías de un archivo vuelvan a ser vistas. La persona activa la imagen con su cuerpo, conoce su relato y puede reflexionar sobre los derechos humanos.

## Sistema
### Esquema general !!!
Actores, componentes y relaciones, igual que en la ficha tabloide.
![esquema general](./imagenes/esquema-general.png)

## Bill of materials
Componentes necesarios para el proyecto
 
| Componente | Valor o modelo | Cantidad | Precio unitario | Subtotal | Link de compra |
| :---- | :---- | :---: | ----: | ----: | :---- |
| Computador con Python | - | 1 | desde $669.990 | $669.990 | [HP Chile](https://www.hp.com/cl-es/shop/notebook-hp-omnibook-3-ai-15-fn0053la-cu9s3la.html) |
| Proyector láser |Epson Powerlite E24 3lcd Xga | 1 | $0 | $0 | [MercadoLibre ](https://www.mercadolibre.cl/proyector-epson-powerlite-e24-3lcd-xga-3600-lumen-hdmi-vga/p/MLC61382351?pdp_filters=item_id%3AMLC1784447015&from=gshop&matt_tool=36037583&matt_word=&matt_source=google&matt_campaign_id=22116391869&matt_ad_group_id=172632292239&matt_match_type=&matt_network=g&matt_device=c&matt_creative=729648297728&matt_keyword=&matt_ad_position=&matt_ad_type=pla&matt_merchant_id=735085901&matt_product_id=MLC61382351-product&matt_product_partition_id=2496398058360&matt_target_id=pla-2496398058360&cq_src=google_ads&cq_cmp=22116391869&cq_net=g&cq_plt=gp&cq_med=pla&gad_source=1&gad_campaignid=22116391869&gbraid=0AAAAADxxu6pKdP6WAagy_j4ecjmnqBwYD&gclid=CjwKCAiAt6_YBhA7EiwAeGntHAS8yJUCyN6MKXWqpuNNc3xIS_9qxJCjHD_GWvu4wxfE1iSK6t1vzhoCldUQAvD_BwE) |
| Cámara web | Linkon Full HD 1080p USB | 1 | $16.990 | $16.990 | [Falabella](https://www.falabella.com/falabella-cl/product/116003320/Webcam-Camara-Web-FullHD-1080p-USB-Microfono/116003321) |
| Cable HDMI | 1.5 metros | 1 | $5.990 | $5.990 | [CasaRoyal](https://www.casaroyal.cl/ugreen-cable-hdmi-2-0-4k-60hz-m-m-2m-blindado-negro--hd119/p?idsku=111314&srsltid=AYCX9vJm2dZj-LYyEDFNzoFUQGiiqNuXVfYTm1dScS2_BL-qKlqwlrEPTus)|
| Papel para pictogramas | Pliego hilado 110 × 77 cm, 106 g | 3 | $300 | $900 | [Arquipunto](https://arquipunto.cl/shop/plbb11077106-pliego-papel-hilado-6-110x77cm-106-gr-667) |
| Tinta china | Artel negra, 20 ml | 1 | $4.990 | $4.990 | [Artel](https://www.artel.cl/products/blister-tinta-china-negra-20ml-artel) |
| Madera | Listón de pino seco cepillado 2×2, 3,2 m | 1 | $2.651 | $2.651 | [Sodimac](https://www.sodimac.cl/sodimac-cl/b/liston-2x2) |
| **Total estimado** | | | | **$701.511** | |

## Software
 
### Qué corre dónde
 
| Parte | Dónde corre | Lenguaje o herramienta | Archivo |
| :---- | :---- | :---- | :---- |
| Reconocimiento de pose | computador | Python | [pose_common.py](./entregables/codigo/pose_common.py) |
| Programa principal e interfaz proyectada | computador | Python, OpenCV | [pose_app_limbo.py](./entregables/codigo/pose_app_limbo.py) |
 
### Dependencias
 
| Librería o programa | Versión | Para qué se usa |
| :---- | :---- | :---- |
| Python | 3.15.2 | Ejecutar el programa |
| OpenCV (`opencv-contrib-python`) | 5.1.0.95 | Leer la cámara, procesar imágenes y mostrar la ventana |
| MediaPipe (`mediapipe`) |  1.2.3| Detectar los puntos del cuerpo |
| NumPy (`numpy`) | 2.5.5 | Cálculos con imágenes y poses |
| Pillow (`pillow`) |  13.0.0 | Dibujar los textos |
| Librería estándar de Python (`argparse`, `winsound`, `wave`, entre otras) | incluida con Python | Opciones de ejecución, sonido y utilidades |
 
### Diagrama de flujo

### Explicación del código

#### Bloque 1: Buscar la foto más parecida
```python
d = pose_distances(st.smooth, st.svis, db["norm"], db["vis"])
...
best = int(np.argmin(d))
```
&nbsp;

**Qué hace:** compara la pose de la persona con las poses del archivo y calcula una distancia para cada foto. La menor distancia indica la más parecida entre las disponibles.

**Por qué está hecho así:** se comparan puntos del cuerpo y no los píxeles de las imágenes, para centrarse en la postura más que en la ropa o el fondo. La pose se suaviza entre fotogramas para reducir saltos, y las fotos recientes se descartan para evitar repeticiones.

#### Bloque 2: Decidir si la pose es clara
```python
visible = min(vis[11], vis[12]) >= VIS_CLARA and float(np.mean(vis[[13, 14, 15, 16]])) >= VIS_CLARA
parecida = st.dist is not None and st.dist <= limite
constante = st.cur is not None and now - st.cur_since >= 0.8
return bool(visible and movimiento <= STEADY_MAX and parecida and constante)
```
&nbsp;

**Qué hace:** revisa que se vean los hombros y brazos, que la persona esté quieta, que su pose se parezca a una foto y que la coincidencia se mantenga.

**Por qué está hecho así:** evita capturar a alguien que solo va pasando o todavía se está moviendo. Si pasan 25 segundos, deja de exigir un parecido mínimo para que la persona no quede esperando por eso.

#### Bloque 3: Responder a la persona
```python
ss.preparar_foto(idx)
ss.snapshot = ss.live.copy() if ss.live is not None else np.zeros((ss.H, ss.W, 3), np.uint8)
ss.flash = 1.0
ss.play(ss.sound_path)
ir(ss, "foto", now)
```
&nbsp;

**Qué hace:** prepara la fotografía elegida, guarda la imagen de la persona, activa el destello rojo, hace sonar el obturador y pasa a la etapa de la foto.

**Por qué está hecho así:** el destello y el sonido le indican a la persona que su pose fue capturada. Guardar su imagen permite mostrarla junto a la fotografía y compararlas.

## Proceso
### Etapa inicial
Primeras ideas, lo que se descartó y por qué.
### Imágenes
|  |  |  |
| :---- | :---- | :---- |
| ![proceso](./imagenes/proceso00.jpg) | ![proceso](./imagenes/proceso01.jpg) | ![proceso](./imagenes/proceso02.jpg) |
| ![proceso](./imagenes/proceso03.jpg) | ![proceso](./imagenes/proceso04.jpg) | ![proceso](./imagenes/proceso05.jpg) |
## Resultado
Qué logramos y cómo responde al problema y al concepto.
|  |  |
| :---- | :---- |
| ![vista general](./imagenes/resultado00.jpg) | ![detalle](./imagenes/resultado01.jpg) |
| ![en uso](./imagenes/resultado02.jpg) | ![montaje](./imagenes/resultado03.jpg) |
## Conclusiones
### Distancia entre premisa y resultado
En qué se parece y en qué se aleja el resultado de lo que planteamos al inicio.
### Cosas no conseguidas
Qué no se logró y por qué.
### Descubrimientos al trabajar
Qué aprendimos y qué haríamos a continuación.
## Uso de IA
Declarar todo uso de IA. El grupo debe poder explicar cada línea del código que entrega.
| IA | Licencia | Problema a resolver | Qué usamos o descartamos |
| :---- | :---- | :---- | :---- |
| nombre | gratuita / pagada | ... | ... |
### Prompts utilizados
#### Prompt 1
> acá va el prompt
### Código entregado por IA
- [archivo](./entregables/codigo/): qué líneas o funciones entregó la IA y qué les modificamos.
## Referentes y bibliografía
### Referentes
#### Nombre del referente
Apellido, N. (año). *Título de la obra o proyecto*. Medio, lugar. [https\://enlace.cl](https://enlace.cl)
Qué tomamos de este referente y en qué nos diferenciamos.
![referente](./imagenes/referente.png)
### Bibliografía
- Apellido, N. (año). *Título del texto*. Editorial.
