## Comandos disponibles en el add-on

> **Aviso importante:** Todos los comandos detallados a continuación requieren que el mundo tenga los **Trucos Activados** y que el jugador que los ejecute cuente con permisos de **Operador**.

---

### `/autoban`
Activa o desactiva el sistema de baneo automático en el servidor.

* **Sintaxis:** `/autoban <banState: boolean>`
* **Notas adicionales:**
  * Por defecto, este sistema siempre esta **activado** en mundos nuevos.
  * El valor que asignes es persistente (se conservará en el mundo hasta que decidas cambiarlo nuevamente mediante este comando).

---

### `/hitboxes`
Altera el estado visible de las hitboxes para un jugador en específico.

* **Sintaxis:** `/hitboxes <state: boolean>`
* **Notas adicionales:**
  * Este comando esta disponible sin activar los trucos y esta para todos los jugadores.
  
---

### `/checkdeaths`
Permite revisar más a detalle todas las muertes registradas en el mundo.

* **Sintaxis:** `/checkdeaths`
* **Notas adicionales:**
  * Este comando es principalmente usado como depuración en caso de querer comprobar las muertes que estén disponibles para el sistema del soul link.

---

### `/seed`
Permite revisar la semilla del mundo.

* **Sintaxis:** `/seed`
* **Notas adicionales:**
  * No existía en vanilla, así que lo hice.
  * Necesitas permisos de administrador para usarlo.
  
---

### `/changedeaths`
Con fines de depuración, permite la eliminación de datos internos de jugadores que hayan muerto previamente en el add-on, por si algo sale mal.

* **Sintaxis:** `/changedeaths`
* **Notas adicionales:**
  * Es un formulario; se pedirá dos veces la confirmación en caso de ser un error. Esta acción es permanente.
  * Esto no actualiza el scoreboard visible para todos los jugadores; eso requiere un cambio manual.

---

### `/removelinked`
Con fines de depuración, permite la eliminación de datos internos de jugadores que se hayan linkeado en el add-on, por si algo sale mal.

* **Sintaxis:** `/removelinked`
* **Notas adicionales:**
  * Es un formulario; se pedirá dos veces la confirmación en caso de ser un error. Esta acción es permanente.
  * Esto no actualiza el scoreboard visible para todos los jugadores; eso requiere un cambio manual.

---

### `/changedebuffs`
Con fines de depuración, permite activar o desactivar el sistema de debuffs en el servidor en el Día 9.

* **Sintaxis:** `/changedebuffs <newState: boolean>`
* **Notas adicionales:**
  * Por defecto, este sistema siempre esta **activado** en mundos nuevos.
  * El valor que asignes es persistente (se conservará en el mundo hasta que decidas cambiarlo nuevamente mediante este comando).
  * Aunque desactives la mecánica, el contador de debuffs seguirá aumentando por muerte y, una vez que este vuelva a activarse nuevamente, se agregarán todos los debuffs pendientes. No lo iba a dejar tan fácil, ¿eh?
  
---

### `/removedebuff`
Con fines de depuración, permite limpiar uno o todos los debuffs de un jugador en concreto en el Día 9.

* **Sintaxis:** `/removedebuff <targetPlayer: PlayerName>`
* **Notas adicionales:**
  * No tiene comprobación de si tiene o no los debuffs; los eliminará igualmente.
  * Si el jugador se desconecta o no es válido, habrá errores.
  
---

### `/reviveply`
Con fines de depuración, permite revivir a un jugador que haya muerto seleccionándolo en el mundo.

* **Sintaxis:** `/reviveply <targetPlayer: PlayerName>`
* **Notas adicionales:**
  * No agregarán un revivir pendiente; es algo manual y elimina su registro del add-on en caso de haber.
  * Si hay problemas con revivir al jugador porque no lo deja entrar, usar el comando `/autoban false` para que pueda entrar y revivirlo fácilmente.
  
---

### `/tpspectator`
Comando para teletransportarte a un jugador en modo espectador, sin necesidad de tener operador.

* **Sintaxis:** `/tpspectator <targetPlayer: PlayerName>`
* **Notas adicionales:**
  * Este comando no funciona si no estás en espectador. Ya que ese es el propósito del mismo.
  
---

### `/changeroyerbotfight`
Comando para habilitar o deshabilitar una característica especial de la pelea de RoyerBot en el Día 11.

* **Sintaxis:** `/changeroyerbotfight <feature: FeatureList> <state: boolean> [mobToChange: EntityType]`
* **Notas adicionales:**
  * Las características disponibles para cambiar son las siguientes:
	- `canMobsSpawnOnCrystal`: Esta característica está activa por defecto; es para permitir el spawneo de mobs o llamas después de romper un cristal.
	> **Nota:** aunque actives o desactives esta característica, siempre aparece una llama al momento de romperlo por primera vez. 
	- `canBreakTowersOnCrystal`: Esta característica está activa por defecto; sirve para que una torre se rompa al destruir un cristal.
	- `canDragonKnockback`: Esta característica está activa por defecto; es para que RoyerBot te pueda empujar de muy lejos cuando ataca a melee.
	- `canDragonReflectDamage`: Esta característica está activa por defecto; es para que RoyerBot, cuando lo golpees con su probabilidad, te devuelva su daño.
	- `canSummonLightnings`: Esta característica está activa por defecto; es para mostrar un efecto de rayos por el mapa cuando RoyerBot pasa a segunda fase.
	- `changeMobSpawnOnCrystal`: Esta característica permite cambiar el mob que va a spawnear cuando un cristal es destruido y si la mecánica está habilitada. Algunas entidades no están permitidas para cambiarse. Requiere el parámetro mobToChange.
	> **Nota:** por defecto, siempre sera una llama o una trader llama.
	
  * Este comando no funciona si no eres operador del mundo.
  * Se puede usar antes o después de la pelea, con fines de nerfear el dragón o configurarlo a tu gusto.
  
---

### `/statistics`
Comando para saber las estadísticas del add-on, principalmente para ver qué tanto llevas completado. ¿Lograrás hacer el 100% del add-on?

* **Sintaxis:** `/statistics`
* **Notas adicionales:**
  * Este comando esta disponible sin activar los trucos y esta para todos los jugadores.

### `/summonfakeplys`
Comando que genera jugadores falsos con razones de testeos de los mismos, totalmente personalizables. Siempre será 1 y con el nombre "FakePly" y siempre estará en modo survival.

* **Sintaxis:** `/summonfakeplys (opcional)<cantidad a generar> (opcional)<nombre del jugador falso>`
* **Notas adicionales:**
  * Este comando está disponible solo con los trucos activos y está para el owner del mundo.
  * Este comando principalmente se diseñó para depuración; no es recomendable usarse en partidas reales.