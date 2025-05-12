Info on Clean.WoS from bibliometrics:  
![2025-04-25_16-18-29](https://github.com/user-attachments/assets/df955c6b-5aad-45dd-949a-42ee86fe61a0)  

File Clean_WoS_Soc_1992-2024.xlsx saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


The difference between datasets used in previous analysis (by Daria Maltseva - 1992-2022) and updated one (by me - 1992-2024) is number of publication types. In 1992-2022 dataset ("CompleteData_Sociology.txt" ANR-Lab General\Projects\WoS Russian Science\WoS Russia\Subsets\Preprocessing for Pajek\Sociology) all publication types are used while in 1992-2024 dataset only articles are used.  

````
Soc_1992_2024 <- read_excel("C:\\Users\\olgam\\Downloads\\Clean_WoS_Soc_1992-2024_for_comparison.xlsx")
Soc_1992_2024$DT <- as.factor(Soc_1992_2024$DT)
summary(Soc_1992_2024$DT)


ARTICLE      ARTICLE; BOOK CHAPTER      ARTICLE; EARLY ACCESS ARTICLE; PROCEEDINGS PAPER 
                      7033                          2                         10                         39 
````  

```` 
CompleteData_Sociology <- read_excel("C://Users//olgam//Downloads//CompleteData_Sociology_for comparison.xlsx")
CompleteData_Sociology$DT <- as.factor(CompleteData_Sociology$DT)
summary(CompleteData_Sociology$DT)

 ARTICLE      ARTICLE; BOOK CHAPTER      ARTICLE; EARLY ACCESS ARTICLE; PROCEEDINGS PAPER 
                      6227                          2                         23                         39 
         BIOGRAPHICAL-ITEM                BOOK REVIEW  BOOK REVIEW; EARLY ACCESS                 CORRECTION 
                        39                        524                          2                          1 
                DISCUSSION         EDITORIAL MATERIAL   ITEM ABOUT AN INDIVIDUAL                     LETTER 
                        27                        413                          3                         19 
                      NOTE          PROCEEDINGS PAPER                    REPRINT                     REVIEW 
                        47                        478                          1                         70 
````  


# Visualizations  

````
df_ex <- df1
df_ex$PY <- as.factor(df1$PY)
summary(df_ex$PY)
````  

```` 
1992 1993 1994 1995 1996 1997 1998 1999 2000 2001 2002 2003 2004 2005 2006 2007 2008 2009 2010 2011 2012 
  33  127  135  153  148  157  145  181  180  169  148  165  154  122  167  157  125  184  205  220  222 
2013 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024 2025 NA's 
 237  255  304  326  337  359  370  359  365  327  268  276    1    3
```` 

We should remove NA's and publication from 2025.  



````
library(tidyr)
df_1 <- df %>% drop_na(PY)
df_1 <- subset(df_1, PY<2025)
df_2 <- df_1
df_2$PY <- as.factor(df_2$PY)
summary(df_2$PY)
````  

```` 
1992 1993 1994 1995 1996 1997 1998 1999 2000 2001 2002 2003 2004 2005 2006 2007 2008 2009 2010 2011 2012 
  33  127  135  153  148  157  145  181  180  169  148  165  154  122  167  157  125  184  205  220  222 
2013 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024 
 237  255  304  326  337  359  370  359  365  327  268  276 
```` 

![YEARS_plot_clean](https://github.com/user-attachments/assets/ed505e81-7582-4c28-87ba-92a43437505f)



Data types:  
```` 
      ARTICLE      ARTICLE; BOOK CHAPTER      ARTICLE; EARLY ACCESS ARTICLE; PROCEEDINGS PAPER 
                      7032                          2                          7                         39 
```` 


Language: 

![2025-04-25_16-44-05](https://github.com/user-attachments/assets/7b47127a-efb0-4cdd-9829-1812ab2b3b54)  


Productive journals:

![2025-04-25_16-46-53](https://github.com/user-attachments/assets/f9956a6e-7221-411f-9c28-da1e4fbaef09)  

We have 6 Russian and 132 foreign journals. Russian-foreign journal dynamics:  

![Journal_DYNAMIC_plot_VKR](https://github.com/user-attachments/assets/60d5235e-8f61-40d0-b10c-c519222f4fa5)


Percent of publications by authors' number:  
![AUTHORS_plot_clean](https://github.com/user-attachments/assets/1e02579b-0ec7-48ef-b84b-1a55e7aa24b2)

Percent of publications by authors' number (dynamic):  

![AUTHORS_DYNAMIC_plot_clean](https://github.com/user-attachments/assets/d70a50cd-87f6-4522-a88e-9434737ae40c)


Average number of authors in publications (dynamic):  

![cor_one_plot_clean](https://github.com/user-attachments/assets/861773f3-b812-44be-8ea9-80272d9c7599)




