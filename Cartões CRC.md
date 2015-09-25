---

####Classe
*BusinemeUser*

#####Super Classe
*BusinemeModel, AbstractUser*

|Responsabilidades|Colaborações|
|:---|:---:|
|Conhecer seus dados|**-**|
|Conhecer se está ativo|**-**|
|Conhecer sua pontuação|**-**|
|Conhecer seu rank|**RankPosition**|

---

####Classe
*Busline*

#####Super Classe
*BusinemeModel*

|Responsabilidades|Colaborações|
|:---|:---:|
|Conhecer seus dados|**-**|
|Conhecer sua companhia|**Company**|
|Conhecer seus terminais|**Terminal**|

---

####Classe
*Post*

#####Super Classe
*BusinemeModel*

|Responsabilidades|Colaborações|
|:---|:---:|
|Conhecer seus dados|**-**|
|Conhecer sua linha de ônibus|**Busline**|
|Conhecer seu usuário|**BusinemeUser**|
|Conhecer seu sentido|**Terminal**|

---