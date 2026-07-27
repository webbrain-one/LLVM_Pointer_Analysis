## 0x00 Configuración ##

¡Se requiere LLVM & Clang!

```
mkdir build && cd build
cmake ../
make
```

## 0x01 Uso ##

Entrada:

```
/path/to/llvmassignment /path/to/xxx.bc
```

Salida:

```
the callee functions at every call site.
```

## 0x02 Descripción ##

Un pase de LLVM que implementa un análisis de punteros (point-to analysis) sensible al flujo, insensible a campos y contextos mediante flujo de datos, calculando el conjunto de punteros para cada variable en cada punto distinto del programa.

**Desarrollado por 1wc & Nevv.**

**tarea3 del Tutorial Avanzado de Compiladores**
