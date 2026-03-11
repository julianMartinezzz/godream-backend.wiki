erDiagram

    PLAN {
        uuid id PK
        string nombre
        decimal precio_estrato_bajo
        decimal precio_estrato_alto
        boolean activo
    }

    SOLICITUD {
        uuid id PK
        string nombre_completo
        string numero_cedula
        string correo
        string telefono
        enum plan_solicitado
        int estrato
        string foto_cedula_frontal
        string foto_cedula_posterior
        enum estado
        string nota_estado
        boolean aceptacion_datos
        datetime fecha_solicitud
        datetime fecha_ultimo_cambio_estado
        uuid asesor_id FK
        uuid plan_id FK
    }

    ASESOR {
        uuid id PK
        string nombre_completo
        string correo
        string telefono
        string password_hash
        enum estado
        datetime fecha_registro
    }

    ADMIN {
        uuid id PK
        string correo
        string password_hash
    }

    COMISION {
        uuid id PK
        uuid solicitud_id FK
        uuid asesor_id FK
        decimal valor
        enum estado_pago
        datetime fecha_pago
    }

    HISTORIAL_ESTADO {
        uuid id PK
        uuid solicitud_id FK
        enum estado_anterior
        enum estado_nuevo
        string nota
        datetime fecha_cambio
    }

    PUBLICIDAD {
        uuid id PK
        string imagen_url
        boolean activo
        datetime fecha_subida
    }

    SOLICITUD }o--|| PLAN : "corresponde a"
    SOLICITUD }o--o| ASESOR : "asignada a"
    COMISION }o--|| SOLICITUD : "generada por"
    COMISION }o--|| ASESOR : "pertenece a"
    HISTORIAL_ESTADO }o--|| SOLICITUD : "registra cambios de"
    ADMIN ||--o{ SOLICITUD : "gestiona"
    ADMIN ||--o{ ASESOR : "administra"
    ADMIN ||--o{ PUBLICIDAD : "gestiona"