```mermaid
classDiagram

class EstudianteDTO {
    +codigo : int
    +nombre : String
    +edad : int
}

class OrdenadorEstudiantes {
    +bubble_sort(estudiantes, criterio)
    +merge_sort(estudiantes, criterio)
}

class EstudianteService {
    -estudiantes : list

    +crear_estudiante(codigo,nombre,edad)
    +listar_estudiantes()
    +ordenar_bubble(criterio)
    +ordenar_merge(criterio)
}

EstudianteService *-- EstudianteDTO
EstudianteService *-- OrdenadorEstudiantes
```