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
==============================================================================
Info on 2-Mode Network 5. Transpose of N4 [2-Mode] (12830)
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

2-Mode Network: Rows=5726, Cols=7104
Density [2-Mode] = 0.00026504
Average Degree = 1.68059236
````

Finding problematic authors in transposed network:

```` 
292 YANITSKY_O  
561 YANITSKI_O
3955 YANITZKY_O
```` 

Creating empty cluster  

```` 
Cluster - Create empty Cluster
```` 

```` 
Cluster - View/Edit Cluster - Add new vertex (292) - Add new vertex (561) - Add new vertex (3955)
```` 

```` 
Cluster - Make partition [dimension - number of authors -- 5726]  
Partition --  Binarize partition [1-*]:
````  

Info on binarized partition:  

````
==============================================================================
11. Binarized C10 [1-*] (5726)
==============================================================================
Dimension: 5726
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5723   99.9476      5723   99.9476         1
         1         3    0.0524      5726  100.0000       292
 ----------------------------------------------------------------
       Sum      5726  100.0000
````  



````
Partition - Create Constant partition (Dimension: 7104) (Constant: 0)  
Choose partition from Cluster (binarized) - as 1st; Choose Constant - as 2nd   
Partitions - Fuse partitions
````  

````
==============================================================================
13. Fusion of C11 and C12 (12830)
==============================================================================
Dimension: 12830
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5723   44.6064      5723   44.6064 ZBOROVSK_G
         1         3    0.0234      5726   44.6298 YANITSKY_O
         2      7104   55.3702     12830  100.0000 DOKTOROV_B(2023):151
 ----------------------------------------------------------------
       Sum     12830  100.0000
````  


````
Partition - Binarize partition (1)
````  


````
==============================================================================
14. Binarized C13 [1] (12830)
==============================================================================
Dimension: 12830
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     12827   99.9766     12827   99.9766 ZBOROVSK_G
         1         3    0.0234     12830  100.0000 YANITSKY_O
 ----------------------------------------------------------------
       Sum     12830  100.0000
````  

````
Operations - Network+Partition - Shrink Network [Minimum number of lines between Clusters: 1, Cluster that will not be Shrunk: 0] 
````


The result of shrinking:  

````
==============================================================================
Info on 2-Mode Network 6. Shrinking N5 according to C14 [1,0] (12828)
==============================================================================
2-Mode Network.
Number of vertices (n): 12828
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5724, Cols=7104
Density [2-Mode] = 0.00026513
Average Degree = 1.68085438
````  

With Podvoisk  

````
132 PODVOYSK_D
3536 PODVOISK_D
````

````  
==============================================================================
Info on 2-Mode Network 7. Shrinking N6 according to C24 [1,0] (12827)
==============================================================================
2-Mode Network.
Number of vertices (n): 12827
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5723, Cols=7104
Density [2-Mode] = 0.00026517
Average Degree = 1.68098542
````  

With Radaev 

````   
3471 VALEREVI_R
10 RADAEV_V
````  

```` 
==============================================================================
Info on 2-Mode Network 8. Shrinking N7 according to C30 [1,0] (12826)
==============================================================================
2-Mode Network.
Number of vertices (n): 12826
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5722, Cols=7104
Density [2-Mode] = 0.00026522
Average Degree = 1.68111648
```` 

With Dobryako  

````
3471 SERGEEVN_D
1554 DOBRYAKO_M
````  
 
````
==============================================================================
Info on 2-Mode Network 9. Shrinking N8 according to C36 [1,0] (12825)
==============================================================================
2-Mode Network.
Number of vertices (n): 12825
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5721, Cols=7104
Density [2-Mode] = 0.00026527
Average Degree = 1.68124756
````  


Transpose network  

```` 
Network - 2-Mode Network - Transpose 2-Mode 
````   

````
==============================================================================
Info on 2-Mode Network 10. Transpose of N9 [2-Mode] (12825)
==============================================================================
2-Mode Network.
Number of vertices (n): 12825
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10781              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7104, Cols=5721
Density [2-Mode] = 0.00026527
Average Degree = 1.68124756
````  

We got 5721 authors. Network WArns.net: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

I will check and change the names of the authors manually (as Pajek can choose not the canonical one).   

````
Network - Create Partition - Vertex Labels  
````  

```` 
7105 #DOBRYAKO_M
7106 #RADAEV_V  
7107 #PODVOYSK_D  --> #PODVOISK_D
7108 #YANITSKY_O -->  #YANITSKI_O
```` 

![2025-04-24_15-40-09](https://github.com/user-attachments/assets/40b42661-25e5-4e7d-a98b-e8d09fe214fe)  


File with name partition )Name_partition_of_WArns.clu) saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

# Subnetworks WA for 1992-2002; 2003-2013; 2014-2024  


We will have to make subnetworks of WArns.net for 2010-2021. We will use partition Year.clu.
Year.clu - File contains mistakes and can't be read. I cleaned it and created YearC.clu. Saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

For 108614 of all works, we have 0 value for 1876 nodes. There are other "strange" dates, like 1005, 1196, etc.
We look at the years for hits (DC.clu = 1).
