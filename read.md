
# Proyecto de Predicción de Precipitación

## Descripción del Proyecto

Una aplicación para la predicción de precipitación y visualización de estadísticas meteorológicas utilizando la API de datos abiertos del gobierno de Colombia (SODA API). Contiene datos sobre la cantidad de lluvia registrada cada 10 minutos en diferentes estaciones meteorológicas ubicadas sobre el territorio colombiano, verificados mediante control de calidad básico según recomendaciones de la Organización Meteorológica Mundial (OMM).
## Problematica:

En Villavicencio, muchos agricultores han perdido sus cosechas debido a inundaciones o sequías repentinas causadas por lluvias intensas e impredecibles. La falta de un sistema de alerta temprana basado en datos precisos de precipitación ha dificultado la capacidad de los agricultores para prepararse adecuadamente y proteger sus cultivos de estos fenómenos meteorológicos extremos.

## Fuente de Datos

**API de Precipitación - IDEAM Colombia**
- **Endpoint**: `https://www.datos.gov.co/api/v3/views/s54a-sgyg/query.json`
- **Dataset ID**: s54a-sgyg
- **Total de registros**: 252,134,638 (252M filas)
- **Frecuencia de datos**: Cada 10 minutos
- **Cobertura**: Estaciones meteorológicas en territorio colombiano
- **Última actualización**: 1 de noviembre de 2025
- **Creado**: 27 de agosto de 2019
- **Vistas**: 36,1K | **Descargas**: 11,4K

## Estructura de Datos

### Campos principales (12 columnas):
- `CodigoEstacion`: Código único de identificación de la estación
- `CodigoSensor`: Código de identificación del sensor
- `FechaObservacion`: Fecha y hora de la observación (marca de tiempo)
- `ValorObservado`: Valor de precipitación medido (número)
- `NombreEstacion`: Nombre de la estación meteorológica
- `Departamento`: Departamento de ubicación
- `Municipio`: Municipio de ubicación
- `ZonaHidrografica`: Zona hidrográfica de la estación
- `Latitud` / `Longitud`: Coordenadas geográficas (números)
- `DescripcionSensor`: Precipitación
- `UnidadMedida`: Milímetros

## Funcionalidades

### Predicción
- Análisis de patrones de precipitación
- Modelos predictivos basados en datos históricos
- Detección de fenómenos extremos
- Estudios climáticos e hidrológicos
- Apoyo a sistemas de alerta temprana

### Visualización
- Estadísticas en tiempo real
- Mapas interactivos de precipitación
- Gráficos de tendencias temporales
- Dashboard de alertas tempranas

## Tecnologías

### API Integration
```javascript
// Ejemplo de consulta con jQuery
$.ajax({
    url: "https://www.datos.gov.co/api/v3/views/s54a-sgyg/query.json",
    type: "POST",
    headers: {
        'Content-Type': 'application/json',
        'X-App-Token': "YOUR_APP_TOKEN"
    },
    data: JSON.stringify({
        query: 'SELECT * WHERE departamento = "ANTIOQUIA"',
        page: { pageNumber: 1, pageSize: 1000 }
    })
});
```

### Formatos de datos soportados
- JSON
- CSV
- XML
- GeoJSON

## Información del Proveedor

**Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM)**
- **Sector**: Ambiente y Desarrollo Sostenible
- **Orden**: Nacional
- **Área**: Gestión de Datos y Red Meteorológica
- **Ubicación**: Bogotá D.C.
- **Cobertura**: Nacional
- **Idioma**: Español
- **Frecuencia de actualización**: Diaria

## Consideraciones Importantes

⚠️ **Limitaciones y términos de uso**:
- Datos no validados por IDEAM - requieren verificación adicional
- Datos crudos instantáneos de sensores automáticos
- Posibles retrasos en transmisión por frecuencias de envío
- Errores potenciales en sensores fuera de límites normales
- Datos corregidos/eliminados según control de calidad OMM
- No apto como evidencia jurídica ante entes de control
- Uso e interpretación bajo exclusiva responsabilidad del usuario
- Exime al IDEAM de validación posterior o justificación

## Licencia

Creative Commons Atribución | Compartir Igual 4.0 Internacional

**Fuente**: http://www.ideam.gov.co

---

*Desarrollado utilizando la API de datos abiertos de Colombia - IDEAM*
*Categoría: Ambiente y Desarrollo Sostenible | Etiquetas: estación, precipitación, ideam*

