# Aplicador interactivo de convoluciones

Aplicacion hecha con Streamlit para subir una imagen y probar kernels de
convolucion predefinidos o personalizados.

## Ejecucion

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m streamlit run conv_muestra.py
```

## Primera entrega: kernels propios

Se probaron dos kernels propios desde el modo **Predefinidos**.

### 1. Acentuacion fuerte

```text
[-1 -1 -1]
[-1  9 -1]
[-1 -1 -1]
```

**Que hace segun mis palabras:** conserva con mucho peso el valor del pixel
central y resta los vecinos. Las zonas suaves cambian poco, mientras que los
bordes y los detalles finos quedan mas marcados. Tambien puede hacer que la
imagen se vea mas nitida o exagerada si hay mucho contraste.

**Explicacion resumida recibida de una IA:** el kernel combina una identidad
centrada con un laplaciano negativo. Al multiplicar el pixel central por 9 y
restar sus ocho vecinos, realza discontinuidades locales y produce un filtro
de enfoque. La suma es 1, por lo que tiende a conservar el nivel promedio de
brillo; sin embargo, los bordes pueden superar el rango y luego quedan
recortados al normalizarse para mostrar la imagen.

### 2. Desenfoque diagonal

```text
[1 0 0 0 0]
[0 1 0 0 0]
[0 0 1 0 0]
[0 0 0 1 0]
[0 0 0 0 1]
```

Cada valor se divide entre 5 antes de aplicarlo.

**Que hace segun mis palabras:** mezcla el pixel actual con cuatro pixeles
de su diagonal de arriba izquierda a abajo derecha. Suaviza detalles a lo largo
de esa direccion y produce un efecto parecido a un desenfoque de movimiento
diagonal. La suma 1 hace que no eleve ni disminuya demasiado el brillo general.

**Explicacion resumida recibida de una IA:** es un filtro de caja direccional
de 5 x 5. Su unica respuesta ocurre en una diagonal principal y promedia cinco
pixeles separados por esa trayectoria. Atenua variaciones rapidas de
intensidad principalmente en la direccion diagonal, con menos efecto sobre
otras orientaciones.

## Segunda entrega: kernels predeterminados

Se ejecutaron las siguientes tres opciones con una imagen de prueba.

### Desenfoque

```text
[1/9 1/9 1/9]
[1/9 1/9 1/9]
[1/9 1/9 1/9]
```

**Conclusion:** suaviza la imagen al reemplazar cada pixel por el promedio
simple de su vecindad 3 x 3. Reduce ruido, pero tambien pierde detalles finos
y bordes. Su suma es 1, por lo que conserva aproximadamente el brillo
promedio.

### Sobel X

```text
[-1 0 1]
[-2 0 2]
[-1 0 1]
```

**Conclusion:** compara las intensidades de izquierda y derecha usando pesos
mayores cerca del centro. Resalta cambios verticales de separacion visual,
es decir, bordes verticales. Los bordes positivos y negativos pueden aparecer
con signos opuestos. Su suma es 0, asi que el resultado representa diferencias
de intensidad y no una copia con brillo conservado.

### Laplaciano

```text
[ 0 -1  0]
[-1  4 -1]
[ 0 -1  0]
```

**Conclusion:** compara el pixel central, multiplicado por 4, con sus cuatro
vecinos horizontales y verticales. Responde a cambios abruptos en cualquier
direccion y genera una imagen con zonas uniformes cerca de cero y bordes
destacados. La suma es 0, por lo que se trata de un detector de variaciones y
pueden aparecer valores negativos que se recortan o normalizan al visualizar.

En el Laplaciano y en Sobel X conviene observar el rango de valores antes de
convertir el resultado a una imagen de 8 bits: valores negativos y positivos
fuera de 0-255 se recortan por la implementacion actual.
