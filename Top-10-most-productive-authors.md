Selecting file `WAr.net` with works and authors (hits)
(https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Sociology%20-%20Reduced/WAr.net)  

Getting rid of multiple lines in Pajek:
`Create new network – Transform - Remove - Multiple Lines - Single line`   


Saving file as WArn.net here:


Checking most productive authors:
`Network – Create Vector – Centrality – Degree – Input – 10`

````
Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      8642                     48.0000   TROTSUK_I
         2      7023                     34.0000   KRAVCHEN_S
         3      6345                     33.0000   TOSHCHEN_Z
         4      7841                     32.0000   PUZANOVA_Z
         5      6523                     30.0000   ZBOROVSK_G
         6      6287                     27.0000   LAPIN_N
         7      6507                     26.0000   IVANOV_V
         8      7320                     24.0000   TIKHONOV_N
         9      6777                     24.0000   GORSHKOV_M
        10      7291                     22.0000   NARBUT_N
````


Shrinking authors:
Transposing network WArn.net: `Network - 2-Mode Network - Transpose 2-Mode` 
Checking info on WArn.net:   

```` 
Info on 2-Mode Network 7. Transpose of N6 [2-Mode] (11405)
==============================================================================
2-Mode Network.
Number of vertices (n): 11405
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  9256              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5131, Cols=6274
Density [2-Mode] = 0.00028753
Average Degree = 1.62314774
````
Saving file as AWrn.net here:  

Creating empty cluster: `Cluster - Create empty Cluster`  

Finding problematic authors:





