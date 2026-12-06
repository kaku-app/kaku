Status: ready-for-agent

# Spec: tablero de carriles

Vocabulario: [GLOSSARY.md](GLOSSARY.md). Una sola costura: lo que la persona ve y puede corregir en el tablero. El registro y la página se prueban por ese comportamiento.

## Problem Statement

Una persona lleva muchas ideas y varios agentes a la vez, en la PC y en la nube. Pierde de vista qué carril está abierto, quién lo orquesta, en qué fase está cada tarea, qué tool la tiene y en qué escritorio de niri quedó. Quiere verlo de un vistazo y corregirlo a mano, sin arrastrar tarjetas de una columna a otra.

## Solution

Un tablero de una sola pantalla. A la izquierda, MAYBE y los filtros. En el centro, un timeline de tarjetas de carril. A la derecha, un hueco vacío. Cada tarjeta se edita en su sitio. Las listas se recorren con el teclado. Al cerrar un carril, la tarjeta pasa a un histórico de solo lectura y el nombre queda libre.

## User Stories

1. Como operador, quiero escribir una idea en MAYBE con su fecha y hora, para no perder un pensamiento sin formalizar.
2. Como operador, quiero que editar el texto de una idea no cambie su fecha y hora, para conservar el orden en que apareció.
3. Como operador, quiero ver MAYBE aparte del timeline, para distinguir lo que quiero hacer de lo que ya está en un carril.
4. Como operador, quiero promover una idea y que el tablero proponga el carril libre más antiguo, para ocupar un nombre que ya existe.
5. Como operador, quiero elegir otro carril libre en vez del propuesto, para decidir dónde cae la idea.
6. Como operador, quiero que al promover la idea salga de MAYBE y el carril herede su título, para no copiarlo a mano.
7. Como operador, quiero elegir el PM y su escritorio al promover, para saber quién sostiene el carril y dónde está.
8. Como operador, quiero que el carril guarde la fecha y hora en que se abrió, para ordenar el timeline.
9. Como operador, quiero que editar el título del carril no mueva esa fecha, para que el orden no salte al corregir un texto.
10. Como operador, quiero agregar un nombre de carril cuando no hay ninguno libre, como parte de promover, para no quedarme sin lugar.
11. Como operador, quiero que un nombre creado no se borre ni se renombre, para que el histórico y el carril vivo sigan siendo reconocibles.
12. Como operador, quiero que el primer corte no traiga carriles sembrados, para nombrarlos yo.
13. Como operador, quiero un timeline vacío cuando no hay carriles abiertos, para ver de inmediato que no hay trabajo en curso.
14. Como operador, quiero que un carril nuevo entre arriba del timeline, para ver lo reciente primero.
15. Como operador, quiero ver en la tarjeta el estado del carril, para saber si está en INVESTIGATING, IN PROGRESS, ON HOLD o QA TO CONFIRM.
16. Como operador, quiero cambiar ese estado a mano, para que el tablero no lo deduzca de las tareas.
17. Como operador, quiero ver la etapa del carril en la tarjeta, para saber si va en wayfinder, grill-with-docs, to-spec, to-tickets o ejecución.
18. Como operador, quiero ver el PM y su escritorio en la tarjeta, para encontrar al orquestador.
19. Como operador, quiero que el PM no sea un encargo, para no confundir al dueño del carril con quien ejecuta una tarea.
20. Como operador, quiero que hand-off y end-to-end deleguen igual, para que los dos modos cuiden el carril.
21. Como operador, quiero anotar yo el WK, el OS, el RV y sus escritorios cuando el PM es hand-off, para decidir quién trabaja según la cuota.
22. Como operador, quiero anotar a mano a quién spawneó un PM end-to-end, para verlo en el tablero aunque él haya elegido.
23. Como operador, quiero crear una tarea dentro del carril, para que el PM reparta el trabajo en las tareas que él decida.
24. Como operador, quiero que una tarea nazca en EN CARRIL, para ver que todavía la tiene el PM.
25. Como operador, quiero que la tarea que hace el PM se quede en la tarjeta hasta DONE, para no sacarla del carril.
26. Como operador, quiero pasar una tarea compleja a EN WK, con su tool y su escritorio, para ver quién codifica y dónde.
27. Como operador, quiero que al terminar el WK la fase vuelva a EN CARRIL y el encargo siga anotado, para no perder al agente ni su escritorio.
28. Como operador, quiero pasar esa tarea a EN RV, para que alguien audite el PR.
29. Como operador, quiero que el RV no cierre la tarea, para que el cierre lo decida el PM.
30. Como operador, quiero devolver la tarea a EN WK cuando el RV reporta bloqueo, para reiniciar el ciclo.
31. Como operador, quiero pasarla a DONE cuando el RV reporta APRUEBO, para que el PM la cierre.
32. Como operador, quiero pasar una tarea trivial a EN OS, con su tool y su escritorio, para ver al oneshot y dónde está.
33. Como operador, quiero que la tarea trivial no pase por EN RV, para no auditar un cambio que no lo necesita.
34. Como operador, quiero cerrar la tarea trivial en DONE cuando vuelve al PM, para darla por terminada.
35. Como operador, quiero que una tarea en DONE siga visible en la tarjeta, con su agente y su escritorio, para recordar quién la hizo.
36. Como operador, quiero que una tarea en DONE no cierre el carril si queda otra abierta, para no archivar trabajo a medias.
37. Como operador, quiero que una tarea con PR tenga encargo de WK y de RV, para ver a los dos.
38. Como operador, quiero que una tarea trivial tenga solo encargo de OS, para no inventar un auditor.
39. Como operador, quiero usar el mismo tool como WK en un carril y como RV en otro, para seguir la cuota y no el nombre de la herramienta.
40. Como operador, quiero elegir el escritorio del 1 al 9 o dejarlo vacío, para no fijar un número en la app.
41. Como operador, quiero agregar un agente a la lista sin soltar el teclado, para nombrar un tool nuevo.
42. Como operador, quiero que ese agente nuevo no reciba un escritorio al agregarse, para anotarlo yo en el rol.
43. Como operador, quiero que la lista arranque con Grok-BOT, cc-pm, ac-pm, a-pm, c-pm, pine, opencode, infinitary, vscode, atomic, codex, Web_01 y Web_02, para no teclear los que ya uso.
44. Como operador, quiero filtrar por estado del carril y por fase de la tarea, para ver solo el corte que me importa.
45. Como operador, quiero cambiar entre el timeline de abiertos y el histórico desde la izquierda, para no mezclar lo vivo con lo cerrado.
46. Como operador, quiero recorrer una lista con izquierda y derecha, para cambiar la opción sin el ratón.
47. Como operador, quiero pasar de campo con arriba y abajo, también en los textos, para recorrer la tarjeta con el teclado.
48. Como operador, quiero que en un texto izquierda y derecha muevan el cursor, para poder corregir el título.
49. Como operador, quiero abrir la misma lista con el ratón, para no depender de una sola mano.
50. Como operador, quiero cerrar un carril y ver su tarjeta completa en el histórico, para conservar título, PM, escritorio, estado, etapa, tareas, encargos y la fecha en que se abrió.
51. Como operador, quiero que el histórico guarde la fecha y hora del cierre y ordene con ella, para leer la historia de la más reciente a la más antigua.
52. Como operador, quiero que en el histórico no se pueda cambiar ninguna opción, para que el archivo no se reescriba.
53. Como operador, quiero que al cerrar el nombre quede libre, para usarlo con otra idea.
54. Como operador, quiero que la idea cerrada no vuelva a MAYBE, para no reabrirla sola.
55. Como operador, quiero que si reutilizo un nombre el histórico conserve la tarjeta vieja, con su título y su cierre, para no pisar la historia.
56. Como operador, quiero un hueco vacío a la derecha, para reservar el lugar de los issues y los pull requests sin llenarlo todavía.
57. Como operador, quiero corregir cualquier dato a mano, para arreglar una fase o un escritorio cuando la cuota cambia.
58. Como operador, quiero que ningún agente escriba el tablero, para que el registro lo lleve solo la persona.
59. Como operador, quiero abrir el tablero en esta PC sin contraseña mientras no haya un MVP desplegado, para usarlo en local.
60. Como operador, quiero poner en la tarea el enlace a su issue de GitHub cuando ya exista, para saltar del tablero al trabajo.
61. Como cualquier persona con la dirección, quiero abrir el tablero publicado sin contraseña, para leerlo.
62. Como operador, quiero el primer corte con la navegación, la densidad y la tipografía de X, en tema oscuro y en tema claro, para recorrer las tres zonas.

## Implementation Decisions

- La página es React. La herramienta de build y de desarrollo es Vite+. El registro y el despliegue son Cloudflare. No hay otro camino.
- El registro es D1, en el plan Workers Free. La página sale de assets estáticos. Cada carga hace pocas consultas. El plan de 5 USD queda fuera mientras esos topes alcancen.
- Hasta un MVP viable el tablero corre solo en esta PC, con el mismo esquema que tendrá en Cloudflare. Quien usa la máquina puede abrirlo. Al publicarlo en el Workers Free plan, la dirección queda abierta: quien la tenga lee el tablero. No hay contraseña ni otro producto de Cloudflare. La edición sigue a mano.
- Hay cuatro registros. Ideas: texto y fecha y hora de escritura. Carriles: nombre, si está libre, título, PM, escritorio del PM, estado, etapa y fecha de apertura. Tareas: carril, título, enlace al issue si existe, y fase. Encargos: tarea, rol (WK, RV u OS), tool y escritorio.
- El PM y su escritorio viven en el carril. No hay tabla de escritorios ni un número atado a un tool.
- Al cerrar, el carril vivo queda libre y una copia de la tarjeta pasa al histórico con la fecha de cierre. Esa copia no se edita. El timeline de abiertos no la muestra.
- El timeline de abiertos ordena por la fecha de apertura, el más nuevo arriba. El histórico ordena por la fecha de cierre, el más nuevo arriba. El centro muestra uno de los dos.
- Estado, fase, rol, escritorio y tool son listas. Escritorio ofrece del 1 al 9, y vacío. Tool y PM salen de la misma lista de agentes, con los nombres de arriba, y la persona puede agregar uno.
- Izquierda y derecha cambian la opción cuando el foco está en una lista. Arriba y abajo cambian de campo. En un texto, izquierda y derecha mueven el cursor. El ratón abre la misma lista.
- El primer corte usa el lenguaje visual de X: navegación fácil, mucha densidad y tipografía legible, en tema oscuro y en tema claro. Izquierda, MAYBE y los filtros. Centro, el timeline. Derecha, el hueco.
- El primer libre que se propone es el nombre libre más antiguo. Si no hay ninguno, promover incluye crear el nombre.
- Una tarea con PR tiene dos encargos, WK y RV. Una trivial tiene uno, OS. La fase dice cuál está activo. Los encargos anotados no se borran al volver a EN CARRIL ni al pasar a DONE.
- La costura es una: el tablero que la persona abre, lee y corrige. El registro no tiene otra puerta en este corte.

## Testing Decisions

- Un buen test mira el comportamiento externo del tablero: qué muestra y qué queda guardado después de una acción de la persona. No mira la estructura de los componentes ni la forma interna de las consultas.
- Se prueba ese único tablero. No hay pruebas previas en este repositorio: el corte nace de cero.
- Cada historia de arriba es un caso observable. Los mínimos que no pueden fallar son: promover una idea al libre más antiguo, editar fase y escritorio con la lista, el ciclo EN WK → EN CARRIL → EN RV → DONE, la trivial que no pasa por EN RV, y cerrar un carril al histórico sin poder editarlo.

## Out of Scope

- Llenar el hueco de la derecha con issues y pull requests de GitHub. Este corte solo lo reserva.
- Que un agente escriba su encargo, su fase o su escritorio.
- Contar los pull requests de una tarea, o partir la tarea según cuántos tenga.
- Fijar escritorios en la app. La costumbre de niri (orquestadores en el 2, WK en el 3, RV en el 4, OS en el 5) no se siembra.
- Sembrar carriles con nombre.
- Forks, TUI, Phoenix, Next completo, Angular, GitHub Pages, Notion y TickTick como casa del tablero.
- Comentarios, likes y calendario de GitHub en un vault.
- Mover ravn-trio, pj-template, rf-fleet o domina.

## Further Notes

- Las skills del PM (wayfinder, grill-with-docs, to-spec, to-tickets) corren fuera del tablero. El tablero guarda la etapa y, cuando existen, el enlace al issue.
- Este spec es el que los agentes construyen, y vive en este repositorio. El home repo del equipo es robert-flo/HR-KAKU, privado.
- La marca pública es 革 | kaku. El login de la organización es kaku-app.
