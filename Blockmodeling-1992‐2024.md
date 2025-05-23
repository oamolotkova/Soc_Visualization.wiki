# Network Reduction and Blockmodeling 
In this section, we would like to reduce the network to a part of the most collaborative coauthors, and make a blockmodeling procedure on it. 

## Main component of Ct' network  
We take the `Ct'.net` and look at it main component (larger than 2):  
````
Network - Create partition - Components - Weak [min 2]
````  
```` 
==============================================================================
392. Weak Components of N154 [>=2] (5678, comp.=872)
==============================================================================
Dimension: 5678
The lowest value:    0
The highest value: 872

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1827   32.1768      1827   32.1768 ##YANITSKY_O
         1       733   12.9095      2560   45.0863 #BALABANO_E
         2         4    0.0704      2564   45.1567 #BELYAEVA_L
         3         6    0.1057      2570   45.2624 #VLASOV_V
         4        12    0.2113      2582   45.4738 #KOREL_L
         5         6    0.1057      2588   45.5794 #ZHELEZNI_A
         6        15    0.2642      2603   45.8436 #ZVONOVSK_V
         7        64    1.1272      2667   46.9708 #MAZAYEV_Y
         8        17    0.2994      2684   47.2702 #BEDNIY_B
         9        12    0.2113      2696   47.4815 #AVKSENTI_V
````   
Number of components: 872      
Size of the largest component: 733 vertices (12.909%)       
````
Operations - Network + Partition - Extract - Subnetwork Induced by the Union of Selected Clusters [1]  
````  
We extract the subnetwork -- the largest component of 733 nodes:    
````
1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\ANR-Lab General\Projects\Soc Collaboration WoS\N for Daria.net (733)
==============================================================================
Number of vertices (n): 733
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            234
Number of lines with value#1              0           1267
----------------------------------------------------------
Total number of lines                     0           1501
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00558731
Density2 [no loops allowed] = 0.00559494
Average Degree = 4.09549795
````  
The `MainComp.net` network (733 nodes) is [here](https://raw.githubusercontent.com/oamolotkova/Soc_Visualization/refs/heads/main/MainComp.net).  
Line weights:    
```
Lowest value of line:               0.00952381
Highest value of line:             11.66666667

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0095]            0      0.0000            0    0.0000
 (                0.0095 ...                3.8952]         1490     99.2672         1490   99.2672
 (                3.8952 ...                7.7810]           10      0.6662         1500   99.9334
 (                7.7810 ...               11.6667]            1      0.0666         1501  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1501    100.0000
```   

## Reduction according to PS-cores  
Reduce obtained network according to **ps-cores**.      
Number of neighbors: ps-cores - the criterion is the sum of the weights.       
````
Network - Create Vector - Generalized core - Sum - All
Vector - Info - Look at the distribution of line weights - Choose how to cut  
````
The result: 
````
==============================================================================
176. All Sum Pcore of N163 (733)
==============================================================================
Dimension: 733
The lowest value:                         0.1333
The highest value:                       11.6667
--------------------------------------------------------
Sum (all values):                       836.4101

Arithmetic mean:                          1.1411
Median:                                   1.0000
Standard deviation:                       1.0570
 2.5% Quantile:                           0.1538
 5.0% Quantile:                           0.3143
95.0% Quantile:                           3.0000
97.5% Quantile:                           3.6667

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.1333]          0      0.0000           0    0.0000
 (                0.1333 ...                0.5310]        162     22.1010         162   22.1010
 (                0.5310 ...                0.9287]        153     20.8731         315   42.9741
 (                0.9287 ...                1.3264]        246     33.5607         561   76.5348
 (                1.3264 ...                1.7241]         45      6.1392         606   82.6739
 (                1.7241 ...                2.1218]         72      9.8226         678   92.4966
 (                2.1218 ...                2.5195]          8      1.0914         686   93.5880
 (                2.5195 ...                2.9172]          9      1.2278         695   94.8158
 (                2.9172 ...                3.3149]          6      0.8186         701   95.6344
 (                3.3149 ...                3.7126]         14      1.9100         715   97.5443
 (                3.7126 ...                4.1103]          4      0.5457         719   98.0900
 (                4.1103 ...                4.5081]          7      0.9550         726   99.0450
 (                4.5081 ...                4.9058]          0      0.0000         726   99.0450
 (                4.9058 ...                5.3035]          0      0.0000         726   99.0450
 (                5.3035 ...                5.7012]          2      0.2729         728   99.3179
 (                5.7012 ...                6.0989]          0      0.0000         728   99.3179
 (                6.0989 ...                6.4966]          0      0.0000         728   99.3179
 (                6.4966 ...                6.8943]          1      0.1364         729   99.4543
 (                6.8943 ...                7.2920]          0      0.0000         729   99.4543
 (                7.2920 ...                7.6897]          0      0.0000         729   99.4543
 (                7.6897 ...                8.0874]          0      0.0000         729   99.4543
 (                8.0874 ...                8.4851]          2      0.2729         731   99.7271
 (                8.4851 ...                8.8828]          0      0.0000         731   99.7271
 (                8.8828 ...                9.2805]          0      0.0000         731   99.7271
 (                9.2805 ...                9.6782]          0      0.0000         731   99.7271
 (                9.6782 ...               10.0759]          0      0.0000         731   99.7271
 (               10.0759 ...               10.4736]          0      0.0000         731   99.7271
 (               10.4736 ...               10.8713]          0      0.0000         731   99.7271
 (               10.8713 ...               11.2690]          0      0.0000         731   99.7271
 (               11.2690 ...               11.6667]          2      0.2729         733  100.0000
------------------------------------------------------------------------------------------------
  Total                                                    733    100.0000
````  
I tested different thresholds for the network (main component):     
* Anything around 0.9 - 0.9, 095, 0.99, 0.999, 0.9999 - leads to cluster 2, which has 417 nodes.    
* Anything around 1 - 1, 1.01, 1.02 - leads to cluster 2, which has 184 nodes.       

In the first case, the main component is 384 nodes and in the second case -- 151 nodes. We decided to go with the smaller one for BM (151 nodes).  
The `PS_main.net` network (151 nodes) is [here](https://raw.githubusercontent.com/oamolotkova/Soc_Visualization/refs/heads/main/PS_main.net).     

## Blockmodeling based on PS-cores  
We used 3 options:    

### No normalization of weights 
Standard `PS_main.net` network, no normalization. We used dissimilarity d5, and got 3 clusters. 
```
Cluster/Create complete cluster
Operations/Network+Cluster/Dissimilarity/d5
```
To make it clear, for the visualization the network was binarized (all line values were set to 1).     
![Pic_D5_bin](https://github.com/user-attachments/assets/60e6e291-6997-46ed-be91-d52edf8dd59f)

### Normalization of weights by Ln  
I found out from Vlado that the link weights can be transformed by logarithm (transform - line values - ln).    
```
Network/Create new network/Transform/Line values/Ln 
Cluster/Create complete cluster
Operations/Network+Cluster/Dissimilarity/d5
```
Then we used dissimilarity d5, and got 4 clusters. We reordered two of them on the matrix (so that the density of clusters decreases).      
On the picture below, some of the values (red ones) are negative.   
![Pic_D5_Ln_reordered](https://github.com/user-attachments/assets/2c46c7aa-0d07-4100-83ab-c2c5422a48cb)

We also created another matrix where the values are binarized.     
![Pic_D5_Ln_bin](https://github.com/user-attachments/assets/aff36694-9799-4710-b57d-b28834efff98)

In sense of the content, this second approach looks better. 

### Normalization of weights w'
We also got some comments from Vlado on the previous procedures, followed instructions and got the following: 
```
w' = 1 + 9*(w - wMin)/(wMax-wMin)
wMin = -4.51086 
wMax = 2.45674 
w' = 1 + 9*(w + 4.51086)/(2.45674 + 4.51086) (through Transform — Line Values — Add Constant / Divide by / Multiply by ) 
```
Now the values are in range [1, 9.9999].        
We used this transformed network weighted values for new visualize matrix based on the previous partition and permutation which we got previously.     
(!) The process of weights transformation was used for visualization only.       
![image](https://github.com/user-attachments/assets/fb9e1350-1805-4f4a-b8db-5657ba750d17)      

## Reduction by 3-rings 
This approach was proposed by Vlado: 
```
to use the triangular weights and determine the triangular components (nontrivial collaboration groups): remove links with triangular weight 0 and determine nontrivial connected components in remaining graph. An option would be also to combine the collaboration weights with triangular weights.
```
We took the network of 733 nodes (main component of `Ct'.net`) and determined the triangular components:   
```
Network/Create new network/with Ring counts/3-rings
```
These are the new line weights: 
```
16. Undirected 3-rings count of N1 (733)
==============================================================================
Lowest value of line:               0.00000000
Highest value of line:             23.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0000]          250     16.6556          250   16.6556
 (                0.0000 ...                1.0000]          354     23.5843          604   40.2398
 (                1.0000 ...                2.0000]          276     18.3877          880   58.6276
 (                2.0000 ...                3.0000]          151     10.0600         1031   68.6875
 (                3.0000 ...                4.0000]           54      3.5976         1085   72.2851
 (                4.0000 ...                5.0000]           50      3.3311         1135   75.6163
 (                5.0000 ...                6.0000]           34      2.2652         1169   77.8814
 (                6.0000 ...                7.0000]            1      0.0666         1170   77.9480
 (                7.0000 ...                8.0000]            1      0.0666         1171   78.0147
 (                8.0000 ...                9.0000]            1      0.0666         1172   78.0813
 (                9.0000 ...               10.0000]           50      3.3311         1222   81.4124
 (               10.0000 ...               11.0000]           79      5.2632         1301   86.6755
 (               11.0000 ...               12.0000]           78      5.1965         1379   91.8721
 (               12.0000 ...               13.0000]          109      7.2618         1488   99.1339
 (               13.0000 ...               14.0000]            0      0.0000         1488   99.1339
 (               14.0000 ...               15.0000]            1      0.0666         1489   99.2005
 (               15.0000 ...               16.0000]            0      0.0000         1489   99.2005
 (               16.0000 ...               17.0000]            0      0.0000         1489   99.2005
 (               17.0000 ...               18.0000]            0      0.0000         1489   99.2005
 (               18.0000 ...               19.0000]           10      0.6662         1499   99.8668
 (               19.0000 ...               20.0000]            0      0.0000         1499   99.8668
 (               20.0000 ...               21.0000]            1      0.0666         1500   99.9334
 (               21.0000 ...               22.0000]            0      0.0000         1500   99.9334
 (               22.0000 ...               23.0000]            1      0.0666         1501  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1501    100.0000
```
Then we removed links with triangular weight 0: 
```
Network - Transform - Remove - Lines with values - Lower than 1
```
In the obtained networks, the lines are in range [1, 23].      
We remove isolated nodes: 
```
Network - Create partition - Degree - All 
Operations - Network + Partition - Extract - Subnetwork induced by union of selected clusters [1-*] 
```
We get the network of `N_tw.net` 525 nodes ([here](https://raw.githubusercontent.com/oamolotkova/Soc_Visualization/refs/heads/main/N_tw.net)). 
![image](https://github.com/user-attachments/assets/24c9fe24-4f87-4537-84eb-d946fb273d46)
These are the sized of subgroups in this network: 
```
25. Canonized [Decreasing frequencies] C24 (525)
==============================================================================
Dimension: 525
The lowest value:   1
The highest value: 29

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       234   44.5714       234   44.5714 #IGITKHAN_E
         2       113   21.5238       347   66.0952 #BALABANO_E
         3        20    3.8095       367   69.9048 #VASILYEV_I
         4        19    3.6190       386   73.5238 SHARKOV_F
         5        15    2.8571       401   76.3810 TROFIMOV_I
         6        12    2.2857       413   78.6667 SHIPOVAL_L
         7        11    2.0952       424   80.7619 KOZINA_I
         8         9    1.7143       433   82.4762 FEDOROVA_A
         9         7    1.3333       440   83.8095 IVANOV_V
        10         7    1.3333       447   85.1429 #ABLAGEY_A
        11         7    1.3333       454   86.4762 TUMANOV_S
        12         6    1.1429       460   87.6190 ROMASHKI_G
        13         5    0.9524       465   88.5714 ANIKIN_V
        14         5    0.9524       470   89.5238 BELOKRYL_K
        15         5    0.9524       475   90.4762 DEZHINA_I
        16         5    0.9524       480   91.4286 #OBRIEN_D
        17         5    0.9524       485   92.3810 XUE_R
        18         4    0.7619       489   93.1429 GULINA_E
        19         4    0.7619       493   93.9048 SHKARATA_O
        20         4    0.7619       497   94.6667 VANKE_A
        21         4    0.7619       501   95.4286 #RADAEV_V
        22         3    0.5714       504   96.0000 #BARSOUKO_S
        23         3    0.5714       507   96.5714 BORISOV_V
        24         3    0.5714       510   97.1429 GAVRILIU_V
        25         3    0.5714       513   97.7143 SHELDON_K
        26         3    0.5714       516   98.2857 IVANOVA_M
        27         3    0.5714       519   98.8571 DOLGOVA_E
        28         3    0.5714       522   99.4286 BASARGIN_E
        29         3    0.5714       525  100.0000 DZUTSEV_K
 ----------------------------------------------------------------
       Sum       525  100.0000
```
If we would like to make blockmodeling, should we extract the largest groups? 

## Blockmodeling based on 3-rings     

 




