# Red Gold Plus Bogotá

Buscador de clínicas y especialistas de la red **MedicAll Gold - Plus** en Bogotá: por especialidad, sede y localidad, con mapa.

**Ver la página:** https://santiagoapp.github.io/red-gold-plus/

Proyecto personal, no oficial. Los datos son una copia del [directorio médico público](https://www.allia2net.com.co/ngx-medical-directory/home/app) tomada el 15 de diciembre de 2026 y no se actualizan solos. Confirma la cobertura antes de pedir una cita.

## Archivos

- `index.html`: la página completa, sin dependencias ni compilación
- `data.json`: prestadores y especialidades
- `geo.json`: localidades y avenidas
- `base.json`: calles, parques y agua del mapa

## Verla en local

```
python3 -m http.server 8000
```

## Fuentes del mapa

Calles, parques y agua: © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL). Localidades: IDECA.
