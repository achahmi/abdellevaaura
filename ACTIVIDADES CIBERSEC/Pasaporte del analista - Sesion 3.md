# Pasaporte del analista - Del análisis al mensaje

Caso ficticio: Óptica Vila. Actividad individual.

## 3.1. ¿Qué sesgo o trampa hay detrás?

| Nº | Respuesta | Justificación |
|---|---|---|
| 1 | Confirmación | Solo se tiene en cuenta lo que apoya la idea del phishing y se ignoran otras posibilidades |
| 2 | Anclaje | Se le da demasiada importancia a la primera IP sin comprobar las demás |
| 3 | Disponibilidad | Se relaciona el incidente con una noticia reciente sin tener pruebas |
| 4 | Espejo | Se supone que el atacante piensa igual que nosotros y que no le interesa una óptica pequeña |
| 5 | Atribución rápida | El idioma del mensaje no demuestra quién está detrás del ataque |
| 6 | Automatización | Se acepta el resultado de la herramienta sin revisar las pruebas |
| 7 | Informe circular | Solo hay una fuente original, el tuit. Buscaría su origen y pruebas independientes; si no puedo evaluar ni la fuente ni el dato, lo clasificaría F6 |
| 8 | Contenido sintético (posible deepfake) y autoridad/urgencia | No pagaría hasta llamar a la directora por un número conocido y confirmar la petición por otro canal |

## 3.2. Mini-ACH: ¿cómo entró el atacante en la VPN?

- H1: robó la contraseña con el portal de pago falso
- H2: usó una contraseña de la filtración de 2024
- H3: fue un empleado conectándose desde casa

C = compatible, I = incompatible, N = neutra.

| Evidencia | H1 | H2 | H3 |
|---|---|---|---|
| E1. Envío del usuario de administración al portal falso | C | N | N |
| E2. Contraseña cambiada el 01/10 tras la filtración | C | I | N |
| E3. Acceso desde un país donde no hay nadie de la óptica | C | C | I |
| E4. Portátil del empleado apagado en la tienda | C | C | I |
| E5. Conexiones del equipo de administración al C2 | C | N | N |
| **Total de incompatibilidades** | **0** | **1** | **2** |

Justificación de las evidencias:

- E1: encaja con el robo mediante el portal falso, pero por sí sola no demuestra cómo se consiguió la contraseña ni descarta las demás vías
- E2: encaja con el robo posterior al cambio y contradice el uso de la contraseña antigua, suponiendo que no se reutilizó
- E3: encaja con un acceso externo mediante credenciales robadas y contradice la explicación de una conexión normal desde casa
- E4: un atacante puede conectarse desde otro equipo aunque el portátil esté apagado. Contradice H3 si se supone que el empleado usó ese portátil
- E5: refuerza el contexto de compromiso del equipo, aunque no demuestra por sí sola cómo se obtuvo la contraseña de la VPN

Gana H1 porque tiene cero incompatibilidades y es la explicación mejor respaldada por la secuencia del caso.

La evidencia que descarta H2 es E2, porque la contraseña se cambió después de la filtración de 2024. Esto depende de que la nueva contraseña no fuera reutilizada. E3 y E4 debilitan H3, aunque no excluyen absolutamente el uso de otro dispositivo o una conexión que altere la ubicación aparente.

## 3.3. Traduce el número a palabras (ICD 203)

| Nº | Porcentaje | Expresión | Justificación |
|---|---|---|---|
| 1 | 3 % | Casi imposible | Está entre 1 y 5 % |
| 2 | 12 % | Muy improbable | Está entre 5 y 20 % |
| 3 | 30 % | Improbable | Está entre 20 y 45 % |
| 4 | 50 % | Tan probable como improbable | Está entre 45 y 55 % |
| 5 | 70 % | Probable | Está entre 55 y 80 % |
| 6 | 90 % | Muy probable | Está entre 80 y 95 % |
| 7 | 97 % | Casi seguro | Está entre 95 y 99 % |
| 8 | 55–80 % (estimación provisional) | Probable, con confianza baja | Los cinco indicios apuntan a lo mismo, pero proceden de una única fuente sin verificar |

En el último caso no se puede calcular un porcentaje exacto con los datos disponibles. La probabilidad es una valoración provisional, mientras que la confianza es baja por la falta de fuentes independientes.

## 3.4. ¿Qué elemento de la comunicación falla?

| Nº | Elemento | Justificación |
|---|---|---|
| 1 | Canal | El atacante puede leer el correo por el que se está enviando el aviso |
| 2 | Código | Se utiliza vocabulario técnico que la gerente puede no entender |
| 3 | Mensaje | Se entrega demasiada información sin seleccionar lo importante |
| 4 | Emisor | La gerente no sabe quién ha elaborado el informe ni por qué debería confiar en él |
| 5 | Receptor | El informe no se adapta a lo que necesita saber o decidir la gerente |

## 3.5. BLUF para la gerente

Es muy probable que hayan robado la contraseña de administración mediante una página de pago falsa.  
Con ella habrían accedido a la red y a los archivos de pedidos.  
Hoy mismo hay que aislar el ordenador afectado, cambiar la contraseña desde un equipo seguro y cerrar los accesos abiertos.

## 3.6. ¿Es ético y legal?

| Nº | Respuesta | Justificación |
|---|---|---|
| 1 | Sí | Se pueden consultar certificados públicos de dominios que imitan nuestra marca sin acceder a sistemas ajenos |
| 2 | No | Entrar en un sistema ajeno sin autorización puede infringir el artículo 197 bis.1 del Código Penal |
| 3 | Sí | Se pueden analizar los registros propios dentro del alcance autorizado y respetando la protección de datos |
| 4 | No | No se deben comprar bases de datos robadas; hay que respetar la legalidad y proteger los datos personales |
| 5 | No | Interactuar con los atacantes mediante un perfil falso sin autorización incumple el alcance y las normas éticas del trabajo |
| 6 | Sí | Se permite buscar credenciales de la propia organización con un encargo autorizado, sin comprar ni descargar bases robadas y respetando el RGPD |

## 3.7. Reflexión final

### 1. La IA atribuye el ataque a FANG-23

El sesgo que tendría que vigilar es el de automatización, porque podría dar por buena una respuesta simplemente por venir de una IA. Le pediría las fuentes y contrastaría las pruebas con los registros del expediente. No atribuiría el ataque a ese grupo solo por una coincidencia.

### 2. Diez medios citan un único tuit

En realidad solo tengo una fuente original y ninguna confirmación independiente. La clasificaría como F6, porque no puedo juzgar la fiabilidad del autor ni la credibilidad de lo que dice. Buscaría la publicación original y otras pruebas que no dependieran de ella.

### 3. Por qué gana la hipótesis con menos incompatibilidades

Una misma evidencia puede encajar con varias hipótesis sin demostrar que alguna sea cierta. En cambio, una evidencia fiable que contradice una hipótesis permite descartarla o debilitarla. Por eso en ACH se cuentan las incompatibilidades y no simplemente las compatibilidades.

### 4. Evidencia más diagnóstica

Elegiría E2, el cambio de contraseña posterior a la filtración, porque distingue directamente H1 de H2. Si fuera falsa, H2 pasaría de una incompatibilidad a cero y empataría con H1 en el recuento. Tendría que revisar mi conclusión y buscar más pruebas.

### 5. Probabilidad y confianza

La probabilidad indica cuánto creo que una hipótesis es cierta y la confianza indica cuánto me fío de las pruebas. En Óptica Vila considero muy probable (80–95 %) que la contraseña se robara mediante el portal falso. Mi confianza es moderada porque no se demuestra directamente que el POST incluyera la contraseña.

### 6. Por qué «puede que» es una mala expresión

Es demasiado ambigua y cada lector puede interpretarla de una forma distinta. Evaluamos que es muy probable (80–95 %) que el acceso se consiguiera mediante el portal falso, con confianza moderada, por el envío del usuario, el cambio de contraseña y el acceso posterior. Cambiaría mi evaluación si se demostrara que se reutilizó la contraseña filtrada o que el portal no recogió credenciales.

### 7. Canal para avisar a la gerente

La avisaría mediante una llamada a un número que ya conozca o hablaría directamente con ella. No usaría el correo porque el atacante todavía puede acceder a él y leer el aviso. Así evitaría alertarlo y podría recomendar medidas urgentes.

### 8. Información que he dejado fuera del BLUF

He dejado fuera las direcciones IP, los registros técnicos, la cronología detallada y la comparación entre las hipótesis. También desarrollaría la confianza del juicio en el apartado de evaluación. Pondría la matriz ACH y las evidencias completas en los anexos del informe.

### 9. Si es público, puedo hacer lo que quiera

Que un dato sea público no significa que pueda utilizarlo sin límites. El RGPD y la LOPDGDD siguen protegiendo los datos personales, y el artículo 197 bis del Código Penal limita el acceso no autorizado a sistemas. El segundo canon de ISC2 obliga a actuar con honestidad, responsabilidad y legalidad, aunque el cliente pida otra cosa.

### 10. Etiqueta TLP del BLUF

Utilizaría TLP:AMBER+STRICT porque el informe contiene información sensible sobre un incidente que debe quedarse dentro de la organización. La gerente podría compartirlo internamente con las personas encargadas de resolverlo, pero no con terceros. Si solo pudiera conocerlo la propia gerente, utilizaría TLP:RED.

---

Material de referencia: Sesión 3 de Ciberinteligencia, especialmente diapositivas 4, 20, 30–34 y 41–50. Todos los datos del caso son ficticios.

Entrega: exportar las respuestas en un único PDF con el nombre Apellido_Nombre_S3.pdf.
