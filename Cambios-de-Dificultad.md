Página principal que explica los cambios añadidos por el add-on de forma individual.

> **Nota:** Estos cambios se aplican de forma permanente para todos los días. Es decir, los cambios del "Día 0" estarán presentes siempre en el "Día 10", por ejemplo.

# Cambios del Día 0:

- El mundo está por defecto en modo _Hardcore_; si mueres, no podrás entrar nuevamente al mundo o servidor.
  > **Nota 1:** El mundo realmente no se vuelve _Hardcore vanilla_; es una adaptación personalizada.
  > **Nota 2:** Esto se puede evitar usando el comando `/autoban false` para permitir espectadores en tu mundo una vez que hayan muerto.
  > **Nota 3:** Para más información sobre los comandos personalizados, [revisa la página correspondiente](https://github.com/HaJuegos/The-Last-15-Days/wiki/Comandos-Custom).
- Por defecto, las siguientes reglas se aplican siempre en el mundo:
  - Se desactiva los feedback de los comandos.
  - Siempre habrá ciclo de día y noche, incluyendo el ciclo de lluvia.
  - El crafting se limitará solo a recetas desbloqueadas (las recetas deben descubrirse progresivamente).
  - Siempre estará activo "mantener inventario" con fines técnicos.
  - Se elimina el límite máximo o mínimo de jugadores necesarios para dormir y pasar la noche, con fines técnicos.
  - No habrá combate entre jugadores (PvP).
    > **Nota:** La desactivación del PvP no es del todo permanente; en el Día 9, debido al debuff de la furia, se activará nuevamente.
  - La velocidad de tics es de 2.
  - Se anula el efecto del bloque de borde.
  - Se muestran las coordenadas, los días de juego y las etiquetas de los objetos en todo momento.
  - El radio de aparición inicial es de 2 bloques.
  - Se añade un contador en pantalla de jugadores vivos y muertos.
  - Se activa el locator bar por defecto para todos.

- Se añade la mecánica de los "Asedios de Zombis" (_Zombie Sieges_) de Java Edition.

  > **Nota:** En caso de que no conozcas esta mecánica, [revisa la página de la wiki oficial haciendo clic aquí.](https://minecraft.wiki/w/Zombie_siege)

- Cuando un jugador muere, ocurre un nuevo evento llamado "Resquicio Infernal", el cual consiste en lo siguiente:
  - Otorga Ceguera y Náuseas durante 10 segundos a todos los jugadores.
  - Cae un rayo sobre un jugador elegido de forma aleatoria.
  - En la posición del jugador muerto aparecerá una criatura llamada "Alma en pena", la cual contendrá todos los objetos del jugador fallecido.

- Para pasar la noche, en lugar de requerir que todos duerman a la vez, se necesita solo un jugador. Sin embargo, la transición al día no será instantánea, sino progresiva. Esto no saltará las tormentas.
- Se añade una nueva mecánica llamada "Objetos Rápidos" (_Fast Items_):
  - Esta mecánica permite, mediante la tecla de interacción, el intercambio rápido y conciso de los objetos permitidos en la mano secundaria.
  - La configuración de esta mecánica se puede modificar usando el comando `/fastitems` (requiere permisos de administrador).
	> **Nota:** Esta mecanica se va a elimina a futuro en la version de Minecraft 26.70+. Debido a que esta mecanica ya es interna del juego.

- Se implementa un "Kit Inicial", el cual se entrega la primera vez que entras al mundo y otorga los siguientes objetos:
  - 1 Tótem de la Inmortalidad.
  - 15 Zanahorias doradas.
  - 1 Cubo de agua.
  - 1 Minuto de inmortalidad.

- Los portales al _Nether_ y al _End_ están bloqueados temporalmente.
- Los aldeanos ahora son criaturas neutrales; si los golpeas, te atacarán.
- Todos los esqueletos recuperan su velocidad de ataque rápido (mínimo 1 segundo, máximo 3 segundos).

  > **Nota:** Esta mecánica fue recuperada de versiones previas. [Más información sobre esto en la wiki](https://minecraft.wiki/w/Bedrock_Edition_Preview_26.30.25#Mobs).

- Todas las explosiones causan daño a los bloques bajo el agua; independientemente del tipo de bloque, este se romperá.
- Los aldeanos bibliotecarios fueron eliminados del mundo, incluyendo su variante zombi.
- No es posible obtener botellas ominosas de ninguna manera.
- La generación de menas de diamante ahora es más común.
- Se ha integrado de forma obligatoria el rebalanceo de aldeanos.

  > **Nota:** Esto no fuerza la activación de las funciones experimentales, solo aplica las loot tables respectivas de este cambio a la mayoría de los aldeanos.

- Se añade un nuevo NPC inicial en el mundo:
  - **RoyerBot:**
    - No puede recibir daño en modo supervivencia.
    - Es pacífico.
    - Todos los días te dará un regalo y tendrá una conversación nueva.
    - Solo existe uno en el mundo; si muere, no volverá a aparecer.
    - Posee un ícono en la locator bar que indica su posición.

- Se añade una nueva variante de gato:
  - **Miembro de la comunidad:**
    - Es un rediseño creado por @ShedowElFurro. Se obtiene renombrando a un gato como `miembro de la comunidad`.
	
- Se añade una nueva criatura:
  - **Alma en pena:**
    - Tiene medio corazón (1 punto de vida).
    - Almacena el inventario completo de los jugadores muertos.
    - Es inmune a cualquier tipo de daño que no provenga directamente de un jugador o un Piglin Brute.
    - Se puede atar con una rienda.
    - Tiene la capacidad de volar y flotar.
    - Si se aleja de su sitio de origen, intentará regresar a la posición exacta donde fue generada.
    - Es persistente; jamás desaparecerá y siempre mostrará el nombre del jugador muerto al que pertenece.
      > **Nota:** Si es generada por otros medios, no tendrá un nombre visible.
    - Suelta experiencia al morir.
    - Es posible atarle globos y hacerla volar.
      > **Nota:** Esto último solo funciona con la función experimental de _Education Edition_ activada. [Más información aquí](https://minecraft.wiki/w/Minecraft_Education).
    - Refleja proyectiles.
    - No puede viajar a través de los portales.

- Se añaden nuevos objetos:
  - **Saco Sorpresa:**
    - Al usar este objeto, soltará un saco vacío y un libro encantado con Reparación e Irrompibilidad III.
    - Existe una variante de este objeto, exclusiva de la dimensión de los _Backrooms_, que otorga un saco vacío y un libro con uno de los siguientes encantamientos:
      - Estocada V
      - Propulsión Acuática V
      - Caída de Pluma V
	  
    - Solo se puede encontrar en:
      - Trial Chambers: En generadores (4.17% de probabilidad).
      - Pescando: 0.69% de probabilidad base (afectado por el encantamiento Suerte Marina, aumentando hasta un 11.34% dependiendo del nivel).
      - Bloques de arena y grava sospechosa en:
        - Trail Ruins: Entre 2.22% y 7.69% de probabilidad.
        - Trail Ruins oceánicas o relacionadas: 6.25% de probabilidad.
        - Trail Ruins desérticas o relacionadas: 11.11% de probabilidad.
      - Ancient Cities:
        - Cofre normal: 2% de probabilidad.
        - Cofre en hielo: 18.18% de probabilidad.

  - **Banano:**
    - Al consumirlo, otorga los siguientes efectos durante 1 minuto:
      - Absorción IV
      - Regeneración V
      - Resistencia III
      - Prisa Minera X
      - Health Boost IV
      - Fuerza V
      - Mal Presagio
    - Solo se puede obtener en las Trial Chambers:
      - En generadores: 0.15% de probabilidad.
    - Para el jugador `ShadowCat8651`, este objeto viene incluido en el kit inicial (pueden tocar entre 1 y 4 unidades).
      > **Nota del desarrollador:** Este es un objeto a modo de disculpa para ShadowCat8651 por no dejarlo jugar contra el Wither en un servidor de pruebas.

- Se añade una nueva dimensión:
  - **Los Backrooms:**
    - La generación de esta dimensión no es infinita, pero es procedural y aleatoria según la semilla del mundo, con un límite máximo de 200 bloques de distancia en un área cúbica de generación.
    - Solo es posible ingresar a esta dimensión de forma aleatoria al entrar al mundo (0.5% de probabilidad).
    - Una vez dentro, ocurrirá lo siguiente:
      - Se generarán criaturas de forma constante y aleatoria a tu alrededor.
      - Habrá cofres aleatorios con el siguiente botín:
        - Loot de Ancient City: 16.67% de probabilidad.
        - Loot de Trial Chamber: 16.67% de probabilidad.
        - Loot de Bastiones: 16.67% de probabilidad.
        - Loot de Barco Abandonado: 16.67% de probabilidad.
        - Loot personalizado (16.67% de probabilidad global), que incluye:
          - Poción de Velocidad: 11.11% de probabilidad.
          - Poción de Resistencia al Fuego: 11.11% de probabilidad.
          - Poción de Regeneración: 11.11% de probabilidad.
          - Poción de Fuerza: 11.11% de probabilidad.
          - Manzana Dorada: 18.52% de probabilidad.
          - Manzana Encantada: 11.11% de probabilidad.
          - Manzana de Hierro (A partir del Día 3): 3.70% de probabilidad.
          - Saco Sorpresa de los _Backrooms_: 7.41% de probabilidad.
    - Para salir de esta dimensión, simplemente debes desconectarte del mundo y volver a entrar.
    - Permanecer mucho tiempo en esta dimensión infligirá Veneno Fatal.
    - No es posible construir ni destruir bloques en esta dimensión.
- Existe un 1% de probabilidad de que, al entrar al mundo, ocurra un evento secreto.

# Cambios del Día 1:

- Se bloquea la exploración y la construcción en un radio de 5000x5000 (en las coordenadas X y Z) y a una altura máxima de la capa 120. Esto aplica a todas las dimensiones.
- Los peces globo ahora aparecen en cualquier cuerpo de agua.
- Las cabras, abejas, osos polares y ocelotes se vuelven hostiles.
- Las cabras ahora te lanzan mas lejos y mas alto al golpearte correctamente.
- Se añade la mecánica de "Daño por temperatura":
  - Si permaneces más de 5 minutos en un bioma cálido o frío, comenzarás a recibir daño constante hasta que salgas de dicho bioma.

# Cambios del Día 2:

- Recibir daño de un cactus o de bayas dulces aplicará Veneno Fatal y Lentitud durante 10 segundos.
- Los zorros se vuelven hostiles, convirtiéndose en "Zorros Ladrones":
  - Si logran golpearte, te robarán un objeto aleatorio de tu inventario o parte de tu armadura.
  - Hay un 10% de probabilidad de que, al morir, el zorro no suelte el objeto robado.
  - Si el zorro tiene el inventario lleno, dejará caer el objeto.
  - Un zorro que haya robado objetos se vuelve persistente y nunca desaparecerá del mundo.

- Los Phantoms ya no mueren por daño de fuego o lava.
- Minar un mineral de diamante te restará dos corazones de vida.
- Si un rayo impacta en un pararrayos, este explotará.
- Ya no es posible obtener tridentes de forma convencional.
- Las abejas comienzan a generarse de forma natural por el mundo.

# Cambios del Día 3:

- Las vacas y champivaca ahora aplican un empuje potente aleatorio a su alrededor cada 20 segundos.
- Ya no es posible obtener bananos.
- Todos los ahogados portan un tridente y atacan exclusivamente a distancia.
- Las arañas de cueva comienzan a generarse de forma natural.
- Los ataques de los siguientes mobs ahora aplican efectos negativos durante 30 segundos:
  - Zombi momificado: Hambre IV.
  - Stray: Lentitud IV.
  - Parched: Debilidad IV.
  - Bogged: Veneno IV.
  - Slime: Veneno IV.
  - Cubo de magma: Fuego.
  - Frostbite: Deja nieve por donde vaya y Congelamiento IV por 10 minutos.

- Los esqueletos del Wither aparecen en el _Overworld_ y en el _Nether_, equipados con armadura de hierro y una espada de diamante con Filo V.
- Las perlas de Ender ahora causan daño al usarse (drenarán el 50% de tu salud actual).
- Los zombis tienen un 15% de probabilidad de transformarse en _husks_ o _frostbite_ al aparecer.
- Los esqueletos tienen un 15% de probabilidad de transformarse en _strays_, _boggeds_ o _parched_ al aparecer.
- Los gólems de hierro ya no sueltan lingotes de hierro al morir.
- Todavía no es posible invocar al Wither.
- Los zombis y esqueletos se generan con armadura de diamante y encantamientos de alto nivel.
- Los slimes obtienen los efectos de Salto II y Velocidad II.
- Se añade un nuevo item: **Manzana de Hierro**:
  - Se craftea con 8 bloques de hierro y una manzana dorada.
  - Al consumirla, otorga Resistencia III, Regeneración I y Absorción I durante 30 segundos.
  - Emite vibraciones al ser consumida.

# Cambios del Día 4:

- Los Ravagers obtienen Velocidad II y Fuerza II.
- Las brujas son invisibles y pueden teletransportarse (similar a los Enderman, pero con mayor frecuencia) y ahora aparecen en las islas de champiñones. (Las brujas de las raids no tienen la habilidad de teletransportarse).
- Los Evokers reciben mejoras:
  - Tienen Resistencia II.
  - Pueden invocar esqueletos del Wither similar a los Vexes.
  - Si el jugador está muy cerca, alzarán el vuelo y atacarán agresivamente a distancia usando un arco con flechas de Daño Instantáneo II.
  - Al recibir daño, entrarán en un estado de furia en el que atacarán implacablemente a distancia.

- Los Pillagers obtienen Carga Rápida II.
- Los zorros comienzan a aparecer en las islas de champiñones.
- Durante una raid, los illagers son inmunes a las explosiones de los Pillager Bombers.
- Las raids ahora generarán Pillager Bombers.
- Las patrullas naturales tienen un 40% de probabilidad de incluir Pillager Bombers.
- Al morir, los Pillager Bombers pueden sueltar el item "Dinamita Apagada".
- Las brujas en las raids pueden otorgar invisibilidad a sus aliados illagers.
- Ahora puedes activar el efecto de "glowing" a los mobs de las raids con una campana.
	- Este tiene cooldown de uso por 10 segundos por jugador.
	
- Se añaden nuevas criaturas:
  - **Ilusionista:**
    - Tiene 25 corazones (32 puntos de vida).
	- Tiene dos fases por jugador:
		- Si no tienes ceguera, te lo va a dar por medio de magia y si estás en rango.
		- Si tienes ceguera, empezará su ataque falso, donde genera 4 Ilusionistas falsos que te atacarán entre sí con flechas. Y el original se pondrá invisible, hasta que termine el efecto o salgas de radio.
		
	- Al morir, dropea 1 Tótem de la inmortalidad.
	- Tiene un 20% de probabilidad de aparecer en una raid cuando un evocador spawnea en una raid.
  
  - **Pillager Bomber:**
    - Tiene 50 corazones (100 puntos de vida).
    - Lanza un objeto llamado "Dinamita", que funciona como una TNT arrojadiza. Este proyectil puede ser devuelto con un golpe (_parry_), similar a una bola de fuego.
    - La dinamita puede destruir bloques bajo el agua.
    - Posee dos fases: en la primera ataca a distancia, y al llegar a la mitad de su salud, se lanza directamente hacia los jugadores en un ataque suicida.
    - En otros aspectos, su comportamiento es idéntico al de un pillager normal.
      > **Nota:** En ocasiones, esta criatura no logra integrarse correctamente a una raid y queda rezagada. Este es un error propio del juego sin solución por el momento.

  - **Garfield (Minijefe):**
    - Se invoca renombrando a un gato con una etiqueta llamada `Garfield`.
    - Posee una barra de boss.
    - Puede ser montado por zombis bebé.
    - Se desplaza rápidamente sobre el agua y/o lava, y flota en estos.
    - Es inmune a las pociones de daño y veneno.
    - Tiene 425 corazones (850 puntos de vida).
    - No se le puede cambiar el nombre una vez invocado.
    - Es invulnerable a cualquier daño que no sea infligido directamente por un jugador.
    - Su ataque cuerpo a cuerpo inflige 7 corazones (14 puntos de daño).
    - Cada 10 segundos, invoca aleatoriamente a uno de los siguientes grupos de entidades (cerca de él o del jugador):
      - 4 TNTs, 4 Zorros, 4 Abejas, 4 Boggeds, 4 Esqueletos del Wither, 4 Brujas, 4 Saqueadores, 2 Pillager Bomber, 2 Ravagers, 4 Creepers, 4 Vindicadores, 4 Zombis, 4 Arañas de Cueva o 4 Guardianes Ancianos.
	  
    - Cada 10 segundos, genera una explosión a su alrededor (radio de 4 bloques) capaz de destruir bloques bajo el agua.
    - Ataca de forma activa (con multitrack) a jugadores, gólems de hierro o nieve, gallinas, conejos y tortugas bebé. Su rango de detección máximo es de 300 bloques.
    - Al morir, puede soltar uno o varios de los siguientes objetos (las cantidades aumentan con el nivel del encantamiento Botín/_Looting_):
      - Manzana Dorada: 1 a 64 unidades (100% de probabilidad).
      - Bloque de Hierro: 1 a 64 unidades (40% base, hasta 55%).
      - Bloque de Oro: 1 a 64 unidades (25% base, hasta 40%).
      - Manzana de Hierro: 1 a 3 unidades (2% base, hasta 5%).
      - Lasaña: 1 unidad (6% base, hasta 8%).
      - Tótem de la Inmortalidad: 1 unidad (13% base, hasta 19%).
      - Manzana Encantada: 1 a 10 unidades (1% base, hasta 4%).

- Se añaden nuevos objetos:
  - **Polvo de _Allay_:**
    - Se obtiene cuando un Allay muere por fuego.
    - Se puede consumir para obtener Levitación I durante 20 segundos.
    - Puede hornearse para conseguir Carbón Vegetal.
  - **Esencia de Allay:**
    - Se elabora en un soporte para pociones usando Polvo de Allay y una Poción Rara.
    - Al consumirla, otorga Resistencia V por 10 segundos y Levitación III por 20 segundos. Su tiempo de consumo es más lento de lo normal.
  - **Soul Link:**
    - Se fabrica con 8 Polvos de Allay y 1 Tótem de la Inmortalidad.
    - Al usarlo (lo que consumirá la mitad de tu salud actual), permite revivir a un jugador muerto. Sin embargo, establece un vínculo letal: si él muere, tú también morirás, y viceversa.
    - Es un objeto de un solo uso.
  - **Dinamita:**
    - Se obtiene derrotando a los Pillager Bomber.
    - Se obtiene en su estado "apagado". Para activarla, debe colocarse en el suelo y encenderse con un mechero. Si se rompe estando encendida, se obtiene la versión arrojadiza del objeto.
  - **Calavera de Piedra:**
    - Se fabrica con 2 bloques de piedra lisa, 3 de piedra normal y 3 de roca (_cobblestone_).
    - Es un componente necesario para crear la "Calavera de Invocación".
  - **Calavera de Invocación:**
    - Se fabrica con 2 bloques de esmeralda, 3 esmeraldas, 2 ballestas y 1 bloque de diamante.
    - Al activarla mediante la tecla de interacción, inflige 1 corazón de daño y otorga los efectos de Raid Omen durante 10 segundos y Trial Omen durante 15 minutos (los niveles de los efectos son aleatorios).
  - **Lasaña:**
    - Restaura una gran cantidad de saturación.
    - Se obtiene como botín (con suerte) al derrotar a Garfield.
    - Otorga los siguientes efectos por 1 minuto:
      - Absorción V
      - Prisa Minera V
      - Velocidad III
      - Health Boost III
      - Resistencia II

# Cambios del Día 5:

- Se permite el acceso a la dimensión del _Nether_.
- La obtención de netherite está temporalmente bloqueada.
- Los Phantoms ahora se generan si pasas un máximo de 1 noche sin dormir, atacan con mayor frecuencia y poseen Fuerza IV.
- Aparece una nueva criatura: **Soul Ghast**:
  - Es una variante del Ghast tradicional.
  - Tiene 50 corazones (100 puntos de vida).
  - Solo aparece en el bioma del Valle de Arena de Almas (_Soul Sand Valley_).
  - Su explosión es devastadora, puede destruir bloques de alta resistencia (incluyendo la _bedrock_) y aplica Lentitud IV si el ataque impacta al jugador.
  - Al impactar, su proyectil transforma los bloques cercanos en arena de almas o similares, y genera esqueletos, esqueletos del Wither o fuego adicional.
  - Al morir, tiene un 50% de probabilidad base de soltar un "Alma de Fuego" (aumenta hasta un 80% con encantamientos de Botín/Looting).
- Los Blazes evolucionan a la variante **Lord Blaze**:
  - Conservan la base de un Blaze normal.
  - Tiene 50 corazones (100 puntos de vida).
  - Alternan entre combate cuerpo a cuerpo (rango de 2 bloques) y a distancia (rango de 3 bloques).
  - Su ataque cuerpo a cuerpo inflige 6 corazones de daño (12 puntos de vida).
  - Sus bolas de fuego provocan explosiones en un radio de 4 bloques, capaces de destruir cualquier bloque, incluyendo la _bedrock_. (Recibir impactos múltiples es extremadamente peligroso).
  - Tienen la habilidad de invocar a 4 Blazes normales como ataque adicional.
  - Al morir, pueden soltar una "Gema de Blaze" con un 30% de probabilidad base (hasta un 60% con encantamientos de Botín/Looting).
- Se introduce una nueva variante de Piglin: **Armorer Piglin**:
  - Se trata de un Piglin Brute modificado.
  - Tiene 50 corazones (100 puntos de vida).
  - Su ataque cuerpo a cuerpo inflige 7 corazones de daño (14 puntos de vida).
  - Pelea exclusivamente cuerpo a cuerpo y alerta a todos los Piglins cercanos al detectar a un enemigo.
  - Ataca a jugadores, Withers, esqueletos del Wither, gólems de nieve y gólems de hierro.
  - Siempre empuña un "Martillo de Piglin".
  - Cada 20 segundos, activa una habilidad que equipa armaduras aleatorias a todos los Piglins en un radio de 20 bloques, modificando su comportamiento. Esta habilidad no lo afecta a él.
  - Se convierte en un Piglin Zombificado si viaja al _Overworld_.
  - Al morir, soltará lo siguiente:
    - Gema Infernal de Piglin (1 garantizada): 30% de probabilidad de botín base (hasta 60% con Botín/Looting).
    - Martillo de Piglin (1 garantizado): 20% de probabilidad de botín base (hasta 50% con Botín/Looting). Puede soltarse desgastado y/o con encantamientos de muy alto nivel.

- Todos los Piglins, Blazes y Ghasts infligen el doble de daño.
- Los cubos de magma adquieren la capacidad de volar utilizando una hélice, lo que les permite detectar y perseguir a los jugadores desde largas distancias. Solo los cubos de magma de tamaño grande sueltan botín (Gema Infernal de Magma con 30% de probabilidad base, hasta 60% con encantamiento de Botín/Looting).
- Se habilita la invocación del Wither.
- Ya no es posible invocar a Garfield.
- El Wither evoluciona a la variante **King Wither**:
  - Tiene 425 corazones (850 puntos de vida).
  - Los proyectiles de sus cabezas causan explosiones masivas que pueden destruir la _bedrock_.
  - Es inmune al daño de Mazos y Lanzas.
  - Su ataque de embestida aplica Levitación I.
  - Porta la "Corona Infernal", la cual activa habilidades únicas cada 15 a 20 segundos:
    - **Espíritu Rojo:** Regenera brevemente la salud del jefe.
    - **Espíritu Azul:** Le permite destruir absolutamente todos los bloques cercanos.
    - **Espíritu Amarillo:** Aplica un efecto negativo aleatorio a todas las entidades en un radio de 20 bloques. La duración varía entre 1 y 5 minutos, y los niveles entre I y III.
    - **Espíritu Naranja:** Desordena completamente el inventario de los jugadores situados en un radio de 15 bloques.
- Se añade el NPC **Sócrates**:
  - Tiene un 20% de probabilidad de aparecer en el lugar de un Wandering Trader.
  - Tiene 10 corazones (20 puntos de vida).
  - Ofrece intercambios interesantes.
  - Tiene la peculiaridad de "filosofar".
  - Es capaz de robar cultivos plantados u objetos tirados en el suelo.
  - Duerme durante la noche.
  - Al morir, genera un esqueleto en su lugar.
- Los slimes se vuelven mucho más agresivos.
- Se añaden nuevos objetos relacionados al _Nether_:
  - **Corona Infernal:**
    - Se fabrica con 3 Gemas Infernales, 1 Alma de Fuego y 1 Corona Infernal Vacía.
    - Llevarla en el inventario otorga pasivamente:
      - Fuerza II (Solo activo en el _Nether_ y _End_).
      - Resistencia II (Solo activo en el _Nether_ y _End_).
      - Resistencia al Fuego.
      - Inmunidad total al daño por temperatura.
    - No se destruye con el fuego o la lava, pero **sí** puede ser destruida por explosiones.
  - **Corona Infernal Vacía:**
    - Se obtiene como recompensa al derrotar al King Wither.
    - Inmune al fuego, pero vulnerable a las explosiones.
  - **Gema Infernal:**
    - Inmune al fuego, pero vulnerable a las explosiones.
  - **Alma de Fuego:**
    - Inmune al fuego, pero vulnerable a las explosiones.
  - **Martillo de Piglin:**
    - Inflige 4 corazones de daño base (8 puntos de vida).
    - Es reconocido por el juego como una espada de _netherite_.
    - Permite los mismos encantamientos que una espada (el coste base en la mesa es de 10 niveles).
    - Posee una durabilidad altísima (5000 usos).
    - Se puede reparar en un yunque usando otro martillo o mediante el encantamiento Reparación (_Mending_).
  - **Slime Derretido:**
    - Se obtiene fundiendo bolas de slime en cualquier tipo de horno.
  - **Perla Viscosa:**
    - Funciona como una perla de Ender, pero con mayor velocidad de vuelo y gravedad.
    - Tiene un cooldown reducido de 0.95 segundos.
    - No inflige daño al jugador al teletransportarse.
    - Tiene un 30% de probabilidad de generar un slime en el punto de impacto.
    - Se fabrica combinando 8 bolas de Slime Derretido y 1 perla de Ender.

# Cambios del Día 6:

- Ahora los Wardens pueden aparecer de forma natural en la _Deep Dark_, aunque con una probabilidad muy baja.
- Las abejas dejan de generarse de forma natural en el mundo.
- Se habilita nuevamente la obtención de netherite.
- Los items de netherite ahora son irrompibles.
- El daño por lava restará 5 corazones de vida por tic.
- El daño por fuego restará 3 corazones de vida por tic.
- Al extraer Ancient Debris, se generará lava y un Silverfish en su lugar.
- Los Endermites y Silverfish reciben los siguientes cambios:
  - Son inmunes al daño por fuego y lava.
  - Su ataque inflige 10 corazones de daño (20 puntos de vida).
  - Son mucho más rápidos y agresivos.
  - Tienen 60 corazones (120 puntos de vida).
  
- Los Hoglins reciben los siguientes cambios:
  - Su ataque inflige entre 4.2 y 7.5 corazones de daño (de 9 a 15 puntos de vida).
  - Su frecuencia de aparición disminuye.
  - Poseen los efectos de Fuerza IV, Resistencia y Velocidad III de forma permanente.
  - Su radio de ataque se ha incrementado a 3 bloques.
  - Atacan cada 1.1 segundos.
  - Solo pueden recibir daño cuerpo a cuerpo; son completamente inmunes al fuego, las explosiones y otras fuentes de daño.
	- Debido a esto, ahora pueden ir por la lava.
	- Cualquier proyectil se refleja en el, debido a esto.
	
  - Tiene 25 corazones. (50 puntos de vida)
  - Al golpear a una entidad, destruirán cualquier bote o vagoneta cercano en un radio de 10 bloques.
  - Al morir, tienen un 25% de probabilidad de soltar un Colmillo de Hoglin. Este objeto incluye por defecto los encantamientos: Perdición de los Artrópodos, Castigo y Filo V.
  
- Se añade un nuevo objeto:
  - **Colmillo de Hoglin:**
    - Inflige 5 corazones de daño base (10 puntos de vida).
    - Posee 2032 puntos de durabilidad.
    - Admite los mismos encantamientos que una espada (el coste base en la mesa de encantamientos es de 20 niveles).
    - El juego lo clasifica técnicamente como una espada de netherite.
    - Se puede reparar en un yunque usando otro colmillo o mediante el encantamiento Reparación (_Mending_).
    - Inmune al fuego, pero vulnerable a las explosiones.

# Cambios del Día 7:

- Las vacas se vuelven hostiles.
- Las siguientes criaturas ahora son hostiles y explotarán si te acercas demasiado a ellas:
  - Allay
  - Armadillo
  - Ajolote
  - Murciélago
  - Camello
  - Pez (todas sus variantes genéricas)
  - Gólem de Cobre
  - Mula
  - Burro
  - Rana
  - Calamar
  - Calamar Brillante
  - Caballo
  - Champiñaca (_Mooshroom_)
  - Ocelote
  - Loro
  - Conejo
  - Salmón
  - Sniffer
  - Strider
  - Renacuajo (_Tadpole_)
  - Pez Tropical
  - Tortuga
  - Wandering Trader
  - Camello Zombificado
  - Sócrates (NPC)

- Los Happy Ghasts se transformarán en Soul Ghasts; tendrán un margen de 10 segundos antes de completar la transformación.
- Las gallinas se vuelven hostiles, explotan al acercarse y poseen una textura diferente.
- Las ovejas evolucionan a la variante **Polly**:
  - Son inmunes al empuje.
  - Tienen la capacidad de recoger objetos tirados en el suelo.
  - Destruyen cualquier bloque que se cruce en su camino.
  - Tienen el efecto de Velocidad II.
  - Al morir, generan una TNT encendida en su posición.
  - Son extremadamente hostiles y su velocidad de ataque es muy alta.
  - Si reciben el ataque de una vaca, mutan a la variante **Iron Polly**:
    - Tienen 100 corazones (200 puntos de vida).
    - Infligen 10 corazones de daño base (20 puntos de vida).
    - Son inmunes al daño por explosiones.
    - Pueden volar.
    - Al morir, generan un Cristal del End.

- Los gatos y los lobos se vuelven hostiles durante la noche, obteniendo los efectos de Fuerza V y Velocidad III. Regresan a la normalidad al amanecer.
- Los delfines se vuelven hostiles. Si logran golpearte, ocurrirá lo siguiente:
  - Te anularán el efecto de Respiración Acuática durante 2 minutos (este tiempo de penalización se acumula por cada golpe recibido).

- Todos los Piglins y Piglins Zombificados se vuelven hostiles de forma incondicional (independientemente de la armadura de oro que lleves) y estarán equipados con hachas de netherite.
- Los Piglin Brutes tienen un 20% de probabilidad de soltar manzanas encantadas al morir (esta probabilidad puede aumentar hasta un 50% con encantamientos de Botín/Looting).
- Los ahogados ahora sueltan lingotes de oro en lugar de cobre.
- Todos los caballos y camellos normales son reemplazados en el mundo por sus variantes no muertas: caballos zombis, caballos esqueletos y camellos zombis:
  - Estas variantes no muertas (caballos y camellos) reciben los siguientes cambios:
  - Se vuelven hostiles.
  - Si logran golpearte, te aplicarán los efectos de Náuseas, Fatiga y Veneno Fatal durante 1 minuto, y generarán un mob respectivo en tu posición como zombies o esqueletos.

- La mecánica de daño por temperatura se intensifica: ahora inflige 4 corazones de daño base y su duración máxima es de 2 minutos.
- Las arañas normales y de cueva generarán un bloque de telaraña en tu posición cada vez que logren golpearte.

# Cambios del Día 8:

- Ahora el creeper fue reemplazado por sus siguientes variantes:
  - Creeper Radio-Activo:
    - Si explota, deja una nube de daño constante que te quitará 4 corazones por tick en un radio de 12 bloques.
    - Los bloques rotos serán reemplazados por un "charco de ácido":
      - Si pasas por encima, tendrás Veneno Fatal IV permanente.
	  - Iran consumiendo los bloques por donde vayan hasta extingirse.
	  
  - Creeper Obsidiana:
    - Si explota, genera un cubo de obsidiana que rompe todo a su paso.
  - Creeper Debuff:
    - Al explotar, genera una nube negra de un radio de 12 bloques que te añade todos los efectos negativos del juego durante 10 segundos.
  - Creeper Mommy:
    - En su versión grande, tiene una explosión muy grande y, al explotar, deja Bebés de un rango más pequeño.
    - Los pequeños tendrán Velocidad V y Resistencia III.
    - Es mejor que no estén cargados o que no los cargues porque puede ser peor.
  - Creeper Ninja:
    - Este te puede detectar independientemente de la distancia y tendrá invisibilidad; solo cuando están cerca, serán visibles.
    - Tienen Velocidad III.
    - Están cargados.
    - No tienen sonidos sino hasta morir.

- Los aldeanos ya son hostiles.
- Las manzanas encantadas ahora tienen 50% de probabilidad de darte Daño Instantáneo al ser consumido.
- Las manzanas doradas ahora dan regeneración II por 7 segundos, resistencia I por 1 minuto, absorción II por 2 minutos.
- Los golems de hierro ahora tienen Fuerza IV y Resistencia I.
- Si los golems de hierro son dañados, se teletransportan al jugador más cercano en un radio de 100 bloques.
- Las Arañas de Cueva ahora tienen Fuerza III y Velocidad II. Tienen encima un zombi bebé, y tambien lo siguiente:
  - Armadura de diamante con Protección IV.
  - Si la araña o el zombie te atacan, te eliminarán todos los efectos.
  
- Las pociones de las brujas ahora son de nivel X.
- Las brujas son inmunes a sus mismas pociones.

# Cambios del Día 9:

- Los Cubos de Azufre ahora explotan cada 5 minutos.
- Los pandas aplican el mismo nivel de empuje en sus ataques que las vacas.
- Los gatos generan Creepers durante la noche cada 15 segundos. Sin embargo, esto no es permanente, ya que estos Creepers pueden desaparecer abruptamente.
- Los Phantoms ahora aparecen siendo montados por un esqueleto del Wither.
- Las abejas aparecerán siendo montadas por un esqueleto.
- Los esqueletos del Wither ahora pueden lanzar cabezas de Wither.
- Los esqueletos ahora pueden lanzar bolas de fuego.
- Los zombis ahora están equipados con hachas de diamante con el encantamiento Filo X. Si logran golpearte, desordenarán tu inventario de forma aleatoria.
- Los Piglins y los Armorer Piglins tienen un 1% de probabilidad de generarse como Piglin Brutes.
- Los Vexes invocados por un Evoker, en lugar de morir al expirar su tiempo o desaparecer, se transformarán en Allays.
- Los esqueletos tienen un 10% de probabilidad de soltar un arco con Poder XII al morir.
- Se introduce una nueva mecánica: al morir un jugador, se activa el evento de penalización **Las Marcas del Abismo**.
  - Estos efectos duran 10 minutos, son acumulables y afectarán al jugador incluso si se desconecta del servidor.
  - Las mecánicas de las marcas son las siguientes:
    - **Garras del Vacío:** Al recibir este debuff, uno de los objetos de tu inventario quedará bloqueado. De forma progresiva, y dependiendo del nivel de combo, todo el inventario podría llegar a bloquearse.
    - **Erosión del Alma:** Al recibir este debuff, tu nivel de saturación se agotará más rápido. La intensidad aumenta drásticamente según el nivel de acumulación.
    - **Sombras Voraces:** Al recibir este debuff, todas las criaturas que te ataquen obtendrán los efectos de Velocidad y Fuerza. La intensidad aumenta según el nivel de acumulación.
    - **Engaño del Coloso:** Al recibir este debuff, tu velocidad de movimiento se reducirá y tu tamaño aumentará ligeramente. La intensidad aumenta según el nivel de acumulación.
    - **Hambre Insaciable:** Al recibir este debuff, sufrirás de hambre constante y tu personaje comenzará a consumir alimentos de forma automática (sin que lo controles). La intensidad aumenta según el nivel de acumulación.
    - **Ojos del Abismo:** Al recibir este debuff, la primera fila de tu inventario quedará bloqueada. A medida que el efecto se intensifique, se bloquearán progresivamente más espacios, pudiendo llegar a afectar a todo el inventario.
    - **Furia Desquiciada:** Al recibir este debuff por primera vez, tu visión se tornará roja, podras atacar jugadores y se reducirá gradualmente. Infligirás más daño, pero tus herramientas (y eventualmente tu armadura, dependiendo de la acumulación) tendrán una alta probabilidad de romperse.
  - **Nota:** Todas estas mecánicas son acumulables tanto en duración como en nivel. A mayor nivel, mayor será la intensidad y la duración del debuff.
- Se añade un nuevo objeto:
  - **Enciclopedia:**
    - Se fabrica con 4 Almas de Fuego y 1 Libro y Pluma.
    - Su función principal es mostrar en pantalla el estado actual de los debuffs acumulados al usar el objeto.
    - No tiene durabilidad y puede usarse de forma ilimitada en cualquier momento.

# Cambios del Día 10:

- Ahora es posible obtener Pizarra Profunda Reforzada (_Reinforced Deepslate_) al minarla; este bloque es completamente inmune a cualquier tipo de explosión.
- La mesa de encantamientos ha desaparecido del mundo y ya no puede ser utilizada.
- Los Soul Ghasts ahora se generan en cualquier bioma del _Nether_.
- Las llamas se vuelven hostiles. Su escupitajo inflige un daño masivo capaz de matarte de un solo golpe. Poseen Resistencia IV.
- Los Ravagers conservan sus mejoras anteriores y además obtienen Fuerza X, Impulso de Salto I y Resistencia III. Ahora repelen los proyectiles y destruyen cualquier bloque a su paso.
- Los Enderman se vuelven criaturas completamente hostiles. Son inmunes al daño por agua, lava o fuego, y poseen los efectos de Fuerza V, Resistencia y Velocidad II. Y ya no pueden ser detenidos por barcos. Y son maniacos y pueden poner y quitar cualquier bloque cada 1 segundo.
- Los Piglins normales tienen un 15% de probabilidad de generarse como Piglin Brutes.
- Los Piglins Brutes ahora tienen su variante bebe con un 5% de probabilidad de aparecer. Si se montan en cualquier mob, este no es hostil.
- Los Piglin Brutes reciben un rediseño importante con las siguientes habilidades:
  - Puede ser montado hasta maximo 5 bebes Piglins.
  - Tienen la capacidad de usar Perlas Viscosas.
  - Se generan equipados con una armadura completa de netherite con encantamientos aleatorios de alto nivel.
  - Disponen de un arsenal variado para ataques cuerpo a cuerpo (con encantamientos de alto nivel):
    - Hacha de netherita (50% de probabilidad).
    - Martillo de piglin (50% de probabilidad).
    - Colmillo de hoglin (50% de probabilidad).
    - Lanza de netherita (10% de probabilidad).
    - Mazo con el encantamiento Ráfaga de Viento (_Wind Burst_) I (50% de probabilidad).
	
  - Pueden ser montados por Piglins Bebes.
  - Pueden atacar a distancia con un arco, disparando flechas con los siguientes efectos: Lentitud, náuseas, veneno, wither, infestación o daño instantáneo II.
  - Tienen la capacidad de romper bloques para alcanzarte si te quedas inmóvil o te escondes bajo tierra.
  - Son completamente inmunes a todo el daño, **excepto** al provocado por explosiones.
  - Tienen 175 corazones (350 puntos de vida).
  - Puede hacer ataques críticos como el jugador.
  - Hace 12.5 corazones de daño no crítico. (25 puntos de vida)
  - Hace 15 corazones de daño crítico. (30 puntos de vida)
  - Tienen probabilidad de generarse portando un tótem de la Inmortalidad.
  - Su cooldown de ataque a melee es de 0.75 segundos.
  - Una vez tenga 37.5 corazones (75 puntos de vida), este empezará a correr y regenerarse con varios ítems y pociones. Y cuando vuelva a tener 50 corazones (100 puntos de vida), volverá a atacar.
  - Son hostiles con todos los mobs, incluida el alma en pena. Pero ignora mobs imposibles de matar.
  - Puede robar ítems tirados en el suelo.
  - Reflejan todo tipo de proyectiles.
  - Puede escalar bloques si lo ve necesario.
  - Puede abrir y cerrar, o romper puertas si ve necesario.
  - Ataca a huevos de tortuga, saltando sobre ellos.
  - Suelta 20 puntos de experiencia al morir.
  
- Los efectos otorgados por las Manzanas de Hierro se actualizan:
  - Health Boost V durante 30 segundos.
  - Salud Instantánea I durante 1 segundo.
  - Resistencia III durante 30 segundos.
  - Regeneración III durante 5 segundos.
- La receta de fabricación de las Manzanas de Hierro ha sido eliminada.
- Se añade un nuevo conjunto de protección: **Armadura Cautelosa**
  - **Casco:** Evita que los Enderman te ataquen.
  - **Pechera:** Otorga Resistencia IV e incrementa la resistencia al empuje. No llevarla equipada aplica el efecto de Debilidad II al jugador.
  - **Pantalones:** Otorgan Prisa Minera III. No llevarlos equipados aplica el efecto de Fatiga Minera I.
  - **Botas:** Otorgan Velocidad II. No llevarlas equipadas aplica el efecto de Lentitud II.
  - **Conjunto completo (Kit):** Si llevas toda la armadura puesta, obtienes Health Boost X. De lo contrario, si te encuentras en la dimensión del _End_ sin el conjunto completo, sufrirás Veneno Fatal I.
  - Toda la armadura es totalmente irrompible e inmune al fuego y a la lava.
  - **¡Atención!** Ninguna pieza de este conjunto es inmune a las explosiones.
- Para obtener piezas de la Armadura Cautelosa, debes derrotar a las siguientes criaturas (probabilidades por pieza):
  - Llama: 10% de probabilidad base (aumenta con el encantamiento de Botín/Looting).
  - Enderman: 5% de probabilidad base (aumenta con el encantamiento de Botín/Looting).
  - Piglin Brute: 35% de probabilidad base (no se ve afectada por el encantamiento de Botín/Looting).
  - Ravager: 35% de probabilidad base (aumenta con el encantamiento de Botín/Looting).
- Se añaden nuevos discos de música:
  - **Silla Remix:** Se obtiene al derrotar a Skuartus con un 15% de probabilidad (probabilidad afectada por Botín/Looting).
  - **Música de Fiesta:** Se obtiene al derrotar a un Armorer Piglin con un 15% de probabilidad (probabilidad afectada por Botín/Looting).

# Cambios del Día 11:

- El bloqueo mundial de exploración y construcción ha sido quitado.
- La dimensión del _End_ queda desbloqueada para todos. Esta dimensión es considerada el bioma más frío, por lo que afecta severamente a las mecánicas de temperatura. El agua ya no es persistente aquí.
- En el _End_ ahora se generan de forma natural los siguientes mobs:
  - Creepers (a excepción del Creeper de Obsidiana).
  - Zorros.
  - Gallinas.
- Las cabras obtienen el efecto de Fuerza X.
- Al intentar dormir, existe un 70% de probabilidad de que se generen 3 Phantoms directamente sobre ti.
- Al usar una caña de pescar, existe un 50% de probabilidad de generar una cabra en tu posición.
- Ya no es posible obtener nuevas piezas de la Armadura Cautelosa.
- El acceso a las islas exteriores del _End_ está bloqueado permanentemente (tanto antes como después de derrotar al dragón).
- El centro de la isla principal (0, 0) no se puede construir o poner bloques.
- Se añade una nueva estructura exclusiva en el _End_:
  - **La Casa de la Enfermera:**
    - Contiene un cofre con botín de alto valor.
    - Contiene un soporte de armaduras equipado con equipo aleatorio y poderoso.
    - En su interior se encuentra el NPC **Enfermera Brillante**:
      - Si le entregas 1 diamante, te otorgará Regeneración V, Resistencia IV y Fuerza IV durante 5 minutos.
      - Este intercambio tiene un cooldown de 5 segundos entre usos; no se puede enviar _spam_ al NPC.
	  
- El Dragón del Ender sufre una mutación masiva y es reemplazado por el jefe **RoyerBot**, el cual recibe los siguientes cambios:
  - Tiene 1750 corazones (3500 puntos de vida).
  - Es vulnerable al encantamiento Perdición de los Artrópodos.
  - Al recibir ataques cuerpo a cuerpo, existe la probabilidad de reflejar el daño directamente al jugador (efecto de espinas).
  - Al romper un cristal, rompera el pilar entero de obsidiana. Sin embargo, habrá consecuencias, ya que a partir de ese momento, ahora aparecerán llamas constantemente donde previamente estaba el pilar. Convirtiéndolo en un generador infinito de llamas durante toda la pelea. Estas llamas estarán colgando de los pilares y su tiempo de disparo es de 4 segundos.
  - **Fase 1 (Proyectiles normales):** Al impactar, los proyectiles del dragón ahora pueden generar:
    - Nube persistente de daño morada estándar.
    - Un efecto de Náuseas sobre el jugador.
    - Generación de Wardens.
    - Generación de arañas montadas por zombis.
    - Generación de trampas para osos.
  - **Fase 2 (Al alcanzar la mitad de su vida):** Los proyectiles incluirán todos los efectos de la Fase 1, más los siguientes:
    - Ataque de Conduit.
    - Lluvia masiva de Tótems.
    - Lluvia de objetos (Manzanas doradas, Manzanas encantadas, Perlas Viscosas o Manzanas de Hierro).
    - Generación de Piglin Brutes.
    - Generación de Iron Pollys.

  - **Mecánicas de ataques especiales de RoyerBot:**
    - **Ataque de Náuseas:** Inicia un conteo regresivo indicado mediante sonidos, acompañado de un efecto de Náuseas de 10 segundos. Antes de que termine el conteo, el jugador debe obligatoriamente agacharse; de lo contrario, recibirá un daño masivo.
    - **Ataque de Conduit:** Utiliza el mismo sistema de conteo regresivo por sonido. Al finalizar el tiempo, todas las entidades (incluidos los jugadores) serán teletransportadas forzosamente al centro de la isla.
    - **Wardens Invocados:** Los Wardens generados por el dragón no aplican el efecto de Oscuridad. Tienen un tamaño reducido y son más rápidos, pero infligen menos daño y tienen menor salud base.
    - **Destrucción de Cristales:** Si se destruye un Cristal del _End_, generará una llama en su posición. Además, la zona de la explosión seguirá generando llamas de forma periódica.
    - **Trampas para osos:** Trampas arrojadas al suelo. Si pisas una, quedarás inmovilizado durante 5 segundos y sufrirás daño progresivo. Estas trampas pueden ser destruidas atacándolas.

- Se añaden nuevos discos de música:
  - **Athazagoraphobia:** Se obtiene como recompensa garantizada al derrotar a RoyerBot.

# Cambios del Día 12:

- Ya no es posible obtener ninguna de las variantes de papas de forma convencional.
- Se desbloquea el acceso a las islas exteriores del _End_.
- La papa envenenada ahora otorga Resistencia V durante 5 segundos y puede consumirse en cualquier momento (incluso si la barra de hambre está llena).
- Consumir una zanahoria dorada ahora aplicará el efecto de Daño Instantáneo.
- Consumir cualquier tipo de carne cocinada aplicará el efecto de Veneno Fatal durante 1 minuto.
- Consumir un pastel de calabaza aplicará el efecto de Náuseas durante 5 minutos.
- Las remolachas ahora restauran una cantidad masiva de saturación.
- Cada 5 minutos, los Shulkers tienen la capacidad de generar Phantoms, Vexes y Allays en su propia posición.
- Los proyectiles de los Shulkers ahora causan una destrucción masiva; al impactar contra cualquier entidad o superficie, romperán todos los bloques en un radio cúbico enorme.
- La velocidad de disparo de los Shulkers se ha incrementado.
- Si un Vex logra golpearte mientras te encuentras en la dimensión del _End_, te aplicará Lentitud X durante 1 minuto.
- Los Allays que se encuentren en la dimensión del _End_ poseerán invisibilidad permanente y robarán los objetos que estén tirados en el suelo.
- Los Shulkers ahora tienen un 50% de probabilidad de soltar su Shulker Shell al morir.
- Los gólems de nieve ahora se generan de forma natural en el _End_ y presentan los siguientes cambios:
  - Son completamente hostiles hacia los jugadores.
  - Si una de sus bolas de nieve te impacta, sufrirás una gran cantidad de daño y serás teletransportado forzosamente a la posición del gólem.
  - Poseen el efecto de Resistencia IV permanente.
- Se añaden nuevos discos de música:
  - **Disco Final:**
    - Se obtiene al derrotar Shulkers con un 15% de probabilidad (esta probabilidad aumenta si se usa el encantamiento de Botín/Looting).

# Cambios del Día 13:

> Nota: No existe registro publico de estos cambios. Por ende, el addon termina en el Dia 12. ¡Gracias por Jugar!

# Cambios del Día 14:

> Nota: No existe registro publico de estos cambios. Por ende, el addon termina en el Dia 12. ¡Gracias por Jugar!

# Cambios del Día 15:

> Nota: No existe registro publico de estos cambios. Por ende, el addon termina en el Dia 12. ¡Gracias por Jugar!

- Att: HaJuegos
