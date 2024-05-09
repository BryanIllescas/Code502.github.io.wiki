### Declaración/Definición:

| PALABRA CLAVE | CODE502                 | 
|---------------|-------------------------| 
| abstract      | [NotAbstracta]             | 
| class         | [ClaseMusical]                 |
| enum          | [EnumerarNota]              | 
| extends       | [ExtenderTempo]              |
| final         | [FinalCancion]                 | 
| implements    | [ImplementarRitmo]           |
| interface     | [Interfaz]              | 
| native        | [RitmoNativo]                |
| strictfp      | [EstrictoFP]            | 
| synchronized  | [SincronizarTempo]           |
| static  | [Album]           |
### Control de Flujo:

| PALABRA CLAVE | CODE502        | 
|---------------|----------------| 
| break         | [PausaMusica]        | 
| case          | [NotaCaso]         |
| continue      | [ContinuarMusica]    | 
| default       | [NotaDefecto]      |
| do            | [NotaDo]        | 
| else          | [NotaAlternativa]  |
| for           | [NotaPor]          | 
| if            | [NotaSi]           |
| return        | [RegresarNota]      | 
| switch        | [CambioRitmo]       |
| while         | [MientrasSuena]     |

### Modificadores de Acceso:

| PALABRA CLAVE | CODE502        | 
|---------------|----------------| 
| private       | [CancionPrivada]      | 
| protected     | [CancionProtegida]     |
| public        | [CancionPublica]      | 

### Clases y Métodos:

| PALABRA CLAVE | CODE502         | 
|---------------|-----------------|
| main          | [Introduccion]      |  
| this          | [EsteRitmo]          | 
| super         | [SuperposicionRitmo] |

### Manejo de Excepciones:

| PALABRA CLAVE | CODE502           | 
|---------------|-------------------| 
| catch         | [CapturaSonido]         | 
| finally       | [SonidoFinal]      |
| throw         | [LanzarSonido]          | 
| throws        | [LanzamientosSonidos]    |
| try           | [IntentarSonido]        |

### Tipos de Datos Primitivos:

| PALABRA CLAVE | CODE502             | 
|---------------|---------------------|
| String        | [Coro]              |  
| boolean       | [NotaBooleana]      | 
| byte          | [NotaB]             |
| char          | [NotaC]           | 
| double        | [NotaDoble]         |
| float         | [NotaFa]       | 
| int           | [NotaNum]  |
| long          | [TempoLa]       | 
| short         | [NotaCorta]     |
| void          | [NotaVacia]       |

### Constantes:

| PALABRA CLAVE | CODE502         | 
|---------------|-----------------| 
| const         | letra |

### Control de Flujo en Iteradores:

| PALABRA CLAVE | CODE502           | 
|---------------|-------------------| 
| assert        | AfirmarTema |

### Control de Flujo en Bucles:

| PALABRA CLAVE | CODE502         | 
|---------------|-----------------| 
| goto          | IrTema |

### Control de Flujo en Condicionales:

| PALABRA CLAVE | CODE502        | 
|---------------|----------------| 
| enum          | [EnumerarNota]     |

### Manejo de Memoria:

| PALABRA CLAVE | CODE502        | 
|---------------|----------------| 
| new           | [NuevoTema]    |

### Manejo de Paquetes:

| PALABRA CLAVE | CODE502           | 
|---------------|-------------------| 
| import        | [ImportarRitmo] | 
| package       | [PaqueteRitmo]    |

### operadores:

Suma | +
-- | --
Resta | -
Multiplicación | *
División | /
Asignación | =

### Otras Palabras Reservadas:

| PALABRA CLAVE | CODE502         | 
|---------------|-----------------| 
| false         | [Falso] |
| null          | [Nulo] |
| true          | [Verdadero] |


** Declaración/Definición:  **

** Como usar NotAbstracta **
```java
NotAbstracta miNota = nuevo NotAbstracta(); 
```

** Como usar ClaseMusical **
```java
ClaseMusical miInstrumento = nuevo ClaseMusical();
```

** Como usar EnumerarNota **
```java
EnumerarNota miEnum = EnumerarNota.DO;
```

** Como usar ExtenderTempo **
```java
ClaseMusical extiende ExtenderTempo {
    // Código de la clase ClaseMusical
}
```

** Como usar FinalCancion **
```java
FinalCancion NotaNum MAXIMO = 100;
```

** Como usar ImplementarRitmo **
```java
ClaseMusical implementa ImplementarRitmo {
    // Código de la clase ClaseMusical
}
```

** Como usar Interfaz **
```java
Interfaz Reproducible {
    void reproducir();
}
```

** Como usar RitmoNativo **
```java
EstrictoFP clase Calculadora {
    // Código de la clase Calculadora
}
```

** Como usar SincronizarTempo **
```java
SincronizarTempo void metodoSincronizado() {
    // Código del método sincronizado
}
```

** Control de Flujo:  **

** Como usar PausaMusica **
```java
NotaPor (NotaNum i = 0; i < 10; i++) {
    Si (i == 5) {
        PausaMusica;
    }
    ImprimeLetra(i);
} 
```

** Como usar NotaCaso **
```java
CambioRitmo (opcion) {
    NotaCaso:
        ImprimeLetra("Opción seleccionada");
        Romper;
    PorDefecto:
        NotaDefecto;
}
```

** Como usar ContinuarMusica **
```java
NotaPor (NotaNum i = 0; i < 10; i++) {
    Si (i == 5) {
        ContinuarMusica;
    }
    ImprimeLetra(i);
}
```

** Como usar NotaDefecto **
```java
CambioRitmo (opcion) {
    Caso 1:
        Imprime("Opción 1 seleccionada");
        Romper;
    PorDefecto:
        NotaDefecto;
}
```

** Como usar NotaDo **
```java
Hacer {
    ImprimeLetra(i);
} MientrasSuena (i < 5);
```

** Como usar NotaAlternativa **
```java
Si (condicion) {
    // Código si la condición es verdadera
} OtraCosa {
    NotaAlternativa;
}
```

** Como usar NotaPor **
```java
NotaPor (NotaNum i = 0; i < 5; i++) {
    ImprimeLetra(i);
}
```

** Como usar NotaSi **
```java
NotaSi (temperatura > 30) {
    NotaSi;
}
```

** Como usar RegresarNota **
```java
NotaNum sumar(NotaNum a, NotaNum b) {
    RegresarNota a + b;
}
```

** Como usar CambioRitmo **
```java
CambioRitmo (diaSemana) {
    Caso 1:
        Imprime("Lunes");
        Romper;
    Caso 2:
        Imprime("Martes");
        Romper;
    // Resto de los casos
}
```

** Como usar MientrasSuena **
```java
NotaNum i = 0;
MientrasSuena (i < 5) {
    ImprimeLetra(i);
    i++;
}
```


