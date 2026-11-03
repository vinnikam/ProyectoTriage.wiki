classDiagram

class PacienteDTO{
    codigo
    nombre
    edad
    diagnostico
}

class Nodo{
    dato
    siguiente
}

class ListaEnlazada{
    insertarInicio()
    insertarFinal()
    buscar()
    eliminar()
}

class ColaPacientes{
    agregar()
    atender()
    siguiente()
}

class PilaHistorial{
    registrar()
    ultimo()
    historial()
}

class PacienteService

ListaEnlazada *-- Nodo
ColaPacientes *-- Nodo*PilaHistorial *-- Nodo

Nodo*--> PacienteDTO

PacienteService -*> ListaEn*azada
PacienteService --> ColaPaci*ntes
PacienteService --> PilaHisto*ial