# Tablero de carriles

El registro con el que una persona sigue sus ideas y el trabajo que un PM está llevando en los agentes de su PC.

## Entrada

**Idea**:
Un pensamiento sin formalizar.
_Avoid_: asunto

**MAYBE**:
El conjunto de **Ideas** que todavía no entraron en un **Carril**.

## Carril

**Carril**:
El seguimiento de una **Idea** desde que un **PM** la toma hasta que sus **Tareas** terminan. Tiene un solo **PM** y pertenece a un conjunto fijo de nombres que la persona agrega, sin borrarlos ni renombrarlos. Al cerrarse, su tarjeta pasa al **Histórico** y el nombre queda libre.
_Avoid_: asunto, workspace

**Histórico**:
El timeline de solo lectura de los **Carriles** cerrados. Cada tarjeta conserva su contenido y la fecha de cierre.

**PM**:
El orquestador de un **Carril**. Es hand-off (Grok-BOT, cc-pm, ac-pm) o end-to-end (a-pm, c-pm).
_Avoid_: tratar «orquestador» como un término distinto

**Hand-off**:
Un **PM** que delega el trabajo del **Carril**. La persona elige quién ocupa cada **Encargo** y en qué **Escritorio**.

**End-to-end**:
Un **PM** que delega el trabajo del **Carril** y elige a quién spawnea.

**Etapa**:
El punto del **Carril** en la secuencia: wayfinder o grill-with-docs, luego to-spec, luego to-tickets, luego ejecución.

**Estado**:
La situación de un **Carril** abierto: INVESTIGATING, IN PROGRESS, ON HOLD o QA TO CONFIRM. Se anota a mano.

## Tarea

**Tarea**:
Un issue de GitHub nacido en to-tickets dentro de un **Carril**. Puede ser trivial o muy compleja y sigue siendo una sola. El **PM** decide cuántas hacen falta para resolver el **Carril**.
_Avoid_: asunto, partirla según sus pull requests

**Fase**:
El punto de una **Tarea**: EN CARRIL, EN WK, EN OS, EN RV o DONE.

**DONE**:
La **Fase** en la que el **PM** da la **Tarea** por cerrada. Cuántos pull requests tenga no forma parte de esta fase.

**WK**:
El agente que codifica una **Tarea** que lleva PR.

**RV**:
El agente que audita el PR de una **Tarea**.

**OS**:
El agente oneshot de una **Tarea** trivial, que no lleva auditoría de un **RV**.

**Rol**:
El papel de un agente en un **Carril**: **PM**, **WK**, **RV** u **OS**. El **Escritorio** se anota en ese papel. Un mismo **Tool** puede tener un rol en un carril y otro en otro.
_Avoid_: tipo

**Encargo**:
El **Rol** encargado en una **Tarea**: **WK**, **RV** u **OS**, con su **Tool** y su **Escritorio**. Una tarea con PR ocupa WK y RV. Una tarea trivial ocupa solo OS.
_Avoid_: asiento

**Tool**:
Un ejecutor que puede ocupar un **Encargo**: pine, opencode, infinitary, vscode, atomic o codex. Corre en la PC o en la nube.
_Avoid_: harness

**Webapp**:
Web_01 o Web_02, la ventana donde corre un **Tool** en la nube. No es un **Encargo**.

## Dónde

**Escritorio**:
Un escritorio virtual de niri, del 01 al 09, anotado a mano en un **Rol**. La app no fija ninguno.
_Avoid_: workspace, tipo

## Registro

**Tablero**:
El registro de las **Ideas**, los **Carriles**, las **Etapas**, los **Estados**, las **Tareas**, los **Encargos** y los **Escritorios**. Muestra MAYBE y un timeline a la vez: los **Carriles** abiertos, o el **Histórico**. Cada **Carril** se corrige en su tarjeta. Se puede filtrar por **Estado** y por **Fase**. Las skills del **PM** corren fuera de él. Cualquier dato se puede corregir a mano. Ningún agente lo escribe en este esfuerzo.
