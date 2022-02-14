byte C = 67;
byte F = 70;
int K = 24576;
int indice_display = 24575;
sbyte fill = 0;

# Identificamos el código C

@67
D=A
@16
M=D
@70
D=A

void Keyboard_input ()
{
    indice_display = 24575;
    if (RAM[K]==F)
    {
        fill = -1;
        Paint();
    }
    else if (RAM[K]==C)
    {
        fill = 0;
        Paint();
    }
    else
    {
        fill = RAM[indice_display];
    }
} 

# identificamos el código f

@17
M=D
@24576
D=A 

# Añadimos el input del teclado

@18
M=D 
@24575
D=A 

void Paint ()
{
    for(int i = indice_display; i < 16384; i--)
    {
        RAM[i] = fill;
    }
}

while (true)
{
    Keyboard_input();
}

# localizamos el índice display 
@19
M=D

# Vemos el valor color 
@20
M=M

@24575
D=A 
@19
M=D
@18
A=M 
D=M 
@20 
M=-1 
@17
D=D-M
@43
D;JEQ  
@17
D=D+M 
@20 
M=0
@16
D=D-M
@43
D;JEQ 
@24575
D=M 
@20 
M=D
@20
D=M
@19
A=M 
M=D
@19
D=M 
@16384
D=D-A
@18
D;JLE
@19
M=M-1
@43
0;JMP