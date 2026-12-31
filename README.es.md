<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Herramienta desarrollada en Rust para aplicar un estilo de cristal líquido a cuatro aplicaciones de Windows x64 y sincronizar el grafo de Obsidian con Codex · <code>v3.3.50</code></strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md"><strong>Español</strong></a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Descargar LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">Página de la versión v3.3.50</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Gratis solo para uso personal. Se prohíbe estrictamente cualquier forma de uso comercial.**
>
> La [licencia](./LICENSE) prohíbe todo uso comercial directo o indirecto, incluido el uso interno en empresas, los servicios de pago, la inclusión en paquetes comerciales y la reventa.
>
> Estas condiciones se aplican al nuevo material publicado bajo esta licencia. La versión v3.3.48 conserva su [licencia MIT original](./notices/MIT-LiquidGlass.txt). Se mantienen los derechos ya concedidos.

La mariposa violeta del área de notificación permite gestionar Codex, Obsidian, Grok Bot y Telegram Desktop. Elige las aplicaciones y bóvedas de confianza. El programa recuerda tu selección y se vuelve a conectar cuando se cumplen las condiciones necesarias.

## Novedades de v3.3.50

**Movimiento más fluido del grafo y mejor sincronización entre paneles**

- **Movimiento más uniforme.** El motor en Rust coordina los tiempos. Codex dibuja posiciones intermedias entre dos lecturas reales de Obsidian para reducir los saltos y las pausas en el grafo de fondo.
- **Corrección de los tirones al pasar el puntero.** Los cambios de color y de resaltado de los nodos ya no interrumpen el movimiento del grafo.
- **Paneles sincronizados.** La ventana principal de Codex y el visor integrado de la derecha comparten una misma línea temporal. Si un panel se retrasa, puede ponerse al día por separado.
- **Menos trabajo repetido.** Cuando la estructura no cambia, solo se transmiten las propiedades modificadas. Se reutiliza la memoria para detectar el nodo bajo el puntero y se reducen el procesamiento repetido y las asignaciones de memoria.
- **Se conserva el aspecto original.** Se mantienen todos los nodos, las conexiones, los halos, el arrastre, las capas de cristal, la transparencia y los modos claro y oscuro.

> En una prueba a 60 Hz con 153 nodos y 261 conexiones, durante los primeros 18 segundos se observaron unas 56 actualizaciones de posición por segundo a la izquierda y 60 a la derecha. Con v3.3.49 se registraban unas 26 en cada lado. La medición corresponde a las posiciones dibujadas. El resultado depende del equipo, el tamaño del grafo y la carga de las aplicaciones. Aún puede haber pausas breves.

<details>
<summary>Verificar la descarga de v3.3.50</summary>

- [Descargar esta versión · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2.733.056 bytes
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [Manifiesto de actualización](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## Funciones y uso

| Aplicación | Aspecto y funciones |
| --- | --- |
| **Codex** | La barra lateral, las conversaciones y el visor integrado de la derecha comparten un acabado de cristal translúcido. Las tablas mantienen divisores finos. Los estados se muestran en verde, ámbar o rojo según el resultado sea correcto, parcial o fallido. |
| **Obsidian** | El espacio de trabajo y los paneles laterales adoptan el estilo de cristal. El grafo nativo conserva los nodos, las conexiones, los colores y el movimiento. Se autoriza cada bóveda por separado y se guarda una copia de los ajustes afectados antes de activar el complemento y los estilos. |
| **Grok Bot** | La barra de título nativa, la barra lateral, el cuadro de entrada y las burbujas de chat siguen el tema claro u oscuro. Los mensajes largos se ajustan al ancho y los bloques de código permiten el desplazamiento horizontal. |
| **Telegram Desktop** | El marco nativo de la ventana tiene un acabado de cristal y el chat usa un fondo opaco para que no se vea el texto que hay detrás. El marco y el tema del chat tienen indicadores independientes. |

### Un mismo grafo en ambos paneles

Abre la vista de grafo en una bóveda autorizada. Cuando se conecte el complemento, los nodos y las conexiones reales aparecerán en el fondo de Codex. El panel principal y las páginas compatibles del visor derecho comparten posiciones, resaltados y líneas. Al pasar el puntero sobre un nodo o arrastrarlo en Codex, el nodo correspondiente también responde en Obsidian. Grok Bot y Telegram solo comparten el tema visual.

> El grafo puede mostrar nombres de notas. Revisa la pantalla antes de grabarla o compartirla.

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

## Instalación y primeros pasos

1. Instala las aplicaciones de escritorio que quieras usar. Guarda `LiguidGlass.exe` en una carpeta fija con permiso de escritura, sin cambiar el nombre. La tercera letra es una **g** minúscula. Haz doble clic para abrirlo. El menú está en chino simplificado.
2. El programa detecta las aplicaciones compatibles. Elige las aplicaciones y bóvedas de confianza. Pulsa 保存并接入 (Guardar y conectar) o 一键打开并美化 (Abrir y aplicar). Puedes cambiar la selección en 管理接入 (Gestionar conexiones).
3. Haz clic derecho en la mariposa violeta. 一键打开全部软件 abre todas las aplicaciones compatibles instaladas. Pulsa el nombre de una aplicación para abrirla o cambiar a su ventana. En 外观 puedes elegir claro, oscuro o seguir a Windows. 登录时启动 LiquidGlass permite iniciar el gestor al iniciar sesión.

### Conexiones y actualizaciones

| Paso | Qué hacer |
| --- | --- |
| **Preparación** | Codex y Grok Bot usan una conexión local de bucle invertido. Autorízala solo en un equipo de confianza. Si hay que volver a abrir una aplicación, guarda el trabajo, espera a que aparezca 已准备好 (Listo) y ciérrala normalmente. Deja abierto el gestor. |
| **Obsidian** | Permite los complementos de la comunidad solo en bóvedas de confianza. Activa el complemento de conexión y el fragmento CSS cuando se solicite. Si hace falta, vuelve a abrir la bóveda y muestra el grafo. |
| **Telegram Desktop** | En 管理接入, elige 复制并打开设置 (Copiar ruta y abrir ajustes). En el fondo del chat de Telegram, selecciona un archivo, pega la ruta y aplica el tema. Pulsa 我已在客户端应用 solo después de comprobar el resultado. No envíes el archivo a un chat. El gestor recuerda la ruta y sincroniza el archivo del tema. La aplicación del tema depende de Telegram. |
| **Reconexión** | Las aplicaciones autorizadas suelen reconectarse al abrirse. Si se pierde la conexión tras una actualización, guarda el trabajo, cierra la aplicación normalmente y ábrela desde la mariposa. Un cambio de cuenta, instalación o acceso directo puede requerir otra confirmación. |
| **Actualizar** | Elige 检查更新 (Buscar actualizaciones) o 更新到 v3.3.50. Revisa las versiones y las novedades. Solo 确认更新 inicia la descarga y la verificación. Elige 暂不更新 o cierra la ventana para conservar la versión actual. Las versiones compatibles pueden actualizarse directamente. |

## Referencia rápida

| Objetivo | Cómo |
| --- | --- |
| Iniciar | Haz doble clic en `LiguidGlass.exe`. El programa queda en la bandeja del sistema. |
| Ver el estado de conexión | Abre el menú de la bandeja · ● conectado, ○ sin conexión |
| Cambiar entre claro y oscuro | Menú de la bandeja → 外观 (Apariencia) |
| Encontrar el tema de Telegram | Menú de la bandeja → Telegram |
| Actualizar a una nueva versión | Menú de la bandeja → 检查更新 (Buscar actualizaciones) |
| Salir | Menú de la bandeja → 退出 (Salir) |

## Versiones anteriores

<details>
<summary>Novedades de v3.3.49</summary>

- **Menos trabajo al dibujar el grafo.** Cuando los lienzos de la ventana principal de Codex y del visor derecho están alineados y no hay nodos resaltados, se hacen menos copias de la capa completa del grafo animado.
- **Posiciones sincronizadas.** Ambos paneles comparten las coordenadas de los nodos y se envían menos avisos duplicados. Se corrigió el salto de los nodos a su posición anterior al mover el puntero por primera vez al visor derecho después de que el grafo se moviera.
- **Mismo aspecto y controles.** Se conservan los nodos, los enlaces, el resaltado al pasar el puntero, el arrastre y los modos claro, oscuro y del sistema. Las 72 imágenes comparadas en pruebas aisladas coincidieron con las referencias. El rendimiento depende del equipo y de la carga de trabajo.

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

## Licencia

**Gratis solo para uso personal. Se prohíbe estrictamente cualquier forma de uso comercial.**

[BigBBoy · Licencia de uso personal 1.0](./LICENSE) · [Licencia anterior y derechos de autor (v3.3.48)](./notices/MIT-LiquidGlass.txt)

Este repositorio distribuye el programa para Windows y su documentación. BigBBoy Liquid Glass es una herramienta independiente y no está afiliada a los desarrolladores de las aplicaciones compatibles.
