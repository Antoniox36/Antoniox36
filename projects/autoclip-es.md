[← Volver al perfil](../README-ES.md) · [English](autoclip.md)

<img src="../assets/autoclip.png" width="72" alt="" />

# AutoClip Studio 1.4


[**Ver código**](https://github.com/Antoniox36/AutoClip-Studio) · [Pruebas](https://github.com/Antoniox36/AutoClip-Studio/tree/main/tests) · [Dependencias](https://github.com/Antoniox36/AutoClip-Studio/blob/main/THIRD_PARTY.md)
Editor local para Windows que reúne reproducción, subtítulos, doblaje y montaje en una ventana.

![Editor con vista previa vertical y pistas de audio](../assets/editor.png)

## De una grabación a diez clips

Para dividir una grabación de diez minutos en diez partes de un minuto, el editor permite definir la duración de cada parte y preparar un lote. Antes de exportar, se puede corregir una frase, ajustar el encuadre y revisar la mezcla de voz y ambiente.

## Decisiones técnicas

- **Interfaz** · Python y PySide6 separan la biblioteca, la reproducción y la línea de tiempo multipista.
- **Idiomas** · Los controles distinguen el idioma original y el de salida para trabajar entre español e inglés en ambos sentidos.
- **Exportación** · FFmpeg compone las pistas. Los subtítulos pueden quedar integrados en el vídeo o guardarse como SRT.

Para ejecutar el editor se necesita un paquete privado de dependencias.
