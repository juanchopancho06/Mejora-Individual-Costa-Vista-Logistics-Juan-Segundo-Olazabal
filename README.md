# Mejora funcional — Ruta de picking de un pedido

**Materia:** Programación 2 — TPO (Centro Logístico de Distribución)
**Integrante:** Juan Segundo Olazabal

Este documento describe **únicamente la mejora** incorporada al Trabajo Práctico. El resto del sistema (los 6 TDA y la clase de gestión) ya estaba entregado en la versión original.

---

## 1. Descripción de la nueva funcionalidad

Se agregó al sistema la capacidad de **calcular la ruta de recolección (picking) de un pedido** dentro del depósito.

Antes, despachar un pedido con `despacharProximoPedido()` solo descontaba el stock de cada producto, sin considerar **dónde** están físicamente esos productos ni **en qué orden** conviene recorrerlos. En un depósito real, un operario tiene que caminar hasta cada ubicación a levantar los productos del pedido antes de despacharlo.

La mejora es el método:

```java
centro.generarRutaPicking(pedido);
```

que, dado un pedido, **parte del muelle de entrada** del depósito y muestra el camino más corto para llegar a la ubicación de cada producto del pedido, encadenando los tramos y acumulando el **recorrido total en cantidad de saltos**.

El punto de partida (muelle) se define una sola vez con:

```java
centro.establecerMuelle(muelle);
```

---

## 2. Justificación: por qué es útil

- **Resuelve una necesidad real del sistema:** el picking es el paso físico previo al despacho. Sin él, el sistema conoce el stock pero ignora por completo la logística de armar el pedido.
- **Aprovecha el grafo del depósito**, que hasta ahora solo se usaba para consultar un camino aislado entre dos ubicaciones. Con la mejora, el grafo pasa a dar servicio directo al flujo de pedidos.
- **Es una mejora medible:** devuelve el recorrido total (en saltos), un dato concreto que podría usarse para comparar pedidos, ordenar tareas o estimar tiempos de preparación.

---

## 3. TDA utilizados

La funcionalidad **combina tres TDA** (no usa una estructura de forma aislada):

| TDA | Rol en la mejora |
|-----|------------------|
| **Grafo** (`GrafoMatrizAdyacencia`) | Calcula, con BFS, el camino más corto de cada tramo del recorrido. |
| **Diccionario / Pedido** | De cada producto del pedido se obtiene su `Ubicacion` (dato de dominio localizado por código). |
| **Cola FIFO** (`Cola<Pedido>`) | El pedido sobre el que se genera la ruta vive en la línea de expedición; internamente el BFS del grafo también usa una `Cola<Integer>`. |

---

## 4. Integración con el resto del programa

La mejora se apoya en lo que ya existía y agrega lo mínimo necesario:

1. **`GrafoMatrizAdyacencia` (TDA ampliado).** Se agregó el método `caminoMasCortoConSaltos(origen, destino)`: es el mismo BFS que ya tenía `caminoMasCorto`, pero además **devuelve la cantidad de saltos** del tramo (o `-1` si no hay camino). Ese valor de retorno es lo que permite acumular el recorrido total. (También se declaró en la interfaz `IGrafo`.)

2. **`CentroLogistico` (clase de gestión).** Se agregó:
   - el atributo `muelle` y su método `establecerMuelle(...)`;
   - el método `generarRutaPicking(pedido)`, que arranca en el muelle y **encadena** `caminoMasCortoConSaltos` una vez por cada ítem del pedido, en el orden en que fueron cargados, sumando los saltos.

3. **`Main`.** El mapa del depósito (vértices + aristas + muelle) ahora se arma **antes** de los pedidos, porque el picking necesita el grafo cargado. Se agregaron los casos de prueba de la ruta de picking.

El método recorre las paradas **en el orden del pedido**: reutiliza el BFS existente aplicándolo de forma encadenada, sin introducir un algoritmo nuevo.

---

## 5. Código fuente

Archivos con los cambios de la mejora (dentro de `Mejoragrafo/`):

- `tda/IGrafo.java` — declaración del método nuevo.
- `tda/GrafoMatrizAdyacencia.java` — `caminoMasCortoConSaltos(...)`.
- `service/CentroLogistico.java` — `muelle`, `establecerMuelle(...)`, `generarRutaPicking(...)`.
- `app/Main.java` — mapa armado antes de los pedidos + casos de prueba de picking.

El proyecto es autónomo: compila y corre por sí solo.



## 6. Evidencia de ejecución

Mapa del depósito usado en la prueba (aristas no dirigidas):

```
muelle(UB-00) - u1(A) - u2(B) - u3(C) - u5(E)
                 u1(A) - u4(D) - u5(E)
```

Salida de los casos de prueba de la mejora:

```
----- Ruta de picking de PED-1 (P001-u1, P002-u2) -----
Ruta de picking del pedido PED-1 (arranca en el muelle Ubicacion[UB-00: pasillo MUELLE, estanteria 0, posicion 0]):
  Recolectar P001 (Lavandina 1L) en Ubicacion[UB-01: pasillo A, estanteria 1, posicion 3]:
    Ubicacion[UB-00: ...MUELLE...]  ->  Ubicacion[UB-01: ...A...]
  Recolectar P002 (Jabon en polvo) en Ubicacion[UB-02: pasillo B, estanteria 2, posicion 5]:
    Ubicacion[UB-01: ...A...]  ->  Ubicacion[UB-02: ...B...]
Recorrido total de picking: 2 saltos.

----- Ruta de picking de PED-2 (P003-u3) -----
Ruta de picking del pedido PED-2 (arranca en el muelle Ubicacion[UB-00: ...MUELLE...]):
  Recolectar P003 (Esponja x3) en Ubicacion[UB-03: pasillo C, estanteria 1, posicion 1]:
    Ubicacion[UB-00: ...MUELLE...]  ->  Ubicacion[UB-01: ...A...]  ->  Ubicacion[UB-02: ...B...]  ->  Ubicacion[UB-03: ...C...]
Recorrido total de picking: 3 saltos.

----- Ruta de picking de un pedido vacio (debe avisar) -----
El pedido PED-3 no tiene items para recolectar.
```

### Casos de prueba cubiertos

| Caso | Entrada | Resultado esperado | Resultado obtenido |
|------|---------|--------------------|--------------------|
| Pedido con 2 productos | PED-1: P001-u1, P002-u2 | `muelle→u1` (1) + `u1→u2` (1) = 2 saltos | **2 saltos** |
| Pedido con 1 producto lejano | PED-2: P003-u3 | `muelle→u1→u2→u3` = 3 saltos | **3 saltos** |
| Pedido sin items | PED-3 vacío | Aviso, no rompe | Mensaje de aviso |
| Sin muelle definido | (validación) | Aviso y `return` | Controlado en el método |
