# Estrategia de Diseño UI/UX: "Fog & Rust" (RPG Inspirado en Silent Hill)

## 1. Dirección Visual y Concepto
La estética se denomina **"Elegancia Decadente"**. Buscamos una interfaz que se sienta como un objeto encontrado en un entorno hostil: oxidada, analógica, pero técnicamente precisa.

*   **Atmósfera:** Opresiva, psicológica, liminal, táctil.
*   **Principios de Diseño:**
    *   **Claridad en el Caos:** La interfaz debe ser legible a pesar de la textura.
    *   **Inmersión Diegética:** Elementos que parecen pertenecer al mundo del juego (papel viejo, metal corroído).
    *   **Tensión Visual:** Uso de espacios negativos amplios y contrastes súbitos.

## 2. Paleta de Color y Tipografía
*   **Paleta:**
    *   **Fondo Primario:** `#0A0A0A` (Negro abisal).
    *   **Superficies:** `#1A1614` (Marrón ceniza oscuro).
    *   **Acento (Peligro/Tensión):** `#8B0000` (Rojo sangre seca).
    *   **Texto Principal:** `#D1D1D1` (Gris neblina).
    *   **Acento Secundario:** `#4A5D4E` (Verde moho apagado).
*   **Tipografía:**
    *   **Titulares:** *Crimson Text* o *Playfair Display* (Serif elegante, clásica, algo inquietante).
    *   **Cuerpo/Datos:** *Inter* o *Roboto Mono* (Sans-serif/Mono para legibilidad máxima en datos complejos).

## 3. Componentes Base y Navegación
*   **Tarjetas:** Bordes ligeramente irregulares, sombras internas sutiles (efecto profundidad).
*   **Botones:** Estilo minimalista con bordes de 1px; estados hover con efecto de "parpadeo" o ruido visual.
*   **Navegación:**
    *   **Móvil:** Barra inferior persistente para acciones rápidas + menú hamburguesa táctico.
    *   **Escritorio:** Sidebar izquierdo colapsable con iconografía simbólica.

---

## 4. Estructura de Pantallas por Rol

### ROL: JUGADOR (Enfoque en Inmersión y Agilidad)
*   **Dashboard Jugador:** Resumen de estado, próxima sesión y notificaciones de "susurros".
*   **Ficha de Personaje:** Layout de "expediente médico". Foto granulada, estadísticas vitales.
*   **Estado Mental:** Un medidor radial u horizontal con distorsión visual (CSS filters) según aumenta el trauma.
*   **Inventario:** Rejilla táctil. Al seleccionar un objeto, se muestra una inspección 3D o imagen detallada con descripción críptica.

### ROL: GM (Enfoque en Control y Multitarea)
*   **Mapa Maestro:** Capas de visibilidad (Fog of War). El GM ve lo que los jugadores no.
*   **Panel de Tensión:** Slider global que cambia el "mood" de la app de los jugadores (ej. activa modo pesadilla: cambia colores de la interfaz de todos en tiempo real).
*   **Gestión de Escenas:** Tarjetas rápidas con descripciones, NPCs presentes y música ambiente.

### ROL: ADMINISTRADOR (Enfoque en Datos y Gestión)
*   **Métricas:** Gráficos de actividad, retención y uso de recursos del servidor.
*   **Permisos:** Matriz clara de roles para evitar errores críticos.

---

## 5. Recomendaciones Mobile-First y UX
*   **Layout Móvil:** Todo al alcance del pulgar. Las fichas de personaje deben ser verticales, priorizando la lectura de salud y cordura sobre el inventario.
*   **Adaptación a Escritorio:** Aprovechar el ancho para paneles laterales de chat narrativo o registros de dados persistentes.
*   **Riesgos a Evitar:** 
    *   Exceso de texturas que dificulten la lectura.
    *   Iconografía demasiado abstracta que confunda al usuario.
    *   Falta de feedback visual en acciones críticas (un RPG requiere confirmación clara).

---

## 6. Listado de Pantallas a Diseñar
1.  **Landing:** Atractiva, misteriosa, con llamada a la acción clara.
2.  **Login/Registro:** Minimalista, con fondo cinematográfico de neblina.
3.  **Dashboard (Jugador/GM/Admin):** Estructura modular.
4.  **Ficha de Personaje & Estado Mental:** El corazón de la experiencia del jugador.
5.  **Mapa Maestro & Panel de Tensión:** Las herramientas críticas del GM.