# Créditos

BACKROOMS: ESCAPA — juego en Unity (pipeline integrado). Mallas del nivel, texturas, audio, shader VHS e interfaz son procedurales / código del proyecto (sin assets externos; las texturas de superficie se hornean desde materiales procedurales de Blender, ver «Texturas»).

## Modelos de monstruos (todos CC0 / dominio público)

Cada nivel usa una criatura distinta. Los modelos originales se convirtieron a FBX con Blender (decimado / renombrado de animaciones donde se indica) y se retexturizaron o tintaron en Unity. Los ojos brillantes, sonidos (gruñidos, pasos), temblor y efectos de terror son procedurales.

| Nivel | Id (Resources/Monsters) | Nombre | Autor | Licencia | Fuente |
|---|---|---|---|---|---|
| 0 Oficinas | HorrorStalker | El Alto | HorrorGameMaker.com (City Building Game Art) | CC0 (dominio público) | https://opengameart.org/content/3d-horror-game-monster |
| 1 Aparcamiento | GiantMutant | El Coloso | Eldritch Grim | CC0 (dominio público) | https://opengameart.org/content/giant-mutant |
| 2 Poolrooms | DrownedZombie | El Ahogado | Rikindle3D (modelo del Huésped, reteñido) | CC0 (dominio público) | https://opengameart.org/content/male-city-zombie-ready-for-use-in-game-engines |
| 3 Hotel | CityZombie | El Huésped | Rikindle3D | CC0 (dominio público) | https://opengameart.org/content/male-city-zombie-ready-for-use-in-game-engines |
| 4 Industrial | SootHorror | El Hollín | EmoPreben | CC0 (dominio público) | https://opengameart.org/content/horror-monster-0 |
| 6 Parque de bolas | PitLurker | El Sumergido | EmoPreben (modelo del Hollín, reteñido) | CC0 (dominio público) | https://opengameart.org/content/horror-monster-0 |

### Modificaciones

- **HorrorStalker** (El Alto): Retextura pálida/ceniza, estirado en altura; ojos y sonidos procedurales.
- **GiantMutant** (El Coloso): Malla reducida (decimado ~30 %), oscurecida; ojos y sonidos procedurales.
- **CityZombie** (El Huésped): Texturas desaturadas y reteñidas (gris verdoso) con Pillow; animaciones reasignadas al esqueleto con Blender; ojos y sonidos procedurales.
- **DrownedZombie** (El Ahogado): mismo modelo de Rikindle3D que el Huésped, con textura reteñida azul verdosa y empapada, ojos fríos y lamento de ahogado procedural.
- **SootHorror** (El Hollín): Malla decimada (~45 %) y estirada/encorvada; textura reteñida a negro hollín grasiento; animaciones de zombi (Mixamo) reasignadas con Blender; ojos pálidos, temblor y sonidos procedurales. Licencia CC0 comprobada en la página del autor el 11-oct-2026.

## Cuerpo del jugador (traje hazmat)

| Id (Resources/Player) | Nombre | Autor | Licencia | Fuente |
|---|---|---|---|---|
| PlayerHazmat (animaciones Idle/Walk/Run/Duck; desde la v7.11.0 la malla del jugador es un personaje propio hecho con Character Creator 5) | «Character Hazmat» | Quaternius | CC0 1.0 (dominio público) | https://poly.pizza/m/z3TSQYx1Kn (pack de personajes de Quaternius: https://quaternius.com) |

Licencia comprobada el 11-oct-2026 en la página de Poly Pizza (campo «Licence: CC0 1.0», «Public Domain (CC0)»). Cambios: GLB convertido a FBX con Blender; eliminadas las armas y el resto de objetos; conservadas las animaciones Idle, Walk, Run y Duck; color del traje cambiado a amarillo hazmat con guantes/botas negros (materiales de Unity). La linterna de mano, el IK del brazo, las sombras y el efecto de empapado son procedurales. **v7.3.0:** malla subdividida y desplegada (UV) en Blender 4.2 (`Tools/blender/suit_bake.py`, exportada como `HazmatHD.fbx`); texturas del traje propias, horneadas con Cycles a partir de materiales procedurales (pliegues, costuras, cremallera, cinturón, guantes de goma, botas con suela, suciedad y zona mojada abajo; albedo, normales y máscara metal/AO/suavidad). Las texturas son de dominio público (CC0); la malla sigue siendo CC0 de Quaternius. Guantes a escala realista: la malla de las manos y los huesos de los dedos se reducen hacia la muñeca (factor 0,66) en el mismo script, sin cambiar UV ni texturas.

## Ascensor de entrada (todos los niveles)

Cada nivel empieza dentro de una cabina de ascensor (v6.4). La carcasa y las puertas usan dos modelos estáticos del mismo kit, descargados sin cuenta ni compra desde 3D Assets:

| Archivo en el proyecto | Nombre | Autor | Licencia | Fuente |
|---|---|---|---|---|
| `Assets/Resources/Elevator/Elevator.fbx` (cabina: suelo, paredes, pasamanos, panel de botones, techo) | «Elevator car interior (Backrooms and Liminal Spaces Kit)» | 3D Assets (@3dassets) | CC0 1.0 (dominio público; no exige atribución, se cita igualmente) | https://3dassets.dev/assets/liminal-spaces-kit-elevator-car-22251ff7 (GLB: https://cdn.3dassets.dev/assets/25322/v1/model.glb) |
| `Assets/Resources/Elevator/Elevator.fbx` (dos hojas de puerta + dintel) | «Elevator door pair (Backrooms and Liminal Spaces Kit)» | 3D Assets (@3dassets) | CC0 1.0 (dominio público) | https://3dassets.dev/assets/liminal-spaces-kit-elevator-doors-b1f54075 (GLB: https://cdn.3dassets.dev/assets/25321/v1/model.glb) |

Licencia comprobada el 11-oct-2026 en las propias páginas del recurso (campo «Licence: CC0 1.0 Universal … no attribution required»; la API JSON de cada recurso devuelve `license.slug = cc0-1.0`, `attributionRequired = false`). Nota de transparencia: la página indica que el colaborador declara haber usado IA para generar estos modelos («AI used: yes»); el recurso se publica igualmente bajo CC0.

Cambios: los dos GLB se importaron en Blender, se unieron en un solo FBX (cabina + hojas de puerta, con las hojas como objetos separados `Door_L` / `Door_R`), se eliminó la jerarquía vacía y las tres texturas (256×256 px, `Elev_*.png`) se guardaron aparte. En el juego la cabina se ensancha un 30 % en X/Z para que quepan cuatro jugadores, las hojas se animan por código (se retraen hacia su lado), y el resto es procedural: visera con indicador de planta, panel de luz del techo, luces de los botones, colisiones, luz parpadeante, tintes por nivel y todos los sonidos (retumbo, motor/cables, frenazo, «ding», puertas).

### Cabina realista (v7.4.0)

Desde la v7.4.0 la cabina es un modelo propio (`Assets/Resources/Elevator/Elevator740.fbx`), modelado por script en Blender 4.2 (`Tools/v740/build_elev.py`): paneles de madera y de acero cepillado con juntas, pasamanos con soportes, botonera con columna de botones iluminados, indicador de planta sobre el dintel, placa de inspección, rejilla del altavoz, plafón con lamas, puertas correderas con marco y umbral, y suciedad acumulada en las esquinas del suelo. Es de dominio público (CC0). El modelo anterior del kit de 3D Assets sigue en el proyecto solo como reserva, si no se encuentra el nuevo.

Texturas PBR de [ambientCG](https://ambientcg.com) (CC0 1.0, dominio público; no exigen atribución, se cita igualmente). Se descargaron a 1K/2K y se reempaquetaron a 512–2048 px como albedo, normales y máscara Standard (metal/AO/suavidad) con `Tools/v740/packtex.py`, `Tools/v740/compose_l1.py` y `Tools/v750/compose_l3.py`:

| Uso | Material de ambientCG | Fuente |
|---|---|---|
| Acero cepillado y pintado de la cabina (`ElevSteel`, `ElevPaint`) | Metal009 | https://ambientcg.com/view?id=Metal009 |
| Acero oscuro (zócalos, marco) (`ElevSteelDark`) | Metal038 | https://ambientcg.com/view?id=Metal038 |
| Paneles de madera (`ElevWood`) | Wood051 | https://ambientcg.com/view?id=Wood051 |
| Suelo de goma (`ElevFloor`) | Rubber001 | https://ambientcg.com/view?id=Rubber001 |
| Nivel 1, suelo del aparcamiento (`ParkingFloor`) | Concrete042A | https://ambientcg.com/view?id=Concrete042A |
| Nivel 1, muros y pilares (`ParkingWall`) | Concrete031 | https://ambientcg.com/view?id=Concrete031 |
| Nivel 1, techo (`ParkingCeiling`) | Concrete012 | https://ambientcg.com/view?id=Concrete012 |
| Nivel 3, madera del zócalo, puertas y marcos (`HotelWall`, `HotelDoor`, `HotelWood`) | Wood066 | https://ambientcg.com/view?id=Wood066 |
| Nivel 3, pelo de la moqueta (`HotelCarpet`; dibujo propio) | Carpet012 | https://ambientcg.com/view?id=Carpet012 |
| Nivel 3, soporte del papel pintado y tapicería/ropa de cama (`HotelWall`, `HotelFabric`; damasco propio) | Fabric045 | https://ambientcg.com/view?id=Fabric045 |
| Nivel 3, yeso del techo, zonas despegadas y pintura de servicio (`HotelCeiling`, `HotelWall`, `HotelService`) | Plaster001 | https://ambientcg.com/view?id=Plaster001 |
| Nivel 3, lino de los manteles (`HotelTablecloth`; manchas, polvo y cercos propios) | Fabric062 | https://ambientcg.com/view?id=Fabric062 |
| Nivel 3, yeso pintado de las columnas (`HotelColumn`; mugre y desconchones propios) | PaintedPlaster017 | https://ambientcg.com/view?id=PaintedPlaster017 |
| Nivel 3, mármol negro del mostrador de recepción (`HotelMarble`) | Marble006 | https://ambientcg.com/view?id=Marble006 |
| Nivel 4, óxido de desconchones, churretes, juntas y valles (`IndustrialWall`, `IndustrialFloor`, `IndustrialCeiling`, `IndustrialPipe`) | Rust009 | https://ambientcg.com/view?id=Rust009 |
| Nivel 4, acero con churretes y acero desnudo (`IndustrialWall`, `IndustrialFloor`, `IndustrialCeiling`, `IndustrialPipe`) | Metal041B | https://ambientcg.com/view?id=Metal041B |
| Nivel 4, acero oscuro sin pintar del zócalo (`IndustrialWall`) | MetalPlates013 | https://ambientcg.com/view?id=MetalPlates013 |

Nivel 3 (v7.5.0), trabajo propio (CC0): dibujo del damasco (`Tools/v750/damask.py`), rombos de la moqueta, cuadros (paisajes, retratos sin cara, marinas y bodegones dibujados por script), linóleo a cuadros de los pasillos de servicio, y todos los muebles del hotel (camas, armarios, mesillas, lámparas, recepción, mesas, sillas, piano, arañas, ventanales, puertas y ascensores), modelados por código en `HotelDecor.cs`; las mesas con manteles caídos, las sillas de comedor y de banquete, las columnas clásicas y el mostrador de recepción, modelados por script en Blender 4.2 (`Tools/v750/build_hotel_furn.py` → `Assets/Resources/Hotel/HotelFurniture750.fbx`; texturas en `Tools/v750/compose_l3_furn.py`). Números de latón: fuente DejaVu Serif (licencia libre Bitstream Vera).

Nivel 4 (v7.6.0), trabajo propio (CC0): `Tools/v760/compose_l4.py` dibuja las chapas remachadas de 1,2 m con solape, el zócalo sin pintar y la franja amarilla, los desconchones con borde fractal, los churretes de óxido y de agua, la chapa lagrimada con resaltes en relieve y tornillos avellanados, el forjado de chapa grecada con viga, y la pintura de las tuberías (soldaduras, franja con flecha, óxido abajo, polvo arriba). Las tuberías (codos al muro, bridas, embellecedores, abrazaderas y pletinas) se modelan por código en `BackroomsGenerator.AddIndustrialPipe`.

Añadidos propios sobre esas texturas (numpy/Pillow, CC0): líneas amarillas gastadas, rodadas de neumáticos, suciedad, agujeros de encofrado con regueros de óxido, manchas de humedad y eflorescencias, anillos de agua en el techo, manchas de aceite y charcos (calcomanías del suelo del Nivel 1). Además: placa de inspección, rejilla y suciedad de la cabina.

## Poolrooms (nivel 2)

El nivel de agua (antes «Salas inundadas») se llama ahora Poolrooms. Es totalmente procedural (sin modelos externos). En la v6.3 se eliminó la sala del modelo propio del autor (`PoolHall.fbx`) y el monstruo «El Reptador» (AlienBug) ya no se usa ni se incluye.

## CGTrader

Se intentó consultar https://www.cgtrader.com/3d-models/backrooms: casi todo es de pago y los modelos gratuitos exigen cuenta para descargar, por lo que **no se ha usado ningún modelo de CGTrader**.

Las licencias CC0 no exigen atribución; se incluye por cortesía y trazabilidad. Los archivos fuente originales no se incluyen en el repositorio (solo los FBX/texturas convertidos en `Assets/Monsters`).

## Texturas de superficie (v6.6)

Todas las texturas de paredes, suelos y techos de los cinco primeros niveles (0–4) son **trabajo propio y 100 % procedurales**: materiales por nodos de Blender (ruido 4D, Voronoi, rampas de color, máscaras de manchas/humedad/óxido/desgaste) escritos como scripts de Python en `Tools/blender/` (`texlib.py`, `styles.py`, `bake.py`, `pack_textures.py`) y horneados a albedo / normal / máscara Standard (metálico, oclusión, suavidad) en `Assets/Resources/Textures/`. No se usa ninguna foto ni textura de terceros. El ruido se evalúa sobre un toro 4D, por lo que las texturas se repiten sin costuras. La generación por CPU anterior (`ProceduralTextures`) se conserva como alternativa si falta alguna textura.

## Herramientas

- Unity 2022.3 LTS, Blender 4.2 (conversión de modelos y horneado de texturas procedurales), Python/Pillow/NumPy/OpenCV (retexturizado de los zombis y del Hollín; empaquetado de texturas).

## Inventario, objetos y linterna (v5)

Los iconos del inventario, los modelos de los objetos recogibles (pila, agua de almendras, barra luminosa, cinta VHS, nota), la linterna de mano, las 18 notas de lore y todo el audio se generan por código; no usan activos de terceros.

## Multijugador (v6)

La capa de red (`Assets/Scripts/Net/`) está escrita sobre `System.Net.Sockets` (TCP), incluido en .NET/Mono: **no se ha añadido ningún paquete ni activo de terceros**
(no se usa Netcode for GameObjects ni Unity Transport). El avatar remoto reutiliza el cuerpo hazmat de Quaternius (CC0) citado arriba.


## v6.1 (multijugador por Internet)
UPnP/NAT-PMP, detección de IP pública y el cliente del relay son código propio con `System.Net`. El servidor relay (`backrooms-relay/`) es código propio en Node.js sin dependencias. No se han añadido paquetes ni recursos de terceros.

## v6.2
Relay oficial integrado cifrado (AES/HMAC con System.Security.Cryptography) y token compartido: código propio, sin paquetes de terceros nuevos.

## Tipografías (Assets/Resources/Fonts)

| Archivo | Familia | Autor | Licencia |
|---|---|---|---|
| EscapaMono-Regular/Bold.ttf | versión modificada de IBM Plex Mono | IBM Corp. (original) | SIL Open Font License 1.1 |
| EscapaSansCondensed-Regular/SemiBold.ttf | versión modificada de IBM Plex Sans Condensed | IBM Corp. (original) | SIL Open Font License 1.1 |
| CourierPrime-Regular/Bold.ttf | Courier Prime (sin modificar) | Alan Dague-Greene | SIL Open Font License 1.1 |

Las fuentes «Escapa» son IBM Plex (Copyright © 2017 IBM Corp., Reserved Font Name «Plex») con los símbolos ► ◄ ● ⚠ ✖ ✔ ▲ ▼ ■ □ de DejaVu Sans (licencia Bitstream Vera) añadidos con fontTools, para que la interfaz no dependa de las fuentes del sistema. Al ser versiones modificadas se han renombrado, como exige la OFL para nombres reservados; se distribuyen bajo la misma OFL 1.1.

## Iconos del inventario

`Assets/Resources/Icons/*.png`: renderizados en Blender (Cycles) a partir de modelos 3D creados con `Tools/blender/item_icons.py`. Texturas del maletín, espuma, papel y cinta (`Assets/Resources/UI`): generadas con `Tools/inventory_textures.py`. Obra propia del proyecto.

## v7.0 — Campo infinito (Assets/Resources/Field)

| Recurso | Uso | Autor / fuente | Licencia |
|---|---|---|---|
| grass_medium_01, grass_medium_02, grass_bermuda_01, dandelion_01 (modelos y texturas escaneados) | matas de hierba instanciadas (decimadas con Blender a ≤700 triángulos, alfa dilatado) | Poly Haven — https://polyhaven.com/models | CC0 |
| sparse_grass (texturas PBR) | suelo del campo | Poly Haven — https://polyhaven.com/a/sparse_grass | CC0 |
| damaged_plaster, grey_roof_01, oak_wood_planks (texturas PBR 1k) | paredes, tejados y suelos de las casas | Poly Haven | CC0 |
| kloofendal_overcast_puresky (HDRI 2k) | cielo nublado | Poly Haven (Greg Zaal) | CC0 |
| footstep_grass_000–004 («Impact Sounds») | pisadas en hierba (normalizadas a pico 0,6) | Kenney — https://kenney.nl/assets/impact-sounds | CC0 |

El roce de la hierba, el viento, el zumbido de radio de la salida, el terreno, las casas, los postes y las puertas sueltas se generan por código.
«El Vigía (Nivel 5)» (FieldWatcher) reutiliza el modelo CC0 de El Alto (HorrorGameMaker.com) con una textura reteñida con Pillow.

## Parque de bolas (v7.1.0)
- **Sala de juegos** (piscinas de bolas, estructura acolchada con redes, toboganes, columnas, bloques de espuma, sala de fiestas, mostrador de meriendas, fluorescentes): trabajo propio, modelada por script en Blender 4.2 (`Tools/ballpit/build_hall.py`) con iluminación global horneada en Cycles (lightmap HDR + sondas) y eliminación de ruido con Intel Open Image Denoise. Dominio público (CC0).
- **Texturas** (goma EVA, vinilo acolchado, pared con mural de globos, plástico, red, bolas) y **atlas de carteles** (menú, normas, póster, banderines, dibujo infantil): generadas por código con NumPy/Pillow (`Tools/ballpit/textures.py`, `atlas.py`; tipografía DejaVu, licencia libre de Bitstream Vera/DejaVu). Dominio público (CC0).
- **Bolas**: miles de instancias en GPU con un shader propio (`BallInstanced.shader`); se apartan alrededor de las piernas y se levantan cuando algo se arrastra por debajo.
- **Audio**: roce de bolas, caja de música (melodía de la «Canción de cuna» de J. Brahms, 1868, dominio público) y risas infantiles lejanas sintetizadas por formantes; todo generado por código (`ProceduralAudio.cs`), sin grabaciones de terceros.
- **«El Sumergido (Nivel 6)»** (PitLurker) reutiliza el modelo CC0 de El Hollín (EmoPreben) con una textura reteñida con NumPy/Pillow (piel cerosa gris pálida con manchas desteñidas de bolas de colores).

## Objetos recogibles y silbido (v7.0.2)
- **Modelos de los objetos** (pila, agua de almendras, barra luminosa, cinta VHS, nota, linterna): trabajo propio, modelados por script en Blender 4.2 (`Tools/blender/item_models.py`) y horneados con Cycles (alto → bajo detalle) a texturas PBR de 512 px (albedo, metal/suavidad, normal, emisión). Los iconos del inventario se renderizan con los mismos modelos. Dominio público (CC0).
- **Silbido** (`G`, tres variantes): sintetizado por código en el propio juego (`Whistle.cs`, osciladores con vibrato, respiración y envolvente). Sin grabaciones de terceros. Dominio público (CC0).
- **Muebles de las casas del Campo infinito** (mesa, estantería, caja): primitivas con la textura de madera procedural del proyecto.

## Cascos de buzo del nivel 7 (v7.3.0)
- **Malla y texturas de los cascos** (latón envejecido: albedo, normales con remaches, pernos y costuras, máscara metal/oclusión/suavidad con cardenillo y aristas pulidas): trabajo propio; malla generada por código (`OceanHelmetRack.cs`) y texturas procedurales generadas con `Tools/textures/gen_helmet_tex.py` (numpy, semilla 7301). Dominio público (CC0).

## El Farolero (v7.3.0)
- **Modelo, dientes, aletas, ilicio y esca** del rape abisal El Farolero: diseño y trabajo propios, modelado por código en Blender 4.2 (`Tools/blender/angler_build.py`: metabolas, remallado de vóxeles y booleanas; agujas, aletas con radios y bordes desgarrados, ilicio carnoso). Texturas de la piel propias (casi negra y mojada, con tubérculos, cicatrices, venas, encías y fotóforos tenues; albedo, normales, máscara AO/suavidad y emisión), horneadas con Cycles a partir de materiales procedurales. Animación por código (`OceanCreatures.cs`, `OceanFinWave.cs`). Dominio público (CC0).

## Muelle del nivel 7 (v7.3.0)
- **Tablas, pilotes y cuerdas del muelle** (madera envejecida y mojada con veta, grietas, nudos, juntas y clavos oxidados; pilotes con algas, musgo y percebes en la línea de flotación; cuerda trenzada; abrazaderas y zapatas de metal): trabajo propio; geometría por código (`OceanWorld.cs`, `OceanGeo.cs`) y texturas procedurales con `Tools/textures/gen_pier_tex.py` (numpy, semilla 7302). Dominio público (CC0).

## Sofá, barca, muebles y esculturas del nivel 7 (v7.3.0)
- **Sofá empapado** de la casa inundada (cojines, brazos y respaldo hundidos; tela gastada con trama, ribetes, costuras, pliegues, manchas, línea de agua, algas y moho), **barca de tingladillo** (tablas pintadas y desconchadas con veta, remaches de cobre, cuadernas, bancadas, regala, toletes de hierro, remos, poste con farol y motor fueraborda; algas e incrustaciones en la línea de flotación), **muebles de las casas** (mesa con patas, faldón, vetas y anillos de agua; sillas de listones; cama de hierro oxidado con colchón de cutí, sábanas húmedas arrugadas, manta y almohada) y **esculturas colosales del fondo** (cabeza con los ojos cerrados medio enterrada, mano gigante y rostro tumbado; piedra erosionada con grietas, algas y percebes): diseño y trabajo propios, modelado por código en Blender 4.2 (`Tools/blender/props_common.py`, `sofa_build.py`, `boat_build.py`, `furniture_build.py`, `sculpt_build.py`) con texturas procedurales horneadas con Cycles (albedo, normales, máscara metal/AO/suavidad y emisión del farol). No se copian diseños de otros juegos. Dominio público (CC0).
- **Máscara de agua de la barca** (`Hidden/BoatWaterMask`, stencil): técnica estándar, código propio. CC0.

## Nivel 114 «El Desierto Cálido» (v7.7.0)
- Diseño del nivel: «Nivel 114 - El Desierto Cálido», creado por **Sonicelmaspro2** y ampliado por **Omaigad12** en la Backrooms Wiki en español (https://backrooms.fandom.com/es/wiki/Nivel_114), CC BY-SA 3.0. Adaptación libre al juego.
- Modelos 3D (Poly Haven, CC0 1.0, https://polyhaven.com): namaqualand_boulder_02/03/04/06, namaqualand_cliff_01/02, namaqualand_rocks_01, namaqualand_stones_01, sand_rocks_small_01, dry_branches_medium_01, wild_rooibos_bush, dry_quiver_leaf, shrub_sorrel_01, painted_wooden_chair_01/02, painted_wooden_table, painted_wooden_stool, wooden_stool_01, old_bed_frame, wooden_bucket_01, wooden_bookshelf_worn, jug_01, ceramic_pot, stone_fire_pit, wooden_crate_01, painted_wooden_cabinet, wooden_barrels_01, wooden_ladder. Reducidos (LOD) y algunos rotos en Blender 4.2 (patas/piezas quitadas).
- Texturas PBR (Poly Haven, CC0 1.0): sand_03, dense_sand, aerial_sand, rough_plaster_broken, clay_plaster, old_stone_wall, stacked_stone_wall, weathered_planks, brown_mud_dry, rock_face, sandstone_cracks, large_sandstone_blocks, mud_cracked_dry_03, dry_ground_rocks, worn_cracked_plaster.
- Casas de adobe y piedra, pozos, puerta de piedra, cuevas con vetas, cielo (sol, luna, estrellas, auroras), clima, pájaros, objetos (Raciones Reales, agua de anacardo, agua de neón) y sonidos: trabajo propio, CC0.

## Todoterreno, huellas y viento del Nivel 114 (v7.8.0)
- **Todoterreno 4x4** (`Assets/Resources/Desert/Car/DCar.fbx`, `DCar_paint.png`): modelo propio, generado por código en Blender 4.2 (`Tools/desert/car_build.py`): carrocería, cabina hueca con asientos, salpicadero, volante y palanca, cristales, faros redondos, snorkel, baca, rueda de repuesto y neumáticos con tacos. La pintura (polvo, arañazos y óxido) se hornea con Cycles a partir de materiales procedurales. Dominio público (CC0), sin assets externos.
- **Sonidos del motor y de los neumáticos**: sintetizados por código (`DesertSynth`, armónicos del motor de 4 cilindros por marcha, crujido grave de la arena bajo las ruedas). Sin grabaciones externas.
- **Viento del desierto**: sintetizado por código (ruido periódico de banda limitada por debajo de ~1,1 kHz, sin siseo, con ráfagas y un aullido grave; capa extra en las tormentas). Bucle sin costura por construcción. CC0.
- **Huellas y rodadas**: texturas de pisada y de dibujo del neumático generadas por código; shader `Backrooms/SandDecal` propio.

## Nivel 0, latido y noche del Nivel 114 (v7.9.0)
- **Ruidos lejanos del Nivel 0** (portazo, pasos, golpes en la pared, golpe metálico): sintetizados por código (`Level0Events`), graves y amortiguados, sin crujidos ni siseo. CC0, sin grabaciones externas.
- **Apagones rojos del Nivel 0** y el chasquido del relé: hechos por código.
- **Latido**: sintetizado por código (`Adrenaline`), un latido suelto que se dispara a su ritmo.
- **Sonidos de la noche del Nivel 114** (zumbido grave, llamada lejana, metal con eco, murmullos): sintetizados por código (`DesertNight`), solo tonos graves, sin siseo ni crujidos. CC0.

## Alarma roja del Nivel 0 (v7.9.1)
- **Alarma roja**: la luz roja de toda la sala, su pulso y el zumbido grave de alarma están hechos por código (`Level0Events`, tono de 180 Hz con armónicos suaves, sin siseo). CC0, sin grabaciones externas.

## v7.10.3 — Pasos reales (Assets/Resources/Steps)

| Archivos | Uso | Autor / fuente | Licencia |
|---|---|---|---|
| `Carpet_0–4`, `Concrete_0–4` | moqueta y hormigón | Kenney, «Impact Sounds» 1.0 (footstep_carpet_000–004, footstep_concrete_000–004) — https://kenney.nl/assets/impact-sounds | CC0 1.0 |
| `Metal_0–4` | suelo industrial (pisada sorda sobre chapa) | pisada de hormigón de Kenney (CC0) + chapa amortiguada procedural (código del proyecto) | CC0 1.0 |
| `Grass_0–4` | suelo de madera de las casas del Campo | tacón: hormigón de Kenney (CC0); golpe de tarima: «wood» del pack «Footsteps on different surfaces» de congusbongus (https://opengameart.org/content/footsteps-on-different-surfaces, CC-BY 3.0), derivado de «footstep-wood.wav» de **swuing** (https://freesound.org/people/swuing/sounds/38876/, CC-BY 4.0); cuerpo hueco del entarimado procedural | CC-BY 3.0 / 4.0 (atribución: swuing, congusbongus) |
| `Sand_0–4` | arena del Desierto (Nivel 114) | «Fantozzi's Footsteps (Grass/Sand & Stone)», Fantozzi (subido por qubodup) — https://opengameart.org/content/fantozzis-footsteps-grasssand-stone (origen: https://freesound.org/people/Fantozzi/packs/10338/) | CC0 1.0 |
| `Water_0–4` | pisadas en charco / agua poco profunda (Poolrooms, Talasofobia) | «water» del pack «Footsteps on different surfaces» de congusbongus (CC-BY 3.0), derivado de «Water Footsteps» de **EminYILDIRIM** (https://freesound.org/people/EminYILDIRIM/sounds/608663/, CC-BY 4.0) y «footstep-concrete.wav» de **swuing** (https://freesound.org/people/swuing/sounds/38873/, CC-BY 4.0) | CC-BY 3.0 / 4.0 (atribución: EminYILDIRIM, swuing, congusbongus) |

Preparadas con `Tools/audio/prep_steps.py` (moqueta, hormigón) y `Tools/audio/prep_steps2.py` (resto): mono 22 kHz, paso alto a 45 Hz, paso bajo a 7 kHz o menos (sin siseo), cola recortada con fundido, volumen por pisada igualado (LUFS de 100 ms) al de los pasos de antes o algo menos, pico limitado. Cambios: recorte, filtrado, cambio de tono (arena), mezcla y cuerpo procedural (madera y metal). La alarma (tono de evacuación «slow whoop» NEN 2575 con timbre de bocina y sala) y el latido (lub-dub) son procedurales (código del proyecto).

## v7.12.0 — Nivel 188, El Patio de las Ventanas (Assets/Resources/W188)

| Archivos | Uso | Fuente | Licencia |
|---|---|---|---|
| `W188Facade_*` | revoco pintado de las fachadas del patio | ambientCG PaintedPlaster017 — https://ambientcg.com/a/PaintedPlaster017 | CC0 1.0 |
| `W188Paving_*` | losas del patio | ambientCG PavingStones136 — https://ambientcg.com/a/PavingStones136 | CC0 1.0 |
| `W188Carpet_*` | moqueta de los pasillos | ambientCG Carpet012 — https://ambientcg.com/a/Carpet012 | CC0 1.0 |
| `W188RoomCarpet_*` | moqueta de las habitaciones | ambientCG Carpet016 — https://ambientcg.com/a/Carpet016 | CC0 1.0 |
| `W188Wall_*` | papel pintado de los pasillos | ambientCG Wallpaper001A — https://ambientcg.com/a/Wallpaper001A | CC0 1.0 |
| `W188Curtain_*` | tela de las cortinas | ambientCG Fabric062 — https://ambientcg.com/a/Fabric062 | CC0 1.0 |
| `W188Concrete_*` | escaleras y techos de servicio | ambientCG Concrete034 — https://ambientcg.com/a/Concrete034 | CC0 1.0 |
| `W188Door_*` | puertas pintadas | ambientCG PaintedWood005 — https://ambientcg.com/a/PaintedWood005 | CC0 1.0 |
| `W188ExitView.jpg` | lo que se ve por la ventana con sol (la salida) | Poly Haven meadow_2 (HDRI, recorte en perspectiva) — https://polyhaven.com/a/meadow_2 | CC0 1.0 |
| `Ventana.fbx` | la Ventana: humanoide delgado con camisón (malla y esqueleto) | obra propia del proyecto, generada con Blender 4.2 por `Tools/w188/ventana_build.py` | CC0 1.0 |
| `W188Room.fbx` | v7.12.1: muebles de las habitaciones (cama con colcha, almohadas y cabecero tapizado, mesilla, lamparita, armario, escritorio, silla, alfombra, radiador, lámpara de techo, marco, barra de cortina) | obra propia del proyecto, generada con Blender 4.2 por `Tools/w188/room_build.py` | CC0 1.0 |
| `W188Sheet_*` | v7.12.1: sábanas y almohadas | ambientCG Fabric036 — https://ambientcg.com/a/Fabric036 | CC0 1.0 |
| `W188Duvet_*` | v7.12.1: colchas acolchadas | ambientCG Fabric008 — https://ambientcg.com/a/Fabric008 | CC0 1.0 |
| `W188Uphol_*` | v7.12.1: tapizado del cabecero y de la silla | ambientCG Fabric039 — https://ambientcg.com/a/Fabric039 | CC0 1.0 |
| `W188Shade_*` | v7.12.1: pantallas de las lámparas | ambientCG Fabric032 — https://ambientcg.com/a/Fabric032 | CC0 1.0 |
| `W188Wood_*` | v7.12.1: muebles de nogal | ambientCG Wood066 — https://ambientcg.com/a/Wood066 | CC0 1.0 |
| `W188WoodDark_*` | v7.12.1: marco del cuadro | ambientCG Wood051 — https://ambientcg.com/a/Wood051 | CC0 1.0 |
| `W188Rug_*` | v7.12.1: alfombra (campo) | ambientCG Carpet008 — https://ambientcg.com/a/Carpet008 | CC0 1.0 |
| `W188RugBorder_*` | v7.12.1: alfombra (cenefa) | ambientCG Carpet015 — https://ambientcg.com/a/Carpet015 | CC0 1.0 |

Reempaquetadas con `Tools/w188/pack_textures.py` y, las de los muebles (v7.12.1), con `Tools/w188/pack_room_textures.py` (albedo, normales y máscara Standard; 512–2048 px). Lo que se ve por las ventanas abiertas son las miniaturas de los niveles del propio juego. El cielo nublado reutiliza `kloofendal_overcast_puresky` (Poly Haven, CC0, ya citado). Siluetas de la Ventana, Periféricos, cortinas, muebles y geometría: trabajo propio, CC0. Sonidos del nivel (golpes en el cristal, puertas lejanas, golpe grave al atraparte): sintetizados por código o reutilizados del proyecto, graves, sin crujidos de madera ni siseo.

## Sonido de las puertas (nivel 0)

Grabaciones reales de «Door Open, Door Close Set», de qubodup — https://opengameart.org/content/door-open-door-close-set — CC0 (dominio público). Recortadas, filtradas y mezcladas con una cola de sala propia.

## Estatuas gigantes (Poolrooms)

| Estatua | Origen | Licencia |
|---|---|---|
| Busto romano | «Marble Bust 01», de Rico Cilliers (Poly Haven) — https://polyhaven.com/a/marble_bust_01 | CC0 1.0 |
| Cabeza de Afrodita | Escaneo de Three D Scans (Oliver Laric) — https://threedscans.com | Sin derechos reservados |
| Zenobia encadenada (Harriet Hosmer) | Escaneo de Three D Scans (Oliver Laric) — https://threedscans.com | Sin derechos reservados |

## Niveles 305, 33.3 y 969 (1.0.6)
- Diseño del nivel 305: «Level 305», de sus editores en la Backrooms Wiki en inglés (https://backrooms.fandom.com/wiki/Level_305, lista completa en el historial de la página), CC BY-SA 3.0. Adaptación libre al juego.
- Diseño del nivel 33.3: «Centro Comercial Nocturno», creado por **Thelumi** y ampliado por **SophisticatedLeopard771** en la Backrooms Wiki en español (https://backrooms.fandom.com/es/wiki/Nivel_33.3), CC BY-SA 3.0. Adaptación libre al juego.
- Diseño del nivel 969: «El parque de las ardillas», de **Oliver Limor** en la Backrooms Wiki en español (https://backrooms.fandom.com/es/wiki/Nivel_969), CC BY-SA 3.0. Adaptación libre al juego.
- **El Sabueso** y **El Clump**: a partir de HorrorStalker (HorrorGameMaker.com) y CityZombie (Rikindle3D), CC0. **El Ladrón de Piel**: a partir de CityZombie, CC0. Reesculpidos por programa, con texturas, animaciones y sonidos propios.
- Bosque del 969: escaneos CC0 de Poly Haven (https://polyhaven.com): pine_sapling_medium, fern_02, nettle_plant, moss_01, pine_roots, tree_stump_01, dead_tree_trunk, dry_branches_medium_01, bark_debris_01, rock_moss_set_01, rock_moss_set_02, rock_face_01, forest_leaves_03, forrest_ground_01, mud_forest, eucalyptus_bark, bark_bluegum y rock_face_04.

## Oficinas amarillas, nivel 0 (1.0.7)

- Papel arrancado, moqueta, placas del techo, zócalo y fluorescentes: texturas de **KenopsiaTV** (https://www.patreon.com/KenopsiaTV, escena «Rohners Backrooms»), recoloreadas y adaptadas, usadas con su permiso (29-12-2026). No incluye las texturas de Quixel/Megascans de esa escena.
- Moqueta rasgada, migas de yeso, manchas y suciedad: elaboración propia (`Tools/office_layers.py`, `Tools/office_look.py`).

## Desgaste de los niveles (1.0.7)

- **Quixel Megascans**, de Epic Games, obtenidas en [Fab](https://www.fab.com) con la licencia estándar: *Damaged Concrete Plaster* (vcllbbng), *Garbage Pile* (shllf2h), *Road Debris* (ub3aderka) y dos *Wooden Chair* (ukpgfbebw y uknkaffaw). Van integradas en el juego; no se reparten por separado.

## Objetos escaneados (1.0.8)

- **Quixel Megascans**, de Epic Games, obtenidos en [Fab](https://www.fab.com) con la licencia estándar: *Urban Office Equipment Chair Mixed Old 08* (yfrhfbf), *Urban Shanty Town Mattress Fabric Damaged* (xmbgfb0), dos *Cardboard Box* (vgyidauaw y tfglaawra), *Fluorescent Ceiling Lamp* (vidrear), *Rusty Metal Cabinet* (vjhledeaw), *Industrial Abandoned Factory Radiator Metal Rusted* (xesqaef), *Old Wooden Door* (wbmgdcpdw), *Concrete Rubble Pile* (tfxteboda) y *Fallen Pine Tree* (rfixh). Escalados y recomprimidos para el juego (`Tools/quixel_piezas.py`, `Tools/import_piezas.py`).

## Hotel (1.0.9)

- Hotel del nivel 3 (1.0.9): escaneos CC0 de Poly Haven (https://polyhaven.com). Modelos: GothicBed_01, ClassicNightstand_01, GothicCommode_01, GothicCabinet_01, ArmChair_01, GreenChair_01, Sofa_01, WoodenTable_03, small_wooden_table_01, Chandelier_01, Chandelier_03, fancy_picture_frame_01, fancy_picture_frame_02, ornate_mirror_01, mantel_clock_01, vintage_suitcase. Texturas: velour_velvet, rough_linen, quatrefoil_jacquard_fabric, rosewood_veneer1, lacquered_cherry_wood, dirty_carpet. Puertas, molduras, apliques, mesas, manteles, ropa de cama, carros y estanterías: modelados para este juego.

## Bosque (1.0.10)

- **Quixel Megascans**, de Epic Games, obtenidos en [Fab](https://www.fab.com) con la licencia estándar, para el bosque del nivel 969: *Nordic Forest Tree Trunk Spruce Large* (xeticd0ga), *Nordic Forest Tree Uprooted Small* (xiejeio), *Nordic Forest Ledge Root Large* (xj1odjt), *Nordic Forest Ground Patch Root* (tkwqbbofa), *Mossy Forest Boulder* (wc1kedt), *Pine Tree Stump* (rfxaw), *Mossy Forest Floor* (vfylbge) y *Pine Tree Bark* (tf5kfenr). Adaptados al juego (`Tools/forest_props.py`, `Tools/forest_look.py`, `Tools/quixel_piezas.py`).

## El hospital y la carretera helada (1.0.22)

- **Quixel Megascans**, de Epic Games, obtenidos en [Fab](https://www.fab.com) con la licencia estándar, para el hospital del Nivel !: *Urban Asylum Equipment Stretcher Mixed Weathered* (yjxmcig), *Urban Asylum Equipment Trolley Metal Worn* (yjmjbh0), *Urban Asylum Equipment Trolley Metal Rusty 02* (yjmjahy), *Urban Asylum Equipment Trolley Metal Rusty 01* (yjxmdam), *Urban Asylum Equipment Crutch Mixed Worn* (yjsqahz), *Urban Asylum Equipment Stand Metal Worn 01* (yjmncfz), *Urban Asylum Equipment Stand Metal Worn 02* (yjrmchw), *Dirty Ceramic Wall Tiles* (tlzrca0bw), *Cracked Painted Plaster* (tlphcdbfw), *Flaked Painted Wall* (tkynfhtaw), *Torn Linoleum Tiles* (tlolabaqx). Escalados y recomprimidos para el juego (`Tools/quixel_piezas.py`, `Tools/escaneos_nuevos.py`).
- **Quixel Megascans**, de Epic Games, obtenidos en [Fab](https://www.fab.com) con la licencia estándar, para la carretera del Nivel 665: *Icy Road* (ugwlejnn), *Snow Road* (vczlddwn), *Snowy Road* (ue3mccan), *Fresh Windswept Snow* (uhpjdeyn), *Fresh Snow* (ugkieimdy), *Snow Pile* (xgxhcjxqx), *Plowed Snow Ground* (vcyhedzga). Adaptados al juego (`Tools/helada_look.py`).
- Diseño de los niveles ! y 665: adaptaciones libres de «Level !» y de «Level 665» (https://backrooms-wiki.wikidot.com/level-665), de sus autores en la Backrooms Wiki (lista completa en el historial de cada página), CC BY-SA 3.0.
- El Desahuciado y El Quitamiedos, las casas, la gasolinera, el túnel, los muñecos de nieve, los sonidos de la sirena, la ventisca y las pisadas en nieve: elaboración propia (`Tools/paciente.py`, `Tools/quitamiedos.py`, `Tools/helada_props.py`, `Tools/sounds_helada.py`).
