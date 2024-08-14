Selecting file `WAr.net` with works (hits) and authors:  
(https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Sociology%20-%20Reduced/WAr.net)  

Getting rid of multiple lines in Pajek:  
`Create new network – Transform - Remove - Multiple Lines - Single line`   


Saving file as WArn.net here:  
https://github.com/oamolotkova/Soc_Visualization/blob/main/WArn.net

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


## Shrinking authors:  
Transposing network WArn.net:  
`Network - 2-Mode Network - Transpose 2-Mode`   
Checking info:    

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
https://github.com/oamolotkova/Soc_Visualization/blob/main/AWrn.net

Creating empty cluster:  
`Cluster - Create empty Cluster`  

Finding problematic authors:  
````
15	-- YANITSKI_O
434	-- YANITSKY_O

2003	-- DOBRYAKO_M
1985	-- SERGEEVN_D  

422	-- RADAEV_V
1984	-- VALEREVI_R
````  

`Cluster - View/Edit Cluster - Add new vertex (15) - Add new vertex (434)`  


`Cluster - Make partition [dimension - number of authors -- 5131]  `  
`Partition --  Binarize partition [1-*]:`  

````
2. Binarized C1 [1-*] (5131)
==============================================================================
Dimension: 5131
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5129   99.9610      5129   99.9610         1
         1         2    0.0390      5131  100.0000        15
 ----------------------------------------------------------------
       Sum      5131  100.0000
````

`Create Constant partition (6274)`   
`Choose partition from Cluster - as 1st`  
`Choose Constant - as 2nd `     
`Partitions - Fuse partitions`  
`Partition - Binarize partition (1)`  
`Operations - Network+Partition - Shrink Network [Minimum number of lines between Clusters: 1, Cluster that will not be Shrunk: 0] `  
 
The result of shrinking:  
````
6. Shrinking C5 [0] (11405)
==============================================================================
Dimension: 11405
The lowest value:  0
The highest value: 0

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     11405  100.0000     11405  100.0000 ILYINSKY_I
 ----------------------------------------------------------------
       Sum     11405  100.0000
````   
In order to check the results of the first shrinking i've transposed the shrunk network (I won't use it later).  

 `Network - 2-Mode Network - Transpose 2-Mode`  

```` 
Info on 2-Mode Network 4. Transpose of N3 [2-Mode] (11405)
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

2-Mode Network: Rows=6274, Cols=5131
Density [2-Mode] = 0.00028753
Average Degree = 1.62314774
````

**It is strange, that the number of authors didn't change (5131)**

### THE PROBLEM STARTS HERE  

repeat with all authors      
`2088	-- PODVOISK_D`       
`2487	-- PODVOYSK_D`     

Creating empty cluster:  
`Cluster - Create empty Cluster`  

`Cluster - View/Edit Cluster - Add new vertex (2088) - Add new vertex (2487)`   

`Cluster - Make partition [dimension - number of authors -- 5130]  `   

 
`Partition --  Binarize partition [1-*]:    
  
````
8. Binarized C7 [1-*] (5130)
==============================================================================
Dimension: 5130
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5128   99.9610      5128   99.9610         1
         1         2    0.0390      5130  100.0000      2088
 ----------------------------------------------------------------
       Sum      5130  100.0000
````  
`Create Constant partition (6274)   `    

`Choose partition from Cluster Binarized - as 1st`  
`Choose Constant - as 2nd`  
`Partitions - Fuse partitions`  
`Partition - Binarize partition (1)`  
`Operations - Network+Partition - Shrink Network [Minimum number of lines between Clusters: 1, Cluster that will not be Shrunk: 0] `  
**!!! Network cannot be shrunk!!!**

**I don't understand why. Maybe the size of the partition is wrong?**

All in all, I transpose (`Network - 2-Mode network - Transpose 2-mode`) the network with shrunk Yanitski and save it as WArns(YANITSKI_O) here:  
https://github.com/oamolotkova/Soc_Visualization/blob/main/WArns(YANITSKI_O).net  

````
Info on 2-Mode Network 2. Transpose of N1 [2-Mode] (11405)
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

2-Mode Network: Rows=6274, Cols=5131
Density [2-Mode] = 0.00028753
Average Degree = 1.62314774
````  
So, 10 most productive authors still are the following:

```` 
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

Code with the visualization is here: https://github.com/oamolotkova/Soc_Visualization/blob/main/Top-10_authors_R.Rmd
