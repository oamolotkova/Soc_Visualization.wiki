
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


We save this vector to make a distribution of works and authors as WA_indegree_1992-2024.vec here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024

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


Line values:
````
Network - Create Vector - Centrality - Line Values - Max - Input
````  


````
==============================================================================
13. Maximum of values of incoming lines in N34 (5719)
==============================================================================
Dimension: 5719
The lowest value:                         0.0000
The highest value:                       17.0000
--------------------------------------------------------
Sum (all values):                      4899.0000

Arithmetic mean:                          0.8566
Median:                                   1.0000
Standard deviation:                       0.9613
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           2.0000
97.5% Quantile:                           3.0000

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...                0.0000]       1837     32.1210        1837   32.1210
 (                0.0000 ...                1.0000]       3308     57.8423        5145   89.9633
 (                1.0000 ...                2.0000]        395      6.9068        5540   96.8701
 (                2.0000 ...                3.0000]         81      1.4163        5621   98.2864
 (                3.0000 ...                4.0000]         44      0.7694        5665   99.0558
 (                4.0000 ...                5.0000]         22      0.3847        5687   99.4405
 (                5.0000 ...                6.0000]         11      0.1923        5698   99.6328
 (                6.0000 ...                7.0000]          6      0.1049        5704   99.7377
 (                7.0000 ...                8.0000]          5      0.0874        5709   99.8251
 (                8.0000 ...                9.0000]          0      0.0000        5709   99.8251
 (                9.0000 ...               10.0000]          2      0.0350        5711   99.8601
 (               10.0000 ...               11.0000]          4      0.0699        5715   99.9301
 (               11.0000 ...               12.0000]          0      0.0000        5715   99.9301
 (               12.0000 ...               13.0000]          2      0.0350        5717   99.9650
 (               13.0000 ...               14.0000]          0      0.0000        5717   99.9650
 (               14.0000 ...               15.0000]          0      0.0000        5717   99.9650
 (               15.0000 ...               16.0000]          0      0.0000        5717   99.9650
 (               16.0000 ...               17.0000]          2      0.0350        5719  100.0000
------------------------------------------------------------------------------------------------
  Total                                                   5719    100.0000
````


Maximum is 17 publications with each other.

How many authors are collaborative? (= have co-authors?)  

````
Network - Create Partition - Degree - All
````  


```` 
==============================================================================
98. All Degree Partition of N34 (5719)
==============================================================================
Dimension: 5719
The lowest value:   0
The highest value: 33

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1837   32.1210      1837   32.1210 #YANITSKY_O
         1      1517   26.5256      3354   58.6466 GRIGORIE_E
         2      1005   17.5730      4359   76.2196 #DOBRYAKO_M
         3       604   10.5613      4963   86.7809 DOKTOROV_B
         4       305    5.3331      5268   92.1140 ANIKIN_V
         5       118    2.0633      5386   94.1773 #RADAEV_V
         6       106    1.8535      5492   96.0308 #PODVOYSK_D
         7        83    1.4513      5575   97.4821 RUSAKOVA_M
         8        26    0.4546      5601   97.9367 INGLEHAR_R
         9        34    0.5945      5635   98.5312 VASILIEV_E
        10        14    0.2448      5649   98.7760 IVANOV_V
        11        11    0.1923      5660   98.9684 GRININ_L
        12         8    0.1399      5668   99.1082 SHMERLIN_I
        13         8    0.1399      5676   99.2481 LARINA_T
        14        21    0.3672      5697   99.6153 ROSTOVSK_T
        15         2    0.0350      5699   99.6503 SIMONOVA_O
        16         3    0.0525      5702   99.7027 DEVIATKO_I
        17         2    0.0350      5704   99.7377 TIKHONOV_A
        19         1    0.0175      5705   99.7552 IVANOV_D
        20         5    0.0874      5710   99.8426 TROTSUK_I
        21         2    0.0350      5712   99.8776 SHCHERBI_V
        22         1    0.0175      5713   99.8951 GASPARIS_A
        24         1    0.0175      5714   99.9126 PUZANOVA_Z
        25         1    0.0175      5715   99.9301 CHERNYSH_M
        26         1    0.0175      5716   99.9475 TITARENK_L
        28         2    0.0350      5718   99.9825 KOROTAYE_A
        33         1    0.0175      5719  100.0000 TOSHCHEN_Z
 ----------------------------------------------------------------
       Sum      5719  100.0000
```` 
32% of papers are single-authored. 27%, 17% and 11% have 1, 2, and 3 collaborators. Partition saved as Collaborators_1992-2024.clu here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


## Weak component  

````
Network - Create Partition - Components - Weak [2]

Number of components: 884
Size of the largest component: 717 vertices (12.537%).
````

````
Operations - Network + Partitions - Extract - Subnetwork induced by the union of selected clusters [1-*]
Partition - Canonical Partition - With Decreasing Frequences
````  

````
==============================================================================
140. Canonized [Decreasing frequencies] C139 (3882)
==============================================================================
Dimension: 3882
The lowest value:    1
The highest value: 884

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       717   18.4699       717   18.4699         1
         2        66    1.7002       783   20.1700         5
         3        35    0.9016       818   21.0716         4
         4        32    0.8243       850   21.8959       101
         5        32    0.8243       882   22.7202        35
         6        29    0.7470       911   23.4673        72
         7        23    0.5925       934   24.0598       690
         8        23    0.5925       957   24.6522       146
         9        20    0.5152       977   25.1674       123
        10        19    0.4894       996   25.6569        37

````

Saved as Weak_comp_Co_1992-2024.net here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


## Line cut  

Line cut + deleting isolates

````
[Look at the line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values - 17]
[Choose the threshold]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold - 3]
[To remove isolates]
Network - Create Partition - Centrality - Degree - All [look at partition, see cluster 0] 
````  

````
==============================================================================
102. All Degree Partition of N35 (5719)
==============================================================================
Dimension: 5719
The lowest value:  0
The highest value: 7

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5540   96.8701      5540   96.8701         3
         1       132    2.3081      5672   99.1782         1
         2        33    0.5770      5705   99.7552         5
         3         7    0.1224      5712   99.8776        93
         4         4    0.0699      5716   99.9475       303
         5         1    0.0175      5717   99.9650        62
         7         2    0.0350      5719  100.0000        78
 ----------------------------------------------------------------
       Sum      5719  100.0000
````  



````
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, i.e. don't include cluster 0] 
We get the network without isolates. 
````

Info on network without isolates:  

````
==============================================================================
36. Extracting N35 according to C102 [1-*] (179)
==============================================================================
Number of vertices (n): 179
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            127
----------------------------------------------------------
Total number of lines                     0            127
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00792734
Density2 [no loops allowed] = 0.00797188
Average Degree = 1.41899441
````
179 nodes  

````
==============================================================================
107. Canonized [Decreasing frequencies] C106 (179)
==============================================================================
Dimension: 179
The lowest value:  1
The highest value: 6

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       132   73.7430       132   73.7430 #DOBRYAKO_M
         2        33   18.4358       165   92.1788 ZBOROVSK_G
         3         7    3.9106       172   96.0894 TROTSUK_I
         4         4    2.2346       176   98.3240 PUZANOVA_Z
         5         2    1.1173       178   99.4413 KOROTAYE_A
         6         1    0.5587       179  100.0000 GASPARIS_A
 ----------------------------------------------------------------
       Sum       179  100.0000
````  


The brief picture is:

![2025-05-04_15-42-24](https://github.com/user-attachments/assets/244e81a5-de8f-4e3a-bc73-1effb9747f22)  

Saved the groups having at least 3 works written together: Co_cut_3pub.net. And partition: Canonized_part_3pub.clu here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024

# Cn - 2nd network of collaboration   

In this network, we can measure the level of collaborativenness for top-authors according to the number of works.

[Pajek's macros for analysis of bibliographic networks](https://github.com/bavla/biblio/wiki/macros)  

Recording macro:  

Open network WArns_1992-2024.net:
````
==============================================================================
Info on 2-Mode Network 37. C:\Users\olgam\Downloads\WArns_1992-2024.net [2-Mode] (12799)
==============================================================================
2-Mode Network.
Number of vertices (n): 12799
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7080, Cols=5719
Density [2-Mode] = 0.00026512
Average Degree = 1.67747480
````

````
Network/Create Vector/Centrality/Degree/Output
````  


````
==============================================================================
17. Output Degree of N37 (12799)
==============================================================================
Dimension: 12799
The lowest value:                         0.0000
The highest value:                       15.0000
--------------------------------------------------------
Sum (all values):                     10735.0000
````

````
Network/2-Mode Network/Partition into 2 Modes
````  

````
==============================================================================
108. 2-Mode partition of N37 (12799)
==============================================================================
Dimension: 12799
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      7080   55.3168      7080   55.3168 DOKTOROV_B(2023):151
         2      5719   44.6832     12799  100.0000 #DOBRYAKO_M
 ----------------------------------------------------------------
       Sum     12799  100.0000
````

````
Operations/Vector+Partition/Extract Subvector [1] = V1
````  

````
==============================================================================
27. Extracting from V26 vertices determined by C110 [1] (7080)
==============================================================================
Dimension: 7080
The lowest value:                         1.0000
The highest value:                       15.0000
--------------------------------------------------------
Sum (all values):                     10735.0000
````

````
Vector/Create Constant Vector [n1,1] = V2
````  

```` 
select V1 as Second vector  
Vectors/Max(First,Second)
````  

````
==============================================================================
29. Max of V28 and V27 (7080)
==============================================================================
Dimension: 7080
The lowest value:                         1.0000
The highest value:                       15.0000
--------------------------------------------------------
Sum (all values):                     10735.0000
````  


```` 
Vector/Transform/Invert
```` 

````
==============================================================================
30. Inverse of V29 (7080)
==============================================================================
Dimension: 7080
The lowest value:                         0.0667
The highest value:                        1.0000
--------------------------------------------------------
Sum (all values):                      5719.6773
````
 
````
Operations/Network+Vector/Vector#Network/Output = n(N)
````  


````
==============================================================================
Info on 2-Mode Network 38. Rows of N37 "multiplied" by V25 (12799)
==============================================================================
2-Mode Network.
Number of vertices (n): 12799
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           4694              0
Number of lines with value#1           6041              0
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7080, Cols=5719
Density [2-Mode] = 0.00026512
Average Degree = 1.67747480
````  

Network Norm2_WArns_1992-2024.net and macro norm2.mcr saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


````
Choose WArns_1992-2024.net as first
Network - 2-Mode Network - Transpose 2-Mode  
````

````
==============================================================================
Info on 2-Mode Network 41. Transpose of N37 [2-Mode] (12799)
==============================================================================
2-Mode Network.
Number of vertices (n): 12799
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5719, Cols=7080
Density [2-Mode] = 0.00026512
Average Degree = 1.67747480
````  

````
Choose Transposed Network WArns as 1st netw -- Normalized Network N as 2nd netw (by norm2.mcr)
Networks - Multiply Networks - Cn.net
````  

````
==============================================================================
42. Multiplying N41 * N40 [1-Mode] (5719)
==============================================================================
Number of vertices (n): 5719
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           1714              0
Number of lines with value#1          14099              0
----------------------------------------------------------
Total number of lines                 15813              0
----------------------------------------------------------
Number of loops                        5719              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00048348
Average Degree = 5.52998776
````
I didn't understand if we should delete loops to create Cn network or not so i created 2 versions (with loops and without loops).  
in [Vlado's github](https://github.com/bavla/SocNet/wiki/Coauthor#collaborativeness-index) we do not delete the loops. [In Daria's](https://github.com/Daria-Maltseva/WoS/wiki/soc_analysis#cn----2nd-network-of-collaboration) we do.  

## Total Contribution


**Total contribution (in sense of fractional approach): move the diagonal of Cn to a vector (get loops)**  

````
Network - Create Vector - Get loops
````   

```` 
==============================================================================
36. Loops from N42 (5719)
==============================================================================
Dimension: 5719
The lowest value:                         0.0667
The highest value:                       38.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       539                     38.0000   KRAVCHEN_S
         2        93                     36.5000   TROTSUK_I
         3       147                     32.2317   TOSHCHEN_Z
         4         4                     30.0000   #YANITSKY_O
         5       206                     24.1548   ROMANOVS_N
         6       410                     23.6667   LAPIN_N
         7         5                     22.1667   ZBOROVSK_G
         8       544                     22.0000   OBRAZTSO_I
         9       239                     21.9762   LEVASHOV_V
        10       146                     21.6667   TIKHONOV_N
--------------------------------------------------------
Sum (all values):                      7080.0000

````   
## Self-sufficiency  

**Self-sufficiency = total contribution / indegree (author`s N of works).**

```` 
select the WArns_1992-2024.net 
-- Network/Create Vector/Centrality/Degree/Input
-- Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
-- Operations /Vector+Partition/Extract SubVector [2]
-- File/Vector/Change Label [author's total N of works]
select the Total contribution vector as First
select the author's total N of works vector as Second
-- Vectors/Divide (First/Second)
-- File/Vector/Change Label [self-sufficiency]  
````  

````
==============================================================================
41. self-sufficiency (5719)
==============================================================================
Dimension: 5719
The lowest value:                         0.0667
The highest value:                        1.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       127                      1.0000
         2       511                      1.0000
         3      2047                      1.0000
         4      2046                      1.0000
         5      5716                      1.0000
         6      4092                      1.0000
         7       510                      1.0000
         8      2043                      1.0000
         9      4086                      1.0000
        10      2041                      1.0000
--------------------------------------------------------
Sum (all values):                      3556.5054

Arithmetic mean:                          0.6219
Median:                                   0.5000
Standard deviation:                       0.2983
 2.5% Quantile:                           0.1667
 5.0% Quantile:                           0.2000
95.0% Quantile:                           1.0000
97.5% Quantile:                           1.0000
````  

## Collaborativeness  

````
**collaborativeness** = 1 - self-sufficiency
select the Collaboration Cn network
-- Vector/Create Constant Vector [OK]     
   Constant [1.0000] vector (5719) - 1.0000   
select the self-sufficiency vector as Second
-- Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
-- File/Vector/Change Label [collaborativeness]
````  

````
==============================================================================
43. Collaborativeness (with loops) (5719)
==============================================================================
Dimension: 5719
The lowest value:                         0.0000
The highest value:                        0.9333

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1481                      0.9333   BATKHINA_A
         2      5701                      0.9333   MIJTS_E
         3      5700                      0.9333   ZAHAJ_S
         4      5699                      0.9333   PRANICEV_D
         5      5698                      0.9333   RUTENFRA_M
         6      5697                      0.9333   STATOVCI_A
         7      5696                      0.9333   UKA_F
         8      5695                      0.9333   PAPAGEOR_P
         9      5694                      0.9333   HAMZALLA_O
        10      5693                      0.9333   AKSOZ-EF_I
--------------------------------------------------------
Sum (all values):                      2162.4946

Arithmetic mean:                          0.3781
Median:                                   0.5000
Standard deviation:                       0.2983
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           0.8000
97.5% Quantile:                           0.8333
````  

````
==============================================================================
45. Collaborativeness without loops (5719)
==============================================================================
Dimension: 5719
The lowest value:                         0.0000
The highest value:                        0.9333

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1481                      0.9333   BATKHINA_A
         2      5701                      0.9333   MIJTS_E
         3      5700                      0.9333   ZAHAJ_S
         4      5699                      0.9333   PRANICEV_D
         5      5698                      0.9333   RUTENFRA_M
         6      5697                      0.9333   STATOVCI_A
         7      5696                      0.9333   UKA_F
         8      5695                      0.9333   PAPAGEOR_P
         9      5694                      0.9333   HAMZALLA_O
        10      5693                      0.9333   AKSOZ-EF_I
--------------------------------------------------------
Sum (all values):                      2162.4946

Arithmetic mean:                          0.3781
Median:                                   0.5000
Standard deviation:                       0.2983
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           0.8000
97.5% Quantile:                           0.8333
````  

## Ordering  

````
**Ordering**
Order by Total contribution:
-- select the Total contribution vector
-- Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
-- Permutation/Mirror Permutation - сделали их на первых местах 1-2-3... 
-- Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
-- File/Network/Change Label: Reordered Collaboration 2 [Cn]]
-- Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора total contribution 
-- File/Vector/Change Label [Ordered self|total-contribution]
...
select the author's total N of works
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered author's total N of works]
...
select the collaborativeness vector 
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativness]
...
the result is a table of 
- ordered self contribution 
- ordered total N of works 
- ordered collaborativeness
Save them as vectors 
Save the reordered network    
Insert into Excel
````  

The table _Cn2 - ordered results.xlsx_ is saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024

# Ct' collaboration network
Strict collaboration (Newman).  

````
select/read network WArns_1992-2024.net
Network/Create Vector/Centrality/Degree/Output
Network/2-Mode Network/Partition into 2 Modes
Operations/Vector+Partition/Extract Subvector [1] = V1
Vector/Create Constant Vector [7080,1] = V2
select V1 as First vector
select V2 as Second vector
Vectors/Subtract (First-Second)
Vectors/Max(First,Second)
Vector/Transform/Invert
select network WArns_1992-2024.net
Operations/Network+Vector/Vector#Network/Output = n'(N)
````


````
==============================================================================
Info on 2-Mode Network 47. Rows of N37 "multiplied" by V54 (12799)
==============================================================================
2-Mode Network.
Number of vertices (n): 12799
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           7796              0
Number of lines with value#1           2939              0
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7080, Cols=5719
Density [2-Mode] = 0.00026512
Average Degree = 1.67747480
````    


```` 
-- Normalized netw N (macro2.mcr) - Transpose - > Transposed norm netw N - as 1st network 
-- Normalized 2-mode netw N' (macro2p.mcr) - as 2nd network    
Multiply 
````   
    

```` 
==============================================================================
50. Multiplying N49 * N47 [1-Mode] (5719)
==============================================================================
Number of vertices (n): 5719
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           1685              0
Number of lines with value#1          14128              0
----------------------------------------------------------
Total number of lines                 15813              0
----------------------------------------------------------
Number of loops                        5719              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00048348
Average Degree = 5.52998776
````  

```` 
Remove loops
Arcs -> Edges - Bidirectional only - SUM values Получаем сеть Ct'.net  
```` 

```` 
==============================================================================
52. Ct (5719)
==============================================================================
Number of vertices (n): 5719
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1133
Number of lines with value#1              0           3914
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

## Islands  

````
Network - Create Partition - Islands - Generate Networks with Islands [нужно нажать эту опцию]
Network - Create Partition - Islands - Line Weights [указать минимальный и максимальный размеры подгрупп; 5:200]
````  

170 islands, 68% don't make up any clusters.  

```` 
==============================================================================
125. Canonized [Decreasing frequencies] C123 (5719)
==============================================================================
Dimension: 5719
The lowest value:    0
The highest value: 170

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3912   68.4036      3912   68.4036 #YANITSKY_O
         1       150    2.6228      4062   71.0264 TEV_D
         2       109    1.9059      4171   72.9323 #PODVOYSK_D
         3        66    1.1540      4237   74.0864 ANISIMOV_A
         4        35    0.6120      4272   74.6984 ZBOROVSK_G
         5        32    0.5595      4304   75.2579 ZHALSANO_V
         6        32    0.5595      4336   75.8175 GIMPELSO_V
         7        30    0.5246      4366   76.3420 DENISENK_M
         8        29    0.5071      4395   76.8491 KOVALENK_S
         9        28    0.4896      4423   77.3387 USTYUZHA_V
        10        23    0.4022      4446   77.7409 SOBOTKA_T
        11        23    0.4022      4469   78.1430 IARSKAIA_E
        12        20    0.3497      4489   78.4927 ARUTYUNO_E
        13        19    0.3322      4508   78.8250 DOROFEEV_Z
        14        18    0.3147      4526   79.1397 PETROV_A
        15        17    0.2973      4543   79.4370 KUZNETSO_N
        16        17    0.2973      4560   79.7342 IVANOV_V
        17        16    0.2798      4576   80.0140 VANKE_A
        18        16    0.2798      4592   80.2938 MATVEEVA_N
        19        16    0.2798      4608   80.5735 GRIGORIE_S
        20        16    0.2798      4624   80.8533 VORONIN_G

````   

````
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [island number]    
````  

Island 1 - 150
![2025-05-06_13-58-35](https://github.com/user-attachments/assets/938d4edd-e9b5-4686-8d0e-b969fff274c7)


There seems to be a problem with Balabanova and Efendiev, i should shrink them  
![2025-05-06_13-58-57](https://github.com/user-attachments/assets/c61f8654-937f-42f6-b907-bdd7773a72db)  

Island 2 - 109
![2025-05-06_14-08-50](https://github.com/user-attachments/assets/bf4f0403-ae10-4dee-938b-a2fc8539625d)


A Totsuk-Trotsuk problem  
![2025-05-06_14-09-10](https://github.com/user-attachments/assets/4dfae641-8001-437c-a169-62b987d38000)


Island 3 - 66  
![2025-05-06_14-19-24](https://github.com/user-attachments/assets/b1c1d1ef-6a3e-490c-8d62-499d75af6c78)


Osadchaya problem  
![2025-05-06_14-19-45](https://github.com/user-attachments/assets/c58ec4e5-51be-44ea-a308-fbb8ed4dbac8)


## Weak component  

````
Network - Create partition - Components - Weak [min 2]
````  

````
Operations - Network + Partition - Extract - Subnetwork Induced by the Union of Selected Clusters [1-*]
Partition - Canonical Partition - Decreasing frequencies
````    

Number of components: 884
 Size of the largest component: 717 vertices (12.537%).

```` 
==============================================================================
137. Canonized [Decreasing frequencies] C136 (3882)
==============================================================================
Dimension: 3882
The lowest value:    1
The highest value: 884

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       717   18.4699       717   18.4699 #DOBRYAKO_M
         2        66    1.7002       783   20.1700 ANISIMOV_A
         3        35    0.9016       818   21.0716 ZBOROVSK_G
         4        32    0.8243       850   21.8959 ZHALSANO_V
         5        32    0.8243       882   22.7202 GIMPELSO_V
         6        29    0.7470       911   23.4673 KOVALENK_S
         7        23    0.5925       934   24.0598 SOBOTKA_T
         8        23    0.5925       957   24.6522 IARSKAIA_E
         9        20    0.5152       977   25.1674 ARUTYUNO_E
        10        19    0.4894       996   25.6569 DOROFEEV_Z

```` 
Saved as Weak comp Ct 1992-2024.net here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


# Ct with additional shrink of authors  

BALABANO_S, BALABANO_A, BALABANO_E seem to be different people. I didn't find BALABANO_G in "Titles".  
EFENDIEV_A (141), EFFENDIY_A (3540), EFFENDIE_A (4273) seem to be one person EFENDIEV_A  
TOTSUK_I (4590), TROTSUK_I (94) seem to be one person TROTSUK_I    
OSADCHAY_G (66), OSSADCHA_G (3847) seem to be one person OSADCHAY_G    


````
==============================================================================
Info on 2-Mode Network 74. WArns_1992-2024_new (12795)
==============================================================================
2-Mode Network.
Number of vertices (n): 12795
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=7080, Cols=5715
Density [2-Mode] = 0.00026531
Average Degree = 1.67799922
````  
Saved as WArns_1992-2024_new.net  here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

Normalized Ct new:  
````
==============================================================================
80. Ct new (5715)
==============================================================================
Number of vertices (n): 5715
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1128
Number of lines with value#1              0           3914
----------------------------------------------------------
Total number of lines                     0           5042
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00030875
Density2 [no loops allowed] = 0.00030880
Average Degree = 1.76447944
````  

Islands  
```` 
==============================================================================
165. Canonized [Decreasing frequencies] C164 (5715)
==============================================================================
Dimension: 5715
The lowest value:    0
The highest value: 170

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3912   68.4514      3912   68.4514 #YANITSKY_O
         1       148    2.5897      4060   71.0411 #EFENDIEV_A
         2       108    1.8898      4168   72.9309 #TROTSUK_I
         3        65    1.1374      4233   74.0682 #OSADCHAY_G
         4        35    0.6124      4268   74.6807 ZBOROVSK_G
         5        32    0.5599      4300   75.2406 GIMPELSO_V
         6        32    0.5599      4332   75.8005 ZHALSANO_V
         7        30    0.5249      4362   76.3255 DENISENK_M
         8        29    0.5074      4391   76.8329 KOVALENK_S
         9        28    0.4899      4419   77.3228 USTYUZHA_V
        10        23    0.4024      4442   77.7253 IARSKAIA_E
````   
Island 1:  

![2025-05-07_11-32-13](https://github.com/user-attachments/assets/c68ddd22-f55a-4e87-bd2f-1b30eda45d3e)  

Island 2:  
![2025-05-07_11-34-58](https://github.com/user-attachments/assets/40427a3a-87aa-45a3-9f3a-75995ac8a81d)

Island 3:  
![2025-05-07_11-40-51](https://github.com/user-attachments/assets/448a5c6d-dd5e-440b-ae9a-d5471ea16cf1)

Weak component  

````
==============================================================================
Weak Components
==============================================================================
 Working...
 Number of components: 884
 Size of the largest component: 714 vertices (12.493%).
 Time spent:  0:00:00
````
````
==============================================================================
171. Canonized [Decreasing frequencies] C170 (3878)
==============================================================================
Dimension: 3878
The lowest value:    1
The highest value: 884

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       714   18.4116       714   18.4116 #TROTSUK_I
         2        65    1.6761       779   20.0877 #OSADCHAY_G
         3        35    0.9025       814   20.9902 ZBOROVSK_G
         4        32    0.8252       846   21.8154 ZHALSANO_V
         5        32    0.8252       878   22.6405 GIMPELSO_V
         6        29    0.7478       907   23.3883 KOVALENK_S
         7        23    0.5931       930   23.9814 SOBOTKA_T
         8        23    0.5931       953   24.5745 IARSKAIA_E
         9        20    0.5157       973   25.0903 ARUTYUNO_E
        10        19    0.4899       992   25.5802 DOROFEEV_Z
````  

# Networks with additional shrink of authors  

I looked at the islands, productive authors, collabirativeness top and self-sufficiency top to identify authors to shrink.  

 
* 141 EFENDIEV_A, 3540 EFFENDIY_A, 4273 EFFENDIE_A   

* 4590 TOTSUK_I, 94 TROTSUK_I  

* 66 OSADCHAY_G, 3847 OSSADCHA_G 

* 5119 ALTUKHOV_S, 5554 ALTUKOV_S  

* 1958 AVKSENTE_V, 1953 AVKSENTI_V, 3501 AVKSENTY_V 

* 3446 BEDNIY_B, 3759 BEDNY_B, 3449 BEDNYI_B  

* 2140 CHERNIH_A, 2336 CHERNIKH_A, 2337 CHERNYKH_A  

* 3954 DROBIIZH_L, 281 DROBIZHE_L  

* 409 GRIGORIE_S, 3489 GRIGORYE_S  

* 3065 IGHITKHA_E, 2545 IGITGHAN_E, 4601 IGITHANY_E  

* 4258 KRUHMALE_O, 579 KRUKHMAL_O  

* 4919 MAZAEV_Y, 4899 MAZAYEV_Y  

* 2703 MTCHEDLO_M, 3429 MTSHEDLO_M  

* 4219 OMEL&#39;CHE_E, 3285 OMEL&#39;TCH_E, 884 OMELCHEN_E  

* 5329 RYAZANTC_I, 3563 RYAZANTS_I  

* 3302 SHEVCHSH_A, 620 SHEVCHUK_A  

* 91 USTYUZHA_V, 261 USTYZHAN_V  

* 4716 VASIL&#39;EV_A, 894 VASILEV_A, 4429 VASILYEV_A  

* 1753 VASILIEV_I, 1285 VASILYEV_I  

* 485 ZARUBINA_N, 3580 ZAROUBIN_N  

* 558 ZVONOVSK_V, 3185 ZVONOVSS_V

* 2002 JANITSKI_O, 2011 JANITZKI_O, 25 #YANITSKY_O  

* 966 ZHELEZNI_A, 1020 ZHELEZNY_A  

* 3840 KOREL&#39;_L, 1567 KOREL_L  

* 2463 ABLAGEY_A, 5606 ABLAZHEJ_A  

* 2557 VLASOV_V, 2932 VLASSOV_V  

* 405 BARSOUKO_S, 406 BARSUKOV_S  

* 3041 BELIAEVA_L, 611 BELYAEVA_L  

* 1675 ASCHEULO_N, 4821 ASHEULOV_N

* Additional name:  
* 2356 IGITKHAN_E, 3850 IGITKHAN_Y

* 2535 O&#39;BRIEN_D, 2531 OBRIEN_D   

We got rid of 40 mistakes and the final network contains 5679 authors.

````
==============================================================================
Info on 2-Mode Network 116. Shrinking N115 according to C349 [1,0] (12759)
==============================================================================
2-Mode Network.
Number of vertices (n): 12759
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 10735              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=5679, Cols=7080
Density [2-Mode] = 0.00026699
Average Degree = 1.68273376
````  


New net WArnsS_1992-2024.net saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  
  
## WA distributions  

```` 
==============================================================================
114. Input Degree of N117 (12759)
==============================================================================
Dimension: 12759
The lowest value:                         0.0000
The highest value:                       57.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      7110                     57.0000   #TROTSUK_I
         2      7639                     40.0000   KRAVCHEN_S
         3      7407                     38.0000   PUZANOVA_Z
         4      7253                     37.0000   TOSHCHEN_Z
         5      7115                     33.0000   ZBOROVSK_G
         6      7090                     33.0000   ##YANITSKY_O
         7      7169                     28.0000   IVANOV_V
         8      7511                     27.0000   LAPIN_N
         9      7312                     27.0000   ROMANOVS_N
        10      7252                     26.0000   TIKHONOV_N
        11      7183                     26.0000   GORSHKOV_M
        12      7578                     25.0000   NARBUT_N
        13      7345                     25.0000   LEVASHOV_V
        14      7123                     24.0000   SOKOLOV_M
        15      7113                     24.0000   #RADAEV_V
        16      7644                     23.0000   OBRAZTSO_I
        17      7585                     23.0000   GOLENKOV_Z
        18      7347                     23.0000   SOROKIN_P
        19      7186                     23.0000   KOROTAYE_A
        20      7363                     21.0000   TEMNITSK_A
--------------------------------------------------------
Sum (all values):                     10735.0000

Arithmetic mean:                          0.8414
Median:                                   0.0000
Standard deviation:                       1.9549
 2.5% Quantile:                           0.0000
 5.0% Quantile:                           0.0000
95.0% Quantile:                           3.0000
97.5% Quantile:                           5.0000
````  

We save this vector to make a distribution of works and authors as WArnsS_indegree_1992-2024.vec here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024


## Co - 1st network of co-authorship

Non-normalized network, produced by multiplication:

````
Choose WArnsS_1992-2024.net
Network - 2-mode network - Transpose 2-Mode
Choose Transposed as first and WArnsS_1992-2024.net as second
Networks - Multiply networks (Result as 1-Mode network - Yes) 
````  

```` 
==============================================================================
119. Multiplying N118 * N117 [1-Mode] (5679)
==============================================================================
Number of vertices (n): 5679
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          13121              0
Number of lines with value#1           2612              0
----------------------------------------------------------
Total number of lines                 15733              0
----------------------------------------------------------
Number of loops                        5679              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00048783
Average Degree = 5.54076422
````   

````
Network - Create new network - transform - Remove - loops
Network - Create new network - transform - Arcs to Edges - Bidirected only - Min
````  

````
==============================================================================
121. Bidirected Arcs to Edges (MIN) of N120 (5679)
==============================================================================
Number of vertices (n): 5679
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           4569
Number of lines with value#1              0            458
----------------------------------------------------------
Total number of lines                     0           5027
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00031174
Density2 [no loops allowed] = 0.00031180
Average Degree = 1.77038211
````  

Saved as CoS_1992-2024.net here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024

Line values:  
````
Network - Info - Lone values - #17
````  

````
==============================================================================
121. CoS_1992-2024 (5679)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:             17.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]         4569     90.8892         4569   90.8892
 (                1.0000 ...                2.0000]          326      6.4850         4895   97.3742
 (                2.0000 ...                3.0000]           61      1.2134         4956   98.5876
 (                3.0000 ...                4.0000]           32      0.6366         4988   99.2242
 (                4.0000 ...                5.0000]           22      0.4376         5010   99.6618
 (                5.0000 ...                6.0000]            5      0.0995         5015   99.7613
 (                6.0000 ...                7.0000]            3      0.0597         5018   99.8210
 (                7.0000 ...                8.0000]            4      0.0796         5022   99.9005
 (                8.0000 ...                9.0000]            0      0.0000         5022   99.9005
 (                9.0000 ...               10.0000]            1      0.0199         5023   99.9204
 (               10.0000 ...               11.0000]            2      0.0398         5025   99.9602
 (               11.0000 ...               12.0000]            0      0.0000         5025   99.9602
 (               12.0000 ...               13.0000]            1      0.0199         5026   99.9801
 (               13.0000 ...               14.0000]            0      0.0000         5026   99.9801
 (               14.0000 ...               15.0000]            0      0.0000         5026   99.9801
 (               15.0000 ...               16.0000]            0      0.0000         5026   99.9801
 (               16.0000 ...               17.0000]            1      0.0199         5027  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     5027    100.0000
````

Maximum is 17 publications with each other.

How many authors are collaborative? (= have co-authors?)

````
Network - Create Partition - Degree - All
````  

```` 
=============================================================================
351. All Degree Partition of N121 (5679)
==============================================================================
Dimension: 5679
The lowest value:   0
The highest value: 33

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1827   32.1712      1827   32.1712 ##YANITSKY_O
         1      1503   26.4659      3330   58.6371 GRIGORIE_E
         2       997   17.5559      4327   76.1930 #BEREZINA_E
         3       599   10.5476      4926   86.7406 #BELYAEVA_L
         4       293    5.1594      5219   91.9000 #OBRIEN_D
         5       124    2.1835      5343   94.0835 #ASCHEULO_N
         6       105    1.8489      5448   95.9324 #IGITKHAN_E
         7        83    1.4615      5531   97.3939 #OMELCHEN_E
         8        29    0.5107      5560   97.9046 #USTYUZHA_V
         9        32    0.5635      5592   98.4680 #EFENDIEV_A
        10        16    0.2817      5608   98.7498 #VASILYEV_I
        11        13    0.2289      5621   98.9787 #ZVONOVSK_V
        12         8    0.1409      5629   99.1196 SOROKIN_P
        13         8    0.1409      5637   99.2604 LARINA_T
        14        20    0.3522      5657   99.6126 #ZARUBINA_N
        15         2    0.0352      5659   99.6478 SIMONOVA_O
        16         3    0.0528      5662   99.7007 DEVIATKO_I
        17         2    0.0352      5664   99.7359 TIKHONOV_A
        18         1    0.0176      5665   99.7535 GOLENKOV_Z
        19         1    0.0176      5666   99.7711 IVANOV_D
        20         5    0.0880      5671   99.8591 #TROTSUK_I
        21         2    0.0352      5673   99.8943 GASPARIS_A
        24         1    0.0176      5674   99.9120 PUZANOVA_Z
        25         1    0.0176      5675   99.9296 CHERNYSH_M
        26         1    0.0176      5676   99.9472 TITARENK_L
        27         1    0.0176      5677   99.9648 KOROTAYE_A
        28         1    0.0176      5678   99.9824 POKROVSK_N
        33         1    0.0176      5679  100.0000 TOSHCHEN_Z
 ----------------------------------------------------------------
       Sum      5679  100.0000
````  
32% authors have no co-authors. 26%, 18% and 11% have 1, 2, and 3 collaborators. Partition saved as CollaboratorsS_1992-2024.clu here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024

### Line cut
Line cut + deleting isolates

````
[Look at the line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values - 17]
[Choose the threshold]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold - 3]
[To remove isolates]
Network - Create Partition - Degree - All [look at partition, see cluster 0] 
````  
````
==============================================================================
352. All Degree Partition of N122 (5679)
==============================================================================
Dimension: 5679
The lowest value:  0
The highest value: 7

The highest clusters values: 

      Rank    Vertex   Cluster     Id
-------------------------------------
         1       498         7     NARBUT_N
         2       106         7     KOROTAYE_A
         3        92         5     GASPARIS_A
         4        21         4     #KRUKHMAL_O
         5       327         4     PUZANOVA_Z
         6       593         4     SAVINA_N
         7       592         4     ALESHKOV_I
         8        31         3     #EFENDIEV_A
         9        30         3     #TROTSUK_I
        10      1525         3     YUDINA_T

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5493   96.7248      5493   96.7248 #ASCHEULO_N
         1       137    2.4124      5630   99.1372 #OBRIEN_D
         2        34    0.5987      5664   99.7359 #MAZAYEV_Y
         3         8    0.1409      5672   99.8767 #TROTSUK_I
         4         4    0.0704      5676   99.9472 #KRUKHMAL_O
         5         1    0.0176      5677   99.9648 GASPARIS_A
         7         2    0.0352      5679  100.0000 KOROTAYE_A
 ----------------------------------------------------------------
       Sum      5679  100.0000
````  

````
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, i.e. don't include cluster 0] 
We get the network without isolates. 
````  

Info on network without isolates:

````
==============================================================================
123. Extracting N122 according to C352 [1-*] (186)
==============================================================================
Number of vertices (n): 186
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0            132
----------------------------------------------------------
Total number of lines                     0            132
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00763094
Density2 [no loops allowed] = 0.00767219
Average Degree = 1.41935484
````  

```` 
==============================================================================
354. Canonized [Decreasing frequencies] C353 (186)
==============================================================================
Dimension: 186
The lowest value:  1
The highest value: 6

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       137   73.6559       137   73.6559 #OBRIEN_D
         2        34   18.2796       171   91.9355 #MAZAYEV_Y
         3         8    4.3011       179   96.2366 #TROTSUK_I
         4         4    2.1505       183   98.3871 #KRUKHMAL_O
         5         2    1.0753       185   99.4624 KOROTAYE_A
         6         1    0.5376       186  100.0000 GASPARIS_A
 ----------------------------------------------------------------
       Sum       186  100.0000

````   
The brief picture is:  
![2025-05-08_20-18-49](https://github.com/user-attachments/assets/bac8dfd0-8825-4316-894d-773d95ea2263)


Saved the groups having at least 3 works written together: CoS_cut_3pub.net here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024






































