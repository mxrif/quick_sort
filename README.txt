merge sort = dividir (metade literal)
quick sort = particiona (reorganiza em torno do pivô)

25 57 35 |37| 12 86 92 33
i        pivo           j
i procura um valor maior que 37
j procura um valor menor que 37

25 57 35 |37| 12 86 92 33
    i                  j
ocorre troca e i+1, j-1

25 33 35 |37| 12 86 92 57
      i              j
i procura um valor maior que 37
j procura um valor menor que 37

25 33 35 |37| 12 86 92 57
           i   j

25 33 35 12 |37| 86 92 57
          j   i

i e j se cruzaram!
saiu do while i<j porque agora i>j
entra no if j>ini (posição) e i<fim

25 |33| 35 12                   37 |86| 92 57
i   P      j                    i   P      j

i procura um valor maior que 37
j procura um valor menor que 37

25 |33| 35 12                   37 |86| 92 57
     i      j                        i      j

25 12 35 33                     37 57 92 86
      ij                              ij

1ª chamada                      1ª chamada
25 |12| 35                      37 |57| 92
 i  P    j                       i  P   j

25 |12| 35                      37 |57| 92
 i   j                              ij

12 25 35                        37 57 92

Vai para 2ª chamada           Vai para 2ª chamada

35 |33|                           92 |86|
i   j                              i  j

33 35                             86 92

Termina: 12 25 33 35       Termina: 37 57 86 92

Juntando: 12 25 33 35 37 57 86 92