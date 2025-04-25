Info on Clean.WoS from bibliometrics:  
![2025-04-25_16-18-29](https://github.com/user-attachments/assets/df955c6b-5aad-45dd-949a-42ee86fe61a0)  

File Clean_WoS_Soc_1992-2024.xlsx saved here: https://disk.yandex.ru/client/disk/ANR-Lab%20General/Projects/WoS%20Russian%20Science/WoS%20Russia/Subsets/Preprocessing%20for%20Pajek/Soc_1992-2024  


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

Надо убрать нули, а также публикацию за 2025 год.  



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

![YEARS_plot_clean](https://github.com/user-attachments/assets/883ab7c5-66d5-4729-9992-3a0dfa6e0b7c)


Data types:  
```` 
     ARTICLE      ARTICLE; BOOK CHAPTER      ARTICLE; EARLY ACCESS 
                      6215                          2                          7 
ARTICLE; PROCEEDINGS PAPER 
                        31 
```` 


Language: 

![2025-04-25_16-44-05](https://github.com/user-attachments/assets/7b47127a-efb0-4cdd-9829-1812ab2b3b54)  


Productive journals:

![2025-04-25_16-46-53](https://github.com/user-attachments/assets/f9956a6e-7221-411f-9c28-da1e4fbaef09)  


Authors number in publications:  

![2025-04-25_16-46-53](https://github.com/user-attachments/assets/8c5407b3-91d5-4d91-bd3b-d42f91b269d0)

