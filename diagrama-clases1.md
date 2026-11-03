```mermaid
classDiagram

class PacienteDTO{
    codigo
    nombreCompleto
    edad
    prioridad
}

class Nodo{
    dato
    siguiente
}

class ColaLlegada{
    encolar()
    desencolar()
}

class ListaEspera{
    insertarFinal()
    eliminarPrimero()
    buscar()
}

class PilaAtendidos{
    push()
    peek()
    historial()
}

class HospitalService{
    registrarPaciente()
    clasificarPaciente()
    atenderPaciente()
    buscarPaciente()
}

Nodo --> PacienteDTO

ColaLlegada o-- Nodo
ListaEspera o-- Nodo
PilaAtendidos o-- Nodo

HospitalService --> ColaLlegada
HospitalService --> ListaEspera
HospitalService --> PilaAtendidos
```