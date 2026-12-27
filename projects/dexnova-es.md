[← Volver al perfil](../README-ES.md) · [English](dexnova.md)

<img src="../assets/dexnova.png" width="72" alt="" />

# DexNova

Aplicación Android desarrollada en Java con vistas XML. El objetivo es que el catálogo, los favoritos y la comparación de equipos sigan funcionando sin conexión.

## Cómo se resuelve una consulta

| Operación | Decisión técnica |
| --- | --- |
| Buscar por zona | Construir un índice al abrir la consulta por primera vez y reutilizarlo durante la sesión. |
| Volver a una ficha | Consultar Room antes de repetir una petición remota de encuentros. |
| Guardar un favorito | Conservar el identificador de la variante, incluso cuando varias formas comparten una especie. |
| Comparar un equipo | Agrupar las debilidades compartidas y evitar que dos variantes cuenten como especies distintas. |

## Ejemplo con datos ficticios

Si **Bruma azul** y **Bruma ámbar** son variantes de **Bruma**, se puede marcar la segunda como favorita. Al formar un equipo, agregar ambas duplicaría la especie base. La aplicación usa identificadores diferentes para resolver esas dos operaciones.

La ficha presenta la arquitectura sin publicar el catálogo, los recursos gráficos de terceros ni el APK.
