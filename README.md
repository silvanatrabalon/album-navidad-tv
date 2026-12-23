# album-navidad-tv

Fotos y `albums.json` que lee la app de la TV.

Formato de `albums.json`:

```json
{ "albums": [ { "name": "Nombre", "photos": ["carpeta/001.jpg", "carpeta/002.jpg"] } ] }
```

Las rutas son relativas a `albums.json`. Las fotos se publican sin metadatos (sin ubicación GPS).
