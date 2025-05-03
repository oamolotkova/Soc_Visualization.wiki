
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
32% of papers are single-authored. 27%, 17% and 10% have 1, 2, and 3 collaborators. Partition saved as Collaborators_1992-2024.clu here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  

````
Network - Create components - Partition - Weak components [2]

Number of components: 884
Size of the largest component: 717 vertices (12.537%).
````

````
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1837   32.1210      1837   32.1210 #YANITSKY_O
         1       717   12.5372      2554   44.6582 #DOBRYAKO_M
         2        35    0.6120      2589   45.2702 ZBOROVSK_G
         3        66    1.1540      2655   46.4242 ANISIMOV_A
         4         2    0.0350      2657   46.4592 GRIGORIE_E
         5         3    0.0525      2660   46.5116 ROMANOV_A
         6         3    0.0525      2663   46.5641 ZADORIN_I
         7         7    0.1224      2670   46.6865 ZDRAVOMY_E
         8        13    0.2273      2683   46.9138 FEIGINA_A
         9         4    0.0699      2687   46.9837 KOLOSOVA_E
        10         4    0.0699      2691   47.0537 SOLODNIK_V
````

Saved as Weak_comp_1992-2024.clu here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


````