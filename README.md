# Guía Javañol: soluciones de las prácticas

Código de las tres prácticas del libro [*Guía Javañol*](https://ramonarnau.com/libros/guia-javaniol), de Ramón Arnau:

| Carpeta | Práctica |
|---|---|
| [`eadp-01-interprete`](eadp-01-interprete) | 1. Intérprete de comandos |
| [`eadp-02-hundirlaflota`](eadp-02-hundirlaflota) | 2. Hundir la flota |
| [`eadp-03-hotelrural`](eadp-03-hotelrural) | 3. Reserva hotelera: servidor, cliente y clases comunes |

El README de cada carpeta trae el enunciado. Intenta resolver la práctica antes de mirar la solución.

## Cómo se ejecuta

Hacen falta un JDK 12 o posterior y Maven. Las soluciones se escribieron para Java 12 y no usan lo que ha llegado al
lenguaje después; compilan y pasan sus pruebas con Java 21:

```bash
git clone https://github.com/ramonchu/guia-javanol.git
cd guia-javanol
mvn test
```

La práctica 3 necesita además un servidor MySQL para arrancar: su README dice dónde se configura.

## Licencia

Apache 2.0 (ver [`LICENSE`](LICENSE)). El texto del libro no forma parte de este repositorio.
