# Demostración educativa: servidor MCP de alumnos

Esta práctica muestra cómo un agente compatible con MCP puede descubrir y ejecutar herramientas que consultan una base de datos local. El servidor es de solo lectura: ningún agente puede insertar, modificar o eliminar alumnos mediante MCP.

## 1. ¿Qué es MCP?

El Model Context Protocol (MCP) es un protocolo estandarizado para que una aplicación de IA descubra y utilice herramientas, recursos y datos ofrecidos por un servidor. En esta práctica, el agente no necesita conocer la implementación interna de SQLite: descubre cinco herramientas con nombres, tipos y descripciones, y las invoca mediante el protocolo MCP.

La comunicación usa `stdio`: el cliente inicia `servidor_mcp.py` como proceso hijo y ambos intercambian mensajes MCP por entrada y salida estándar.

## 2. Arquitectura del proyecto

```text
MCP_Alumnos/
├── .vscode/mcp.json       # Configuración local para VS Code/Copilot
├── alumnos.db             # SQLite generado por crear_bd.py
├── crear_bd.py            # Crea datos ficticios reproducibles
├── servidor_mcp.py        # FastMCP y cinco herramientas de lectura
├── probar_mcp.py          # Cliente MCP real sobre stdio
├── requirements.txt       # SDK oficial MCP, línea FastMCP v1
├── .gitignore
└── README.md
```

## 3. Instalación en Windows PowerShell

Abre PowerShell en la carpeta de la práctica:

```powershell
cd "C:\Users\mauri\Escritorio\ITNL\ago-dic 2026\PROGRAMACIÓN LÓGICA Y FUNCIONAL\MaterialDidáctico\Unidad4\MCP_Alumnos"
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

`FastMCP` está en la línea de mantenimiento v1 del SDK. Se usa `mcp[cli]>=1.28,<2` porque la línea v2 renombró `FastMCP` a `MCPServer`; la restricción mantiene el código alineado con el requisito didáctico.

## 4. Crear la base de datos

```powershell
python .\crear_bd.py
```

El script siempre reconstruye `alumnos.db` con los mismos 10 alumnos. Hay cuatro alumnos con promedio menor que 70 y el promedio general esperado es `76.5`.

## 5. Ejecutar las pruebas MCP

```powershell
python .\probar_mcp.py
```

La prueba inicia `servidor_mcp.py` como un proceso independiente, negocia la conexión MCP, lista las herramientas y ejecuta dos de ellas. También calcula las expectativas directamente desde SQLite para comparar las respuestas recibidas por MCP.

Salida esperada:

```text
OK: el servidor inició mediante stdio.
OK: se descubrieron 5 herramientas: ['alumnos_por_semestre', 'buscar_alumno', 'listar_alumnos', 'obtener_reprobados', 'promedio_grupo']
OK: obtener_reprobados() coincide con SQLite (4 alumnos).
OK: promedio_grupo() coincide con SQLite (76.5).
Todas las pruebas MCP finalizaron correctamente.
```

## 6. Configurar VS Code y GitHub Copilot

Abre como carpeta de VS Code la carpeta `MCP_Alumnos`, no la carpeta padre `Unidad4`. El archivo `.vscode/mcp.json` ya contiene una configuración local:

```json
{
  "servers": {
    "alumnos-mcp": {
      "type": "stdio",
      "command": "${workspaceFolder}\\.venv\\Scripts\\python.exe",
      "args": ["${workspaceFolder}\\servidor_mcp.py"]
    }
  }
}
```

En GitHub Copilot, abre Copilot Chat en modo **Agent**, revisa el servidor `alumnos-mcp` en el selector de herramientas y habilítalo. Después formula una pregunta que requiera consultar alumnos.

## 7. Configurar Codex sin cambiar configuraciones globales automáticamente

Codex puede registrar un servidor local con su comando MCP. Desde esta carpeta, una opción explícita es:

```powershell
codex mcp add alumnos-mcp -- .\.venv\Scripts\python.exe .\servidor_mcp.py
codex mcp list
```

Esto registra el comando en la configuración de Codex. Si no deseas modificar la configuración global del usuario, conserva únicamente `.vscode/mcp.json` para VS Code o registra el servidor en una configuración de proyecto aprobada por tu instalación de Codex. No se modificó ninguna configuración global durante esta práctica.

## 8. Cinco preguntas para probar el MCP desde un agente

<details>
<summary>Mostrar preguntas sugeridas</summary>

1. ¿Qué alumnos están reprobados y cuál es su promedio?
2. ¿Cuál es el promedio general del grupo?
3. Busca al alumno cuyo nombre contiene `ana`.
4. ¿Qué alumnos están inscritos en el semestre 8?
5. Lista todos los alumnos y ordénalos por el resultado que recibas.

</details>

Para comprobar que el agente usó MCP, observa en la conversación el registro o tarjeta de la llamada a una herramienta, por ejemplo `obtener_reprobados` o `promedio_grupo`. También puedes contrastar el resultado con `python .\probar_mcp.py`; la prueba demuestra la comunicación real cliente-servidor, no una llamada directa a funciones Python.

## 9. SQLite directo frente a herramientas MCP

| Consulta directa a SQLite | Herramientas MCP |
|---|---|
| El programa debe conocer la ruta, tabla y SQL. | El agente descubre el nombre, descripción y esquema de cada herramienta. |
| La aplicación controla directamente la conexión. | El servidor centraliza validaciones y consultas parametrizadas. |
| Es útil para mantenimiento interno. | Es útil para que distintos agentes compatibles consulten con una interfaz uniforme. |
| No hay una frontera de capacidades para el agente. | Solo se exponen operaciones de lectura definidas por el servidor. |

## 10. Herramientas disponibles

- `listar_alumnos()`: devuelve todos los alumnos.
- `obtener_reprobados()`: devuelve promedios menores de 70.
- `promedio_grupo()`: devuelve cantidad y promedio general.
- `buscar_alumno(nombre)`: busca sin distinguir mayúsculas y minúsculas.
- `alumnos_por_semestre(semestre)`: filtra por 6, 7 u 8.

Todas usan la ruta absoluta derivada de `__file__`, consultas parametrizadas cuando reciben parámetros y manejo de errores legible para el estudiante.
