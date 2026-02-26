# Proyecto_Integrador_U1_Graficacion

# Código de escenario

En este pequeño código en Python para blender genera lo que es un pasillo con curvas y paredes alternando colores, suelo continuo y una cámara animada que recorrerá el pasillo.

imports
-
```import bpy ```
Este nos permite crear los objetos, añadir luces, camaras, manipular la escena y crear materiales.
sin esto, blender no podria ejecuta ninguna operacion en la escena.

```import math```
este nos permite:
- ```math.sin() ``` genera la curva senoidal
- ``` math.radians()``` convierte grados a radianes

``` import bmesh ```
este nos permite crear las vertices manualmente y crear caras dinamicamente, construir geometria personalizada.
esto es necesario cuando se requiere manipular la malla a bajo nivel.

Limpieza de escena
-
``` bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
```
aquí se Eliminan todos los objetos existentes para trabajar en un entorno limpio.

Creación de Materiales
-
```def crear_material(nombre, color_rgb):```

Se define una función para generar materiales dinámicamente.
```mat.diffuse_color = (*color_rgb, 1.0)```
- Se usa desempaquetado (*color_rgb)
- Se agrega el canal alfa (1.0 = opaco)

Se crean tres materiales:
-	Negro
-	Naranja
-	Gris para el suelo

Esto permite aplicar colores automáticamente a los objetos generados.

Parámetros del Sistema
-
``` largo_pasillo = 50
ancho_pasillo = 3
inicio_curva = 15
amplitud = 6
longitud_segmento = 3
grosor_pared = 0.8
```
se encarga de Controlar:
-	Longitud total y Anchura
-	Dónde empieza la curva y Intensidad de la curva
-	Distancia entre segmentos
-	Espesor interno del suelo

Este es un sistema paramétrico.

Cálculo de Trayectoria (Curva Senoidal)
-
```offset = math.sin(n * 0.3) * amplitud * min(1.0, n/10)```

Aquí está la parte matemática importante.
Se usa una función seno para generar desplazamiento lateral progresivo:
-	math.sin() genera oscilación suave
-	amplitud controla qué tan fuerte es la curva
-	min(1.0, n/10) hace que la curva crezca progresivamente (transición suave)

Resultado:

El pasillo inicia recto y luego comienza a curvarse suavemente.
Las posiciones se almacenan en:
```posiciones = [(x, y, direccion)]```

Creación de Paredes
-
Para cada punto:
```bpy.ops.mesh.primitive_cube_add()```

Se crean dos cubos:
-	Izquierda
-	Derecha

Se posicionan usando:
```x ± ancho_pasillo```

Se escalan en:
```pared.scale = (0.8, 0.8, 2)```

Y se alternan materiales usando:
```if i % 2 == 0```

Esto genera un patrón visual dinámico tipo corredor estilizado.

Creación del Suelo Curvo 
-
Aquí se usa bmesh, que permite manipular geometría de forma avanzada.
- Paso 1: Crear bordes izquierdo y derecho
```borde_izq.append(...)
borde_der.append(...)
```

Se generan dos líneas paralelas.

- Paso 2: Crear malla vacía
``` mesh = bpy.data.meshes.new("SueloCurvo") ```

- Paso 3: Construcción con BMesh
```bm.faces.new((verts_izq[i], verts_der[i],
              verts_der[i + 1], verts_izq[i + 1]))
```

Se crean caras cuadrangulares conectando los vértices consecutivos.
Esto forma una superficie continua.

Suavizado del Suelo
- 
```subsurf = obj_suelo.modifiers.new(type='SUBSURF')```

Se añade:
-	Modificador Subdivision Surface
-	Shade Smooth

Resultado: El suelo se ve curvo y fluido.

Cámara Animada
-

```for f in range(1, 251):```

Se crean 250 frames.

La cámara:
-	Calcula su posición con la misma función seno.
-	Se mueve en Y progresivamente.
-	Mantiene altura constante.

Se insertan keyframes con:
```cam.keyframe_insert(data_path="location", frame=f)```
Resultado: La cámara recorre el pasillo siguiendo la curva.

para que la camara funcione debesmo dar clic en la camarita que aparece en blender debajo del zoom, y una vez  nos acerquen a vista de la camara, damoes enter y la camara empezara a correr si presionamos de nuevo enter se pausara.

Iluminación
- 
```bpy.ops.object.light_add(type='SUN')```

Se añade una luz tipo Sol elevada para iluminación uniforme.

Resultado
-
Acontinuacion se muestra el resultado:

<img width="770" height="494" alt="Captura de pantalla 2026-02-25 195800" src="https://github.com/user-attachments/assets/c518aa01-d7c1-4536-89ac-72c4919a44f4" />

Aqui se visualiza que la camara ya esta lista:
<img width="1267" height="679" alt="Captura de pantalla 2026-02-25 195839" src="https://github.com/user-attachments/assets/4fa355c6-1195-4e3b-88ed-291e8a3d6eef" />

Aqui se muestra como cambio el paronama:
<img width="1256" height="667" alt="Captura de pantalla 2026-02-25 195856" src="https://github.com/user-attachments/assets/50101e87-b9b9-4c6f-90a2-f1f08ebcf4f5" />

Codigo
-
Acontinuacion se muestra el codigo completo:
```Python
import bpy
import math
import bmesh

# ---------------- LIMPIAR ESCENA ----------------
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()

# ---------------- MATERIALES ----------------
def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (*color_rgb, 1.0)
    return mat

mat_negro = crear_material("Negro", (0.05, 0.05, 0.05))
mat_naranja = crear_material("Naranja", (1.0, 0.4, 0.0))
mat_suelo = crear_material("SueloGris", (0.4, 0.4, 0.4))

# ---------------- PARÁMETROS ----------------
largo_pasillo = 50
ancho_pasillo = 3
inicio_curva = 15
amplitud = 6
longitud_segmento = 3
grosor_pared = 0.8

# ---------------- CALCULAR POSICIONES ----------------
posiciones = [(0, 0, 0)]
x_actual, y_actual, direccion_actual = 0, 0, 0

for i in range(largo_pasillo):
    n = max(0, i - inicio_curva)
    offset = math.sin(n * 0.3) * amplitud * min(1.0, n/10)

    x_actual = offset
    y_actual += longitud_segmento
    posiciones.append((x_actual, y_actual, direccion_actual))

# ---------------- CREAR PAREDES (CUBOS) ----------------
for i in range(len(posiciones) - 1):
    x, y, angulo = posiciones[i]

    # Izquierda
    bpy.ops.mesh.primitive_cube_add(location=(x - ancho_pasillo, y, 1))
    pared_izq = bpy.context.active_object
    pared_izq.scale = (0.8, 0.8, 2)
    pared_izq.data.materials.append(mat_negro if i % 2 == 0 else mat_naranja)

    # Derecha
    bpy.ops.mesh.primitive_cube_add(location=(x + ancho_pasillo, y, 1))
    pared_der = bpy.context.active_object
    pared_der.scale = (0.8, 0.8, 2)
    pared_der.data.materials.append(mat_naranja if i % 2 == 0 else mat_negro)

# ---------------- CREAR SUELO CURVO ----------------
borde_izq = []
borde_der = []

for x, y, angulo in posiciones:
    borde_izq.append((x - ancho_pasillo + grosor_pared, y, 0))
    borde_der.append((x + ancho_pasillo - grosor_pared, y, 0))

mesh = bpy.data.meshes.new("SueloCurvo")
obj_suelo = bpy.data.objects.new("SueloCurvo", mesh)
bpy.context.collection.objects.link(obj_suelo)

bm = bmesh.new()
verts_izq = [bm.verts.new(p) for p in borde_izq]
verts_der = [bm.verts.new(p) for p in borde_der]

for i in range(len(verts_izq) - 1):
    bm.faces.new((verts_izq[i], verts_der[i],
                  verts_der[i + 1], verts_izq[i + 1]))

bm.to_mesh(mesh)
bm.free()

obj_suelo.data.materials.append(mat_suelo)

subsurf = obj_suelo.modifiers.new(name="Subdivision", type='SUBSURF')
subsurf.levels = 2
bpy.context.view_layer.objects.active = obj_suelo
bpy.ops.object.shade_smooth()

# ---------------- CÁMARA ANIMADA ----------------
bpy.ops.object.camera_add()
cam = bpy.context.active_object
cam.rotation_euler = (math.radians(90), 0, 0)

for f in range(1, 251):
    progreso = (f / 250) * (largo_pasillo - 1)

    n_cam = max(0, progreso - inicio_curva)
    offset_cam = math.sin(n_cam * 0.3) * amplitud * min(1.0, n_cam/10)

    cam.location.x = offset_cam
    cam.location.y = progreso * longitud_segmento
    cam.location.z = 1.5

    cam.keyframe_insert(data_path="location", frame=f)

# ---------------- LUZ ----------------
bpy.ops.object.light_add(type='SUN', location=(0, 0, 15))
 ```
