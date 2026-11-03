```mermaid
classDiagram

class CentroDTO {
    +int codigo
    +String nombre
    +String direccion
}

class RecorridoDTO {
    +CentroDTO origen
    +CentroDTO destino
    +float kilometros
}

class NodoArbol {
    +CentroDTO centro
    +NodoArbol izquierda
    +NodoArbol derecha
}

class ArbolCentros {
    -NodoArbol raiz
    +insertar(centro)
    +listar_ordenados()
}

class Grafo {
    -dict adyacencias
    +agregar_centro(centro)
    +agregar_recorrido(origen,destino,km)
    +obtener_recorridos(codigo)
}

class CentroService {
    -dict centros
    -ArbolCentros arbol
    -Grafo grafo

    +crear_centro(codigo,nombre,direccion)
    +registrar_recorrido(origen,destino,km)
    +listar_centros()
    +listar_recorridos(codigo)
}

ArbolCentros *-- NodoArbol
NodoArbol *-- CentroDTO

RecorridoDTO --> CentroDTO : origen
RecorridoDTO --> CentroDTO : destino

Grafo o-- RecorridoDTO

CentroService *-- ArbolCentros
CentroService *-- Grafo
CentroService o-- CentroDTO
```