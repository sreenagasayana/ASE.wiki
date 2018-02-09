**Team member1:**

`Name: Sree Naga Sayana`

`Class ID : 33`

`TeaMail ID: ssmbg@mail.umkc.edu`

`Professor : Dr.Yung Yung Lee`


**Team member2:**

` Name: Hari Manasa Ganganagunta`

`Class ID : 5`

`TeaMail ID: hgq2v@mail.umkc.edu`

`Professor : Dr.Yung Yung Lee`

MyGithub

This Repository is created for ICP submissions and Lab Assignment submissions of Advanced Software Engineering CS-5551.

**Requirement 1:** 

****Changed the login username and password validation to my name and password:****

![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%2010.00.52%20AM.png)

We have added spinner feature
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%2012.22.57%20PM.png)

**Requirement 2:**

****Changed the Translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to display the result****

**Description:** The above task is accomplished by adding spinners to the source code(activity_translate.xml) and then passing the string values to the url (in Activitytranslate.java). Below is the url link used.

URL : 
https://translate.yandex.net/api/v1.5/tr.json/translate?"+"key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +"c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +"lang="+src+"-"+trgt+"&[format=plain]&[options=1]&[callback=set]

****Step1:****
****Created login page with my own login name and password****

![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.38.02%20AM.png)

![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.44.19%20AM.png)

****Step2:****
****Error displaying when invalid username and password are entered:****

****When no username and password was entered:****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.45.46%20AM.png)

****When no password was entered:****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.46.08%20AM.png)

****When no username was entered:****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.46.27%20AM.png)

****When invalid username and password was entered:****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.46.53%20AM.png)

****Step3:****
****Translation Activity****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.44.38%20AM.png)

****Source language:English****
****Translated Language: Telugu****
![](https://github.com/sreenagasayana/ASE/blob/master/ICP4/Documentation/Screenshots_ICP4/Screen%20Shot%202018-02-09%20at%208.45.12%20AM.png)

* Code is available in source folder

* Screenshots are available in documentation folder

**Responsibilities**

Team member1: 50% of the code

Team member2: 50% of the code

**Please find the Wiki link of Team member2:**

https://github.com/harimanasag/ASE/wiki/ICP4-Translation-Android-Application


**References:**
Source code ICP4
https://developer.android.com/guide/topics/ui/controls/spinner.html
https://www.mkyong.com/android/android-spinner-drop-down-list-example/