De las nativas desarrolladas en Javascript para DigiCuit, la que se ocupa de la comunicación con la aplicación principal es el objeto `console`. Hay eventos definidos y para agregar nuevos se deben especificar en el código fuente de la nativa `console` para invocar al evento `RaiseEvent()`. 

* En el código javascript:

        function myEvent(text) {
            console.event.raise(text, "myEvent");
        } 

* En el código C#:

            public partial class Form1 : Form
            {
                Circuit _circuit;
                public Form1()
                {
                    InitializeComponent();
                    _circuit = new Circuit();
                    _circuit.RaiseEvent += new ConsoleEventHandler(RaiseEvent);
                }

                primate void RaiseEvent(object sender, ConsoleEventArgs e)
                {
                    // código de mi evento
                } 
        }