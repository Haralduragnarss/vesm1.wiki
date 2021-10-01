# Mótorar

## 5.1 Mótórar og hreyfingar

### 1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
       Hinn hefðbundni DC mótor snýst þegar að hann fær DC straum. DC mótorarnir snúast frjálst og eru ekki í raun og veru ekki gerðir 
       fyrir neitt heldur eru mjög fjölbreytnir.       
       þeir eru sérstaklega hentugir í róbótagerð. Þessi mótor er sílandra í formi og úr málmi.
       
       Stýrismótórinn er í raun og veru DC mótor sem inniheldur stjórnborð. Stjórnborðið krefst merki frá örstýringu(microcontroller).
       Mótorinn hefur takmarkaða snúnings getu og er góður fyrir nákvæma hluti. Þessi mótor er kassalegur og úr plasti.

### 2. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst án kóða?
       
       Það er gert með því að snúa pólunum við þar sem að mótorinn fær straum.

## 5.2 Servo mótor
### Sweep - mótor settur upp á brauðbretti:
    https://www.youtube.com/watch?v=NBzzQiKwvSg
### Knob - mótor settur upp á brauðbretti:
    https://www.youtube.com/watch?v=94-2e96qHKQ

## 5.3 Rafþéttar

### 1. Hver er munurinn á rafhlöðu og rafþétti?

       Rafþéttir er hlutur sem að geymir rafmagn og dreifir því svo út á þá staði sem að spenna fellur. Rafhlaða er í raun og veru mjög   
       svipað og þéttirinn nema að rafhlaðan hefur öðruvísi eiginleika:
       
       Rafhlaðan býr til rafmagn en þéttirinn geymir hana.
       Rafhlaðan getur búið til og geymt mun meiri orku og lengur en þéttirinn.
       Þéttirinn getur losað/dreift úr orkunni í meira magni og fljótar en rafhlaðan.

### 2. Hver er munurinn á nonpolarized (NPD) og polarized (PD) þéttum?
       
       Eins og spurningin gefur til kynna geta þéttar verið non-polarized eða polarized. Polarized þéttir hefur jákvæða skautið tengt í 
       rafmagnið en neikvæða tengt í jörðina. Non-polarized þéttar geta verið tengdir á annann hvorn háttinn. Ceramic disc og mylar 
       filmaðir þéttar eru non-polarized en electrolytic þéttir er polarized.
      
       Tákn þeirra í skýringarmyndum er einnig öðruvísi:
![](https://github.com/Haralduragnarss/vesm1/blob/main/download%20(1).png)
       
### 3. Afhverju er heppilegt að nota rafþéttir með mótor?
      
       Svo að mótorinn fá nógu mikla orku til að taka af stað og til að koma í veg fyrir hljóðtruflanir sem gætu myndast. 
## 5.4 
### Stepper mótor
    Hér er myndskeið af stepper mótorinum mínum sem ég setti upp með Arduino í vinnslu:
    https://studio.youtube.com/video/YwqxYsO2eQI/edit
    
## 5.5 

### 1. Hvað er átt við með free current?
         
       Free current er sá straumur sem að mótorinn þarf til að ganga þegar hann er ekki undir neinu stressi.

### 2. Hvað er átt við með stall current?

       Stall current er sá straumur sem að mótorinn dregur þegar að hann hefur verið stoppaður af þeim hlut sem hann er að reyna að 
       knýja.

## 5.6
### Upplýsingar um mótorinn:
### Á hvaða spennusviði vinnur hann?
Svar: 3v - 12v
### Hver er hámarkssnúningshraði RPM (m.v. 6V)?
Svar: 11.500 RPM
### Hver er lausagangs straumur (free run current) við 6V?
Svar: 70mA
### Hver er hámarksstraumur (stall current) við 6V?
Svar: 800mA
### Hver er þvermál öxuls?
Svar: 2mm

## 5.7

### Hugtakið snúningsvægi(torque)

    Snúningsvægi betur þekkt sem torque er aflið sem að myndast þegar að hlutur snýst í hringi. Torque er mjög vel þekkt í bílaheiminum    
    sem mælieining yfir tog bílsins. Snúningsvægi er í raun og veru línulegur kraftur á brún hrings. 

    Torque er fundið út með eftifarandi jöfnu:
    kraftur * lengd = Snúningsvægi 

## 5.8

## Reikningsdæmi: Armur er 0,5m og neðan á honum er 0,1kg lóð, hvaða snúningsvægi verkar á hann?
  
   Hér fáum við að vita lengdina(0,5) og aflið(0,1) sem er akkúrat það sem að við þurfum.
   Snúningsvægi(T) = kraftur * lengd   

   Byrjum á að finna aflið(Force):  Force = Þyngd * Hraði  -  F = 0.1kg * 9.8/s2
   F = 0.98N
   Þannig að snúningsvægi: 0.98 * 0.5 = 0.49Nm
   T = 0.49Nm

## 5.9 
## Talíukerfi
### Hversu þungu lyftir þetta talíukerfi:
![](https://github.com/Haralduragnarss/vesm1/blob/main/pulley.jpg)
    
Jafnan fyrir þetta dæmi er: afl(5kg) * 4(því böndin eru 4) = 20kg
Talían getur lyft 20kg

## 5.10 
Compound Gear Reduction = Reduction 1 x Reduction 2 = (60 / 12) x (60 / 12) = (5) x (5) = 25
### Hvert er snúningsvægi út ef snúningsvægi mótors er 1Nm?
    Snúningvægið finnst með að taka snúningsvægi(torque) mótors og margfalda það með compound gear reduction(25)
    Compound gear reduction = Reduction 1 x Reduction 2 = (60 / 12) x (60 / 12) = (5) x (5) = 25
    Snúningsvægi mótors = 1Nm
    1Nm * 25 = 25Nm
    Þannig að snúningsvægi út er 25Nm.
     
    
### Hver er snúningshraði út ef snúningshraði mótors er 1000 RPM?
    Snúningshraðinn finnst með að finna gear reduction sem að er (60 / 12) x (60 / 12) = (5) x (5) = 25
    Svo er 1000RPM / 25 = 40
    Snúningshraðinn út er 40RPM

## 5.11 Línurit

![](https://github.com/Haralduragnarss/vesm1/blob/main/7.7.2%20Torque%20vs.%20Current%20Draw.png)
### Línurit útskýrt:
    Þetta línurit sýnir okkur hversu mikinn straum mótorinn þarf þegar hann er að vinna/toga. Því erfiðari sem að vinnann er fyrir 
    mótorinn, því meiri straum þarf hann.