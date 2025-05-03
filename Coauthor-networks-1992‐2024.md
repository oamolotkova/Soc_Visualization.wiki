
We use network: WArns_1992-2024.net from here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

# WA distributions  

````
==============================================================================
11. Input Degree of N30 (12799)
==============================================================================
Dimension: 12799
The lowest value:                         0.0000
The highest value:                       56.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      7173                     56.0000   TROTSUK_I
         2      7619                     40.0000   KRAVCHEN_S
         3      7383                     38.0000   PUZANOVA_Z
         4      7227                     37.0000   TOSHCHEN_Z
         5      7085                     33.0000   ZBOROVSK_G
         6      7084                     30.0000   #YANITSKY_O
         7      7139                     28.0000   IVANOV_V
         8      7490                     27.0000   LAPIN_N
         9      7286                     27.0000   ROMANOVS_N
        10      7226                     26.0000   TIKHONOV_N
        11      7154                     26.0000   GORSHKOV_M
        12      7558                     25.0000   NARBUT_N
        13      7319                     25.0000   LEVASHOV_V
        14      7093                     24.0000   SOKOLOV_M
        15      7082                     24.0000   #RADAEV_V
        16      7624                     23.0000   OBRAZTSO_I
        17      7565                     23.0000   GOLENKOV_Z
        18      7321                     23.0000   SOROKIN_P
        19      7158                     23.0000   KOROTAYE_A
        20      7338                     21.0000   TEMNITSK_A
--------------------------------------------------------
Sum (all values):                     10735.0000
````  


We save this vector to make a distribution of works and authors as WA_indegree_1992-2024.vec.

# Co - 1st network of co-authorship  

Non-normalized network, produced by multiplication:

````
Choose WArns_1992-2024.net
Network - 2-mode network - Transpose 
Choose Transposed as first and WArns_1992-2024.net as second
Network - Multiply networks (Result as 1-Mode network - Yes)  
````  

````
==============================================================================
32. Multiplying N31 * N30 [1-Mode] (5719)
==============================================================================
Number of vertices (n): 5719
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          13203              0
Number of lines with value#1           2610              0
----------------------------------------------------------
Total number of lines                 15813              0
----------------------------------------------------------
Number of loops                        5719              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00048348
Average Degree = 5.52998776
````  

We get the network of 5719 nodes.

````
Network - Create new network - transform - Remove - loops
Network - Create new network - transform - Arcs to Edges - Bidirected only - Min
````

Obtained network:  

````
==============================================================================
34. Bidirected Arcs to Edges (MIN) of N33 (5719)
==============================================================================
Number of vertices (n): 5719
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           4594
Number of lines with value#1              0            453
----------------------------------------------------------
Total number of lines                     0           5047
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00030862
Density2 [no loops allowed] = 0.00030867
Average Degree = 1.76499388
````

Saved as Co_1992-2024 here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024