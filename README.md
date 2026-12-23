<p align="center">
  <img src="capturas/icono.png" alt="Icono de Sekai Forlyok" width="140">
</p>

<h1 align="center">Sekai Forlyok</h1>

<p align="center">
  Creador de personajes y mundos al estilo manhwa<br>
  Creado por <a href="https://github.com/peter1323">peter1323</a>
</p>

Creador de personajes y mundos al estilo manhwa para **Android** y **Windows**.
Está hecho con Kotlin Multiplatform y Compose Multiplatform, y funciona sin internet.

<p align="center">
  <img src="capturas/personajes.png" alt="Personajes" width="400">
  <img src="capturas/mapa.png" alt="Mapa" width="400">
</p>
<p align="center"><i>Personajes · Mapa</i></p>
<p align="center">
  <img src="capturas/lugares.png" alt="Lugares" width="400">
  <img src="capturas/relaciones.png" alt="Relaciones" width="400">
</p>
<p align="center"><i>Lugares · Relaciones</i></p>
<p align="center">
  <img src="capturas/mundos.png" alt="Mundos" width="400">
  <img src="capturas/ajustes.png" alt="Ajustes" width="400">
</p>
<p align="center"><i>Mundos · Ajustes</i></p>

## Qué hace la app

- **Mundos:** crea, edita y borra mundos. Cada mundo muestra cuántos personajes, facciones y lugares tiene.
  Con el botón de estrellas los ves como una **constelación**: cada mundo es un círculo con la miniatura de su mapa
  y las líneas unen los mundos enlazados (se eligen al editar un mundo). Los círculos se pueden arrastrar.
- **Personajes:** nombre, edad, rango (E, D, C, B, A, S), raza, sexo, poderes, facción, lugar de origen e historia.
  Un **buscador** encuentra personajes por nombre, raza, poder, facción o lugar.
  La lista va ordenada de S a E, con un círculo de color por rango
  (E gris, D marrón, C verde, B azul, A morado, S dorado).
  Cada personaje puede tener su **personita chibi**: piel, peinado, color de pelo y ojos, ropa, orejas y un accesorio.
- **Facciones:** cada una muestra su número de miembros. Si borras una, sus miembros se quedan sin facción.
- **Lugares:** se muestran en árbol (continente > reino > ciudad…) con un icono según el tipo.
  Un lugar no puede estar dentro de sí mismo ni de sus sublugares. Si borras uno, sus hijos suben un nivel.
  Todos menos los continentes pueden tener **su propia imagen** (el plano de una ciudad, una mazmorra…), donde colocas
  sus sublugares o puntos libres como "Plaza central".
- **Mapa:** carga una imagen JPG o PNG o genera un terreno dentro de la app.
  Tiene zoom y desplazamiento, y puedes colocar tus lugares con pines del color de su nivel. Se puede exportar a PNG o JPG.
- **Relaciones:** amigos, rivales, enemigos, pareja, familia, maestro y alumno, aliados u otro, con una nota opcional.
  Se pueden ver en lista o como **constelación**, con una línea del color de cada tipo de relación.
- **Historia:** una **línea temporal** con los sucesos del mundo en orden: cuándo, qué pasó, dónde y quién participó.
- **Ajustes:** tema claro, oscuro o el del sistema; idioma español o inglés; **copia de seguridad**
  (exportar e importar todos los mundos con sus imágenes en un archivo, por ejemplo para pasarlos del PC al móvil);
  autor y enlace a las descargas.

### ¿Cómo consigo un mapa bonito?

Te recomendamos crear tu mapa fuera de la app y traerlo en JPG o PNG:

- **[Azgaar's Fantasy Map Generator](https://azgaar.github.io/Fantasy-Map-Generator/)**: gratis y sin límites.
- **[Inkarnate](https://inkarnate.com/) (plan gratis)**: estilo dibujado a mano; máximo 3 mapas, 2K y solo uso personal.
- **Pídeselo a una IA**: describe el terreno que quieres (continentes, montañas, ríos, estilo manhwa…),
  genera la imagen y cárgala en la app.

También puedes pulsar **Generar terreno**: la app crea un mapa aleatorio sencillo (mar, playa, llanura,
bosque, montaña y nieve) sin necesidad de internet.

## Instalar

Descarga la app desde [Releases](https://github.com/peter1323/Sekai-Forlyok/releases/latest):

- **Windows:** el instalador `.msi`, o el `.zip` portable si no quieres instalar nada.
- **Android (7.0 o superior):** el APK `universal`, que vale para cualquier móvil.

Dónde se guardan los datos:
- **Android:** en la carpeta privada de la app.
- **Windows:** en `C:\Users\<tu usuario>\SekaiForlyok\`.

## Licencia

© 2026 [peter1323](https://github.com/peter1323). Todos los derechos reservados.
Puedes usar la app para uso personal; para modificarla, redistribuirla o
publicarla necesitas permiso del autor. Consulta el archivo [LICENSE](LICENSE).
