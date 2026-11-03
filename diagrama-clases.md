@startuml

class PacienteDTO {
    -codigo : String
    -nombre : String
    -edad : int
    -diagnostico : String
}

class Nodo {
    -dato
    -siguiente
}

class ListaEnlazada {
    +insertarInicio()
    +insertarFinal()
    +buscar()
    +eliminar()
}

class ColaPacientes {
    +agregar()
    +atender()
    +siguiente()
}

class PilaHistorial {
    +registrar()
    +ultimo()
    +historial()
}

class PacienteService {
    -lista
    -cola
    -historial

    +crearPaciente()
    +agendarPaciente()
    +atenderPaciente()
}

ListaEnlazada *-- Nodo
ColaPacientes *-- Nodo
PilaHistorial *-- Nodo

Nodo --> PacienteDTO

PacienteService --> ListaEnlazada
PacienteService --> ColaPacientes
PacienteService --> PilaHistorial

@enduml