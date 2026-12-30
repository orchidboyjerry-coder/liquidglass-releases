<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Una pequeña herramienta de Windows que da a Codex, Grok Bot, Obsidian y Telegram el mismo aspecto de cristal líquido (<code>v3.3.49</code>)</strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md"><strong>Español</strong></a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Descargar LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">Página de la versión v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Gratuito solo para uso personal. Se prohíbe cualquier uso comercial.**
>
> La [licencia](./LICENSE) prohíbe todo uso comercial directo o indirecto, incluido el uso interno en empresas, los servicios de pago, la inclusión en paquetes comerciales y la reventa.
>
> Estas condiciones se aplican al nuevo material publicado bajo esta licencia. La versión v3.3.48 conserva su [licencia MIT original](./notices/MIT-LiquidGlass.txt). Se mantienen los derechos ya concedidos.

## Novedades de v3.3.49

- **Menos trabajo al dibujar el grafo.** Cuando los lienzos de la ventana principal de Codex y del visor derecho están alineados y no hay nodos resaltados, se hacen menos copias de la capa completa del grafo animado.
- **Posiciones sincronizadas.** Ambos paneles comparten las coordenadas de los nodos y se envían menos avisos duplicados. Se corrigió el salto de los nodos a su posición anterior al mover el puntero por primera vez al visor derecho después de que el grafo se moviera.
- **Mismo aspecto y controles.** Se conservan los nodos, los enlaces, el resaltado al pasar el puntero, el arrastre y los modos claro, oscuro y del sistema. Las 72 imágenes comparadas en pruebas aisladas coincidieron con las referencias. El rendimiento depende del equipo y de la carga de trabajo.

<details>
<summary>Verificar la descarga de v3.3.49</summary>

- [Descargar esta versión · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2.718.208 bytes
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [Manifiesto de actualización](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

</details>

<details>
<summary>Notas de la versión v3.3.48</summary>

Abre las cuatro aplicaciones desde la bandeja del sistema o elige una por su nombre. Se corrigen el inicio de Codex instalado desde Microsoft Store y una falsa alerta de conflicto en Grok Bot. Obsidian puede abrirse antes de elegir una bóveda. Telegram muestra por separado el estado del marco y del tema del chat.

</details>

<details>
<summary>Notas de la versión v3.3.44</summary>

**BigBBoy Liquid Glass v3.3.44** une cuatro aplicaciones en un mismo estilo de cristal líquido, con modos claro y oscuro que cambian a la vez.

### Novedades

1. **Chats de Grok Bot más limpios**: Se mejoraron la barra de entrada y la vista previa de respuesta, y se corrigieron las burbujas sobrantes en el texto y en la barra lateral, además del texto que se salía del marco.
2. **Tablas de Codex más claras**: Se corrigieron las tablas con tinte erróneo. Los colores siguen los cambios de estado para distinguir aprobado, parcial y fallido.
3. **Conexiones más estables**: Se corrigió la ráfaga de conexiones cortas causada por un bucle de detección de páginas que se reiniciaba demasiado pronto.
4. **Sincronización de tema más fluida**: Se mejoró el cambio conjunto entre claro y oscuro y el cambio de grafo entre varias bóvedas de Obsidian.
5. **Actualizaciones más fiables**: Se unificó el número de versión en la aplicación, las propiedades del archivo y el manifiesto, y se mejoró la recuperación tras un fallo.

</details>

### Capturas

Las vistas de Grok Bot y Codex de abajo se generaron con los estilos reales de la versión v3.3.44 y texto de ejemplo.

<p align="center">
  <img src="./assets/demo-light.png" alt="Modo claro" width="780" /><br/>
  <sub><b>Modo claro</b> · Cristal translúcido gris plateado</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="Modo oscuro" width="780" /><br/>
  <sub><b>Modo oscuro</b> · Capas sutiles de cristal sobre un fondo oscuro</sub>
</p>


### Notas

- En la primera conexión, BigBBoy Liquid Glass puede reiniciar Codex y Grok Bot, así que guarda antes tu trabajo.
- El menú de la bandeja solo está disponible en chino simplificado por ahora.
- Este repositorio solo ofrece el programa compilado y no contiene código fuente.

---

## Funciones y uso

### 1. Codex y su navegador integrado

Aplica un estilo de cristal líquido uniforme a la ventana principal de Codex y a su navegador integrado, con el grafo de Obsidian de fondo.

### 2. Grok Bot

Cambia la barra lateral, las burbujas, la barra de entrada y la barra de título a la misma paleta de cristal.

### 3. Obsidian

Añade los estilos de cristal y un plugin complementario de puente del grafo a tus bóvedas autorizadas sin modificar tus notas.

### 4. Telegram

Crea un tema de Telegram a juego con la misma paleta de cristal, manteniendo un fondo de chat sobrio.

### 5. Claro y oscuro

Elige claro, oscuro o seguir a Windows en Apariencia y las aplicaciones cambian juntas.

### 6. Actualización con un clic

Elige Buscar actualizaciones en la bandeja. Tras confirmar, descarga, verifica, reemplaza y reinicia automáticamente.

---

## Referencia rápida

| Objetivo | Cómo |
| --- | --- |
| Iniciar | Haz doble clic en `LiguidGlass.exe`; queda en la bandeja del sistema |
| Ver el estado de conexión | Abre el menú de la bandeja: ● conectado, ○ sin conexión |
| Cambiar entre claro y oscuro | Menú de la bandeja → 外观 (Apariencia) |
| Encontrar el tema de Telegram | Menú de la bandeja → Telegram |
| Actualizar a una nueva versión | Menú de la bandeja → 检查更新 (Buscar actualizaciones) |
| Salir | Menú de la bandeja → 退出 (Salir) |

---

## Instalación y primeros pasos

### Opción 1: descargar y ejecutar

1. Descarga `LiguidGlass.exe` desde [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49).
2. Guárdalo en una carpeta fija y haz doble clic.
3. Selecciona las aplicaciones y autoriza solo las bóvedas de Obsidian de confianza. Aplica el tema en Telegram antes de confirmarlo.

### Opción 2: actualización con un clic para usuarios actuales

Si ya usas BigBBoy Liquid Glass, solo elige 检查更新 (Buscar actualizaciones) en el menú de la bandeja.

### Primeros pasos

1. **Comprueba las conexiones**: abre el menú de la bandeja y busca ● junto a cada aplicación.
2. **Elige el aspecto**: claro, oscuro o sistema en Apariencia.
3. **Aplica el tema de Telegram**: localiza el archivo desde la bandeja y ábrelo y aplícalo en Telegram.

---

## Licencia

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex, Grok Bot, Obsidian y Telegram pertenecen a sus respectivos propietarios y esta herramienta no está afiliada a ellos.
