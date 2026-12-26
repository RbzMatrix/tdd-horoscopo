# tdd-horoscopo

Horóscopo diario de entretenimiento, redactado con inteligencia artificial.
Una tarea automática actualiza `horoscopo.txt` cada mañana (hora de Chile).

## Formato de `horoscopo.txt`

```
FECHA|AAAA-MM-DD
signo|amor|trabajo y dinero|bienestar|número|color
```

`signo` va de 1 (Aries) a 12 (Piscis), una línea por signo. Los textos no llevan el carácter `|`.

## Dirección que lee la web

https://raw.githubusercontent.com/RbzMatrix/tdd-horoscopo/main/horoscopo.txt
