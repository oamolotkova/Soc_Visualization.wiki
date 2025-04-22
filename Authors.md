# WA

````
==============================================================================
Info on 2-Mode Network 1. C:\Users\olgam\Downloads\WA.net [2-Mode] (173204)
==============================================================================
2-Mode Network.
Number of vertices (n): 173204
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                120934              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                704              0
----------------------------------------------------------

2-Mode Network: Rows=116553, Cols=56651
Density [2-Mode] = 0.00001832
Average Degree = 1.39643426
````


# WAr  

**The number of authors in hits:**  

````
Open WA.net and check Info (Rows=116553, Cols=56651) in order to make constant partition with the 2nd number  

Partition - Create Constant Partition (dimension = 56651) (constant = 1)
Open DC.clu as 1st partition; Constant partition as 2nd partition
Partitions - Fuse partitions
Operations - Network + Partition - Extract - Subnetwork induced by union of selected clusters (1-*)
Network - 2-mode networks - Partition into 2 modes
Partition - Binarise partition (1)
Network - Create Partition - Degree - Input
Input Degree Partition of N2 (63755) as 1st partition; Binarized C5 [1] (63755) as 2nd partition
Partitions - Max
Operations - Network + Partition - Extract - Subnetwork induced by union of selected clusters (1-*)
Save as WAr
````

````
==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C8 [1-*] (12830)
==============================================================================
2-Mode Network.
Number of vertices (n): 12830
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 11485              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                704              0
----------------------------------------------------------

2-Mode Network: Rows=7104, Cols=5726
Density [2-Mode] = 0.00028234
Average Degree = 1.79033515
````
We have 5726 authors before shrinking  

**Top-20 of the most productive authors:**  


````
1. Input Degree of N3 (12830)
==============================================================================
Dimension: 12830
The lowest value:                         0.0000
The highest value:                       62.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      7194                     62.0000   TROTSUK_I
         2      7643                     51.0000   KRAVCHEN_S
         3      7249                     49.0000   TOSHCHEN_Z
         4      7406                     39.0000   PUZANOVA_Z
         5      7105                     37.0000   ZBOROVSK_G
         6      7175                     35.0000   GORSHKOV_M
         7      7248                     34.0000   TIKHONOV_N
         8      7308                     33.0000   ROMANOVS_N
         9      7582                     32.0000   NARBUT_N
        10      7513                     32.0000   LAPIN_N
        11      7179                     32.0000   KOROTAYE_A
        12      7343                     31.0000   SOROKIN_P
        13      7114                     29.0000   SOKOLOV_M
        14      7160                     28.0000   IVANOV_V
        15      7360                     26.0000   TEMNITSK_A
        16      7341                     26.0000   LEVASHOV_V
        17      7648                     25.0000   OBRAZTSO_I
        18      7112                     25.0000   RADAEV_V
        19      7396                     24.0000   YANITSKY_O
        20      7589                     23.0000   GOLENKOV_Z
--------------------------------------------------------
Sum (all values):                     11485.0000

Arithmetic mean:                          0.8952
Median:                                   0.0000
Standard deviation:                       2.1817
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           3.0000
97.5% Quantile:                           6.0000
````


Saved to disk as WAR.net: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

# WArn

First, we should remove multiple lines. We should remove multiple lines just to SINGLE LINES (saved as WArn.net).  

````
Network - Create New Network - Transform - Remove - Multiple Lines - Single Line  
````

````
==============================================================================
Info on 2-Mode Network 4. Simplification (Single Line) of N3 (12830)
==============================================================================
2-Mode Network.
Number of vertices (n): 12830
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7104, Cols=5726
Density [2-Mode] = 0.00026504
Average Degree = 1.68059236
````  

Saved as WArn.net: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


# WArns

```` 
Network - 2-Mode Network - Transpose 2-Mode 
```` 


```` 
8489 YANITSKY_O
7665 YANITSKI_O
```` 

In transposed 

```` 
292 YANITSKY_O  
561 YANITSKI_O
3955 YANITZKY_O
```` 

Creating empty cluster  

```` 
Cluster - View/Edit Cluster - Add new vertex (8489) - Add new vertex (7665)
```` 

