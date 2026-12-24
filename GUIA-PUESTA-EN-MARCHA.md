# Guía de puesta en marcha

## 1. Tablas de n8n
En n8n, abrí **Data tables > Create data table** y creá tres tablas con **Import CSV**, usando los archivos de la carpeta `tablas/`:

| Nombre exacto | Archivo |
|---|---|
| `equipos` | `equipos.csv` |
| `tickets` | `tickets.csv` |
| `avisos` | `avisos.csv` |

Dejá los tipos de columna que propone n8n. `tickets` y `avisos` empiezan vacías.

## 2. n8n
1. Creá un workflow, abrí el menú de tres puntos y elegí **Import from file**. Seleccioná `workflow-agente-rag.json`.
2. Asigná la credencial de Google Gemini (clave gratuita de [Google AI Studio](https://aistudio.google.com/apikey)) a `Modelo Gemini`, `Modelo de respaldo` y `Embeddings Gemini`. Es la única que hace falta.
3. Guardá.

## 3. Cargar el playbook
Ejecutá `Subir playbook` y cargá `base-conocimiento/playbook-triage.txt`. El nodo `Indexar playbook` tiene que terminar en verde. Repetilo si n8n se reinicia: cada carga reemplaza la anterior.

## 4. Probar
**Opción simple:** ejecutá `Cargar ticket (formulario)` y completá los datos del caso 1 de `pruebas/casos-de-prueba.json`.

**Con webhook:** en `Recibir ticket (webhook)` hacé clic en **Listen for test event**, copiá la *Test URL* y ejecutá en la terminal, con tu URL:

```bash
curl -X POST 'TU_TEST_URL' -H 'Content-Type: application/json' -d '{"ticket":"OPS-101","titulo":"URGENTE: débito rechazado","descripcion":"Desde esta mañana las tarjetas de débito son rechazadas en el checkout. Con tarjeta de crédito la compra se completa bien.","impacto":"alto"}'
```

Resultado esperado: criticidad **Media**, equipo **Pagos**, estado **Pendiente de validación PO**.

Para probar un error, cambiá temporalmente el nombre de la tabla en `Leer equipos`. El ticket tiene que terminar como **Error técnico**.

## 5. Capturas
Ya están en `capturas/` y enlazadas en el README. Si cambiás el workflow, reemplazalas con los mismos nombres.

## 6. Entregar
1. Creá un repositorio en GitHub, elegí **Add file > Upload files** y arrastrá el contenido de esta carpeta.
2. Verificá que quien corrige pueda abrirlo y que las capturas se vean en el README.
