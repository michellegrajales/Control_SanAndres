# Registro y seguimiento de productores

Aplicación web sencilla para registrar productores, rubros, hectáreas, ubicación y seguimiento de producción.

## Funcionalidades
- Registro de nombre, cédula y tamaño total de finca.
- Varios rubros por productor, cada uno con su área en hectáreas.
- Mapa interactivo: haz clic para marcar la finca, arrastra el marcador o usa la ubicación del dispositivo.
- Directorio con búsqueda por nombre o cédula y filtro por rubro.
- Consulta de productores por rubro.
- Ficha individual con datos del productor y registro de siembra, cosecha estimada, avance, observaciones y rendimiento final.
- Edición y eliminación de registros.

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube `index.html` y este `README.md` a la raíz del repositorio.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio.

## Almacenamiento y respaldo
Esta versión guarda los datos en `localStorage` del navegador. Los registros quedan en el dispositivo y navegador donde se ingresaron; no se sincronizan entre usuarios o dispositivos. Si se borran los datos del navegador, se pueden perder.

**Para una base de datos compartida y segura**, el siguiente paso sería conectar Supabase o Firebase, implementar inicio de sesión, permisos por usuario y copias de seguridad. No uses esta versión local como único repositorio de información crítica.

## Mapa
El mapa usa Leaflet y teselas de OpenStreetMap, por lo que requiere conexión a internet. La geolocalización del dispositivo requiere permiso del usuario y normalmente HTTPS (GitHub Pages lo proporciona).


## Rubros precargados
La lista inicial incluye: Arroz a Chuzo Tecnología, Maíz Nuevo, Poroto, Yuca, Tomate de Mesa, Tomate Perita, Tomate Cherry, Zapallo Tradicional, Plátano, Pepino, Chayote, Aguacate, Maracuyá, Papaya y Limón Persa.
