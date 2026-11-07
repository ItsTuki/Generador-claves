# Generador de claves

Script de consola en Python que genera contraseñas aleatorias del largo que elijas, combinando letras mayúsculas, minúsculas, números y símbolos (`+-/*!&$#?=@`).

## Uso

No necesita dependencias, solo Python 3.

```bash
python "claves lol.py"
```

El programa pregunta la longitud y muestra la clave:

```
Longitud clave: 12
La clave generada es: aK9#x-Pq2=Rm
```

## Nota

Usa el módulo `random`, que sirve para practicar pero no es criptográficamente seguro. Para contraseñas reales conviene usar el módulo `secrets` (`secrets.choice` en lugar de `random.choice`).
