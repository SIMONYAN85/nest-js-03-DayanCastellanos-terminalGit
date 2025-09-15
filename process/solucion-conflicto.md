Simulación conflicto

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.001.png)

\# Resolución de Conflicto

Se detectó que la rama `main` no existía.  

Se creó manualmente con `git checkout -b main`.  

La rama `conflicto` fue eliminada tras confirmar que no contenía commits relevantes.  











Conflicto intencional - Ramas

Git intento fusionar combinar los cambios de la rama conflicto dentro de main, pero encontró diferencias en la misma línea, por eso toca resolver manualmente.

Para hacer el conflicto hice cambios en user.controller.js en main

También hice cambios en ese mismo archivo en la rama conflicto

Cuando hice git merge conflicto, Git detecto que ambas ramas modificaron la misma parte del archivo

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.002.png)


![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.003.png)Ahora para solucionar tengo que editar el archivo / quitar esas marcas 











Así se eliminaron las marcas y se combino

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.004.png)

En consola , Se verifica con git status 

Se evidencia que queda bien por que dice  working tree clean  que traduce tu árbol esta limpio, es decir No hay conflicto.

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.005.png)

Pantallazos- terminal

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.006.png)

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.007.png)

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.008.png)

![](Aspose.Words.2b289126-2490-4d56-bfb5-062fef5c35d8.009.png)

