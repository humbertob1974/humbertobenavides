# Cómo subir fotos y editar los autos

**Forma fácil:** abra **humbertobenavides.com/autos/admin**. Ahí agrega autos, sube fotos (se reducen solas) y marca cuáles están en venta. En la sección **Paquetes de sesión** cambia nombre, precio y descripción de cada paquete y elige qué fotos se muestran en cada uno. La primera vez le pide una llave de GitHub y le explica cómo crearla.

Lo de abajo es la forma manual, por si algún día la necesita.

La galería vive en la carpeta `autos/` de su sitio (humbertobenavides.com/autos).
Todo se hace desde el navegador en GitHub, sin instalar nada. Cada cambio aparece en el sitio en 1 a 2 minutos.

**La galería crece sola:** un auto solo aparece cuando tiene al menos una foto. Puede dar de alta los 6 autos desde ahora con `"fotos": []` y ninguno se verá hasta que le agregue fotos. Mientras no haya ningún auto con fotos, la página muestra el aviso "The collection is being photographed".

## 1. Subir fotos

1. Abra https://github.com/humbertob1974/humbertobenavides/tree/main/autos/img
2. Toque **Add file → Upload files** y arrastre sus fotos.
3. Abajo, toque **Commit changes**.

Recomendaciones:
- Formato **JPG**, horizontal, de unos **2400 px de ancho** y menos de **1.5 MB** cada una.
- Nombres sin espacios ni acentos, con el id del auto al inicio: `mustang-1967-perfil.jpg`, `mustang-1967-interior.jpg`.
- La primera foto de la lista es la portada del auto.

## 2. Agregar las fotos al auto

1. Abra https://github.com/humbertob1974/humbertobenavides/blob/main/autos/autos.json
2. Toque el lápiz (**Edit this file**).
3. Busque su auto (o agréguelo con la plantilla de la sección 3) y, en `"fotos"`, agregue una línea por foto:

```json
"fotos": [
  { "src": "img/mustang-1967-perfil.jpg", "titulo": { "en": "Studio profile", "es": "Perfil en estudio" } },
  "img/mustang-1967-interior.jpg"
]
```

El título es opcional: puede poner solo el nombre del archivo entre comillas.
Cuide las comas: van entre elementos, pero no después del último.

4. Toque **Commit changes**.

## 3. Datos del auto

Cada auto se ve así. Los textos pueden ir en los dos idiomas (`{"en": "...", "es": "..."}`) o como texto simple si son iguales:

```json
{
  "id": "mustang-1967",
  "marca": "Ford",
  "modelo": "Mustang Fastback",
  "anio": 1967,
  "color": { "en": "Candy Apple Red", "es": "Rojo Candy Apple" },
  "motor": "V8 289 ci",
  "transmision": { "en": "4-speed manual", "es": "Manual de 4 velocidades" },
  "kilometraje": "68,400 mi",
  "enVenta": true,
  "precio": "$85,000 USD",
  "descripcion": { "en": "...", "es": "..." },
  "fotos": [],
  "datosDeEjemplo": false
}
```

- `id`: único, sin espacios ni acentos. También es el enlace directo: humbertobenavides.com/autos/#mustang-1967
- `enVenta`: `true` muestra la etiqueta "For sale / En venta" y el precio; `false` lo muestra como colección privada.
- `datosDeEjemplo`: póngalo en `false` cuando los datos sean reales. Si ningún auto lo tiene en `true`, desaparece el aviso de "muestra".
- Un auto sin fotos no aparece en la galería.

Si algo deja de cargar después de editar, casi siempre es una coma o comilla de más en `autos.json`. Puede revisarlo en https://jsonlint.com
