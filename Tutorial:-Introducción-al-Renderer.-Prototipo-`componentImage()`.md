El `Rendering` es un objeto muy dinámico que en un primer momento puede asustar. Pero que no cunda el pánico, este tutorial explica sus bases y como navegar por sus múltiples objetos.

Tanto el `Rendering` como el `Schema` utilizan el prototipo `componentImage()`. Empecemos pues con la definición del prototipo:

        function componentImage() {
            // Ruta relativa o completa del archivo de imagen a usar
            this.ComponentImage = "ImageDirectory.png";

            // Desplazamiento de la esquina superior izquierda en pixels con relación a la cuadricula
            this.GraphicShifting = {"X": 8, "Y": 0};

            // Localización en la cuadricula
            this.Location = {"X": 0, "Y": 0};

            // Boolean. Define si es un cable o no
            this.isWire = false;

            // Boolean. Define si es un breadboard o no
            this.isBreadboard = false;

            // Boolean. Define si el Randerizador uasara una macro de comandos o no
            this.isDrawMacro = false;

            // Objeto Bradboard. Define el ancho y el alto del breadboard. Por unidad de ancho y alto tiene 1 pin
            this.Breadboard = {"width": 0, "height": 0};

            // Objeto Wire. Define en segundo extremo del cable y su color
            this.Wire = {"X": 0, "Y": 0, "Brush": "#FF000000"};

            // Objeto macro. Genera un gráfico con una macro de comandos.
            this.DrawMacro = new drawMacro();
        }

