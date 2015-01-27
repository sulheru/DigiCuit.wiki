Antes de crear un objeto _component_ deberíamos repasar las partes de este _prototype_:

    function component() {
        // Información general del componente. Necesario para la identificación posterior en el simulador
        this.info = componentInfo(name, description, group, version);

        // Lista de pines o plugs
        this.plugs = new conectorList();

        // Lista de sockets
        this.sockets = new conectorList();

        // Información de randerizado
        this.Rendering = new componentImage();

        // Información para randerizado esquemático esquematica
        this.Schema = new componentImage();

        // Función principal del componente
        this.run = function () {
        };

        // Reseteo del componente
        this.reset = function () {
        };

        // Convierte al componente en una cadena legible
        this.toString = function () {
        };
    }
[Aquí puedes ver el archivo completo](https://github.com/sulheru/DigiCuit/blob/master/V0.3/DigiCuitBeta/DigiCuitBeta/Resources/ComponentPrototype.js)

1. Bien pues para empezar deberíamos crear nuestra función JS y cargar el prototipo:

        function miComponente() {
            this.prototype = new component();
        }

2. Podemos agregar _sockets_ y _plugs_ según nuestras necesidades. Pero debería haber un mínimo de 2 conectores (2 plugs, 2 sockets o un plug y un socket) para gestionar correctamente la entrada y salida de nuestro componente:

        function miComponente() {
            this.prototype = new component();
            this.plugs = new conectorList();             // Creamos el objeto connectorList
            this.plugs.add(1, 1, 1, new DirectCurent()); // Agregamos un nuevo connector en la coordenada X:1, Y:1 y le damos el indice 1 y un nuevo objeto DC.
            this.plugs.add(1, 2, 2, new DirectCurent()); // Agregamos un nuevo connector en la coordenada X:1, Y:2 y le damos el indice 2 y un nuevo objeto DC.

        }

3. Finalmente agregamos la función _run()_ a nuestro componente y _voila_, ya tenemos nuestro componente básico.

        function miComponente() {
            this.prototype = new component();
            this.plugs = new conectorList();
            this.plugs.add(1, 1, 1, new DirectCurent());
            this.plugs.add(1, 2, 2, new DirectCurent());
            this.run = function () {
                // esta función por ejemplo intercambia el objeto DirectCurrent() de los dos plugs que hemos creado.
                var dc=this.plugs[0].DC;
                this.plugs[0].DC=this.plugs[1].DC;
                this.plugs[1].DC=dc;
            }
        }