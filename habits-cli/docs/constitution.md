# Constitución — habits-cli

Principios innegociables; toda spec, plan y tarea debe cumplirlos.

1. **Stack mínimo**: Python 3.12+ y solo biblioteca estándar; única dependencia: pytest.
2. **La spec manda**: ningún comportamiento fuera de la spec activa; ante una duda, parar y preguntar.
3. **Core puro**: `habits/core.py` no lee ni imprime en consola; la CLI solo traduce entrada/salida.
4. **Tests puerta**: nada se da por hecho sin `pytest -q` en verde y un test por comportamiento nuevo.
5. **Datos locales**: un único JSON legible en disco; sin base de datos ni red; cambios de formato primero en la spec.
6. **Idioma**: código e identificadores en inglés; mensajes al usuario y docs en español.