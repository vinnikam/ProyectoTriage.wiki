```mermaid
classDiagram

class PacienteDTO{
    +codigo : String
    +nombreCompleto : String
    +edad : int
    +prioridad : Prioridad
}

class Nodo{
    +dato
    +siguiente
}

class ColaLlegada{
    +encolar()
    +desencolar()
    +verPrimero()
    +listar()
    +buscar()
}

class ListaEspera{
    +insertarFinal()
    +eliminarPrimero()
    +listar()
    +buscar()
}

class ListaAltaPrioridad
class ListaPrioridadNormal

class PilaAtendidos{
    +push()
    +pop()
    +peek()
    +listarHistorial()
    +buscar()
}

class RegistroService{
    +registrarPaciente()
}

class TriageService{
    +clasificarPaciente()
}

class AtencionService{
    +atenderPaciente()
}

class ConsultaService{
    +verLlegadas()
    +verListaEspera()
    +buscarPaciente()
    +verHistorial()
}

class HospitalFacade

ColaLlegada o-- Nodo
ListaEspera o-- Nodo
PilaAtendidos o-- Nodo

Nodo --> PacienteDTO

ListaAltaPrioridad --|> ListaEspera
ListaPrioridadNormal --|> ListaEspera

RegistroService --> ColaLlegada

TriageService --> ColaLlegada
TriageService --> ListaAltaPrioridad
TriageService --> ListaPrioridadNormal

AtencionService --> ListaAltaPrioridad
AtencionService --> ListaPrioridadNormal
AtencionService --> PilaAtendidos

ConsultaService --> ColaLlegada
ConsultaService --> ListaAltaPrioridad
ConsultaService --> ListaPrioridadNormal
ConsultaService --> PilaAtendidos

HospitalFacade --> RegistroService
HospitalFacade --> TriageService
HospitalFacade --> AtencionService
HospitalFacade --> ConsultaService
```