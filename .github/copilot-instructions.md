# MCP Gastos - Instrucciones para Agentes de IA

## Arquitectura del Proyecto

Este es un **servidor MCP (Model Context Protocol)** construido con FastMCP que gestiona gastos personales mediante un archivo CSV. El servidor expone:
- **Tool**: `agregar_gasto` - Añade gastos al CSV
- **Resource**: `resource://gastos` - Consulta gastos formateados para LLMs
- **Prompt**: Guía para usar la herramienta de agregar gastos

## Estructura de Datos

**Archivo central**: `gastos.csv` con columnas fijas:
```
Fecha,Categoría,Cantidad,Método de pago
```

- **Fecha**: Formato `YYYY-MM-DD` (ISO 8601)
- **Categoría**: Texto libre (ej: "Alimentación", "Transporte", "Salud")
- **Cantidad**: Float con 2 decimales
- **Método de pago**: Texto descriptivo (ej: "Tarjeta de crédito", "Efectivo")

## Convenciones del Proyecto

### Manejo de CSV
- Siempre usar `encoding='utf-8'` para compatibilidad con caracteres especiales
- Usar `newline=''` al abrir archivos CSV para escritura
- Formatear cantidades con `.2f` para consistencia de decimales
- El archivo se crea automáticamente con encabezados si no existe

### Formato de Retorno para LLMs
Los recursos MCP deben retornar datos en **Markdown estructurado** con:
- Encabezados jerárquicos (`#`, `##`, `###`)
- Estadísticas calculadas (totales, agrupaciones)
- Formato legible con bullets y tablas cuando corresponda
- Ver `datos_de_gastos()` como referencia

### Estructura de Decoradores FastMCP
```python
@mcp.tool              # Para funciones ejecutables
@mcp.resource(uri)     # Para datos consultables
@mcp.prompt()          # Para plantillas de prompts
```

## Comandos de Desarrollo

**Ejecutar el servidor MCP**:
```bash
python main.py
```

**Instalar dependencias**:
```bash
pip install fastmcp
```

## Patrones Específicos

### Manejo de Errores
Todas las funciones MCP deben:
1. Validar existencia de archivos con `os.path.exists()`
2. Capturar excepciones con try/except
3. Retornar mensajes descriptivos en español (no levantar excepciones)

### Agregar Nuevas Funcionalidades
Al extender el MCP:
- Mantener CSV como única fuente de verdad
- Los tools modifican datos, los resources solo consultan
- Formatear output pensando en consumo por LLMs (texto estructurado, no JSON crudo)
- Documentar parámetros con docstrings tipo Google

### Ejemplo de Tool
```python
@mcp.tool
def nueva_funcionalidad(param: tipo):
    """
    Descripción clara.
    
    Args:
        param: Descripción del parámetro
    """
    try:
        # Lógica
        return "Mensaje de éxito"
    except Exception as e:
        return f"Error: {str(e)}"
```

## Notas Importantes

- El proyecto usa Python 3.14+ (ver `pyproject.toml`)
- FastMCP v2.13.1+ es requerido
- Todas las rutas de archivos son relativas al directorio del proyecto
- El CSV puede tener líneas vacías al final - el código debe ser tolerante a esto
