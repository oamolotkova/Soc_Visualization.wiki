# Network Reduction and Blockmodeling 
In this section, we would like to reduce the network to a part of the most collaborative coauthors, and make a blockmodeling procedure on it. 

## Main component of Ct' network  
We take the Ct' net and look at it main component (larger than 2):  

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
Size of the largest component: 733 vertices (12.909%       
````
Operations - Network + Partition - Extract - Subnetwork Induced by the Union of Selected Clusters [1]  
````  
We extract the subnetwork -- the largest component of 733 nodes:    
````
==============================================================================
162. Extracting N154 according to C389 [1] (733)
==============================================================================
Number of vertices (n): 733
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            233
Number of lines with value#1              0           1268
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
The `MainComp.net` network (733 nodes) is here.     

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
The `PS_main.net` network (151 nodes) is here.     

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

## Blockmodeling based on 3-rings     

 




