En octubre de 2014, **FTDI** decidió publicar un actualización del driver para Windows de los modelos **FT232** que identificaba las copias de fabricantes no autorizados, y borraba el UID del USB para que no se reconocieran automáticamente. Así, aparentemente dejaban de funcionar ('brick' en inglés).

Este hecho causó gran revuelo porque la medida afectaba directamente a los usuarios, que podían haber comprado los productos creyendo que eran originales, ya que resulta muy difícil hacer un seguimiento de toda la cadena de producción. La comunidad se puso manos a la obra. Por un lado, solicitando explicaciones y correcciones a la empresa. Por otro, *marcan* identificó cómo FTDI diferenciaba los originales de las copias. Y por último, se identificaron las versiones que no causaban problemas y se publicaron soluciones para 'resucitar' las placas muertas. En los siguientes enlaces hay más información sobre el incidente y las soluciones:

* http://hackaday.com/2014/10/24/ftdi-screws-up-backs-down/
* https://www.youtube.com/watch?v=SPdSKT6KdF8
* https://www.youtube.com/watch?v=eU66as4Bbds
* https://www.youtube.com/watch?v=RZH_qGautqM
* https://www.youtube.com/watch?v=t6LDm2BH_kk
* https://news.ycombinator.com/item?id=9408881

Un año después, en febrero de 2016, se volvió a identificar una medida por parte de FTDI en los drivers para Windows: se muestra un mensaje al identificar copias y, **se transfiere información aleatoria** que no está documentada. Más información en:

* https://hackaday.com/2016/02/01/ftdi-drivers-break-fake-chips-again/
* https://hackaday.com/2016/02/08/adafruit-interviews-the-ceo-of-ftdi/

---

Desde 2015, en Windows 8 y 10, el driver de **Prolific** para los modelos **PL2303** tambíen detecta copias. En lugar de borrar el UID, muestra un triángulo amarillo en el administrador de dispositivos y no funciona, tal como informa el fabricante en la página de descarga: http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41. Esta medida afecta a las copias, y también a las versiones antiguas del chip, obligando indirectamente a los usuarios a adquirir la última versión del producto.

La solución, más sencilla que en el caso de FTDI, es instalar una versión anterior del driver, cuando el fabricante no había incluido la detección de copias:

* http://www.ifamilysoftware.com/news37.html
* http://answers.microsoft.com/en-us/windows/forum/windows_10-hardware/prolific-usb-to-serial-comm-port-windows-10/0a4f8e48-7135-4434-9d10-349c9ce87fcf?auth=1