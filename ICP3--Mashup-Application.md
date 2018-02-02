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

 ****To Create own necessary keys (Edamam and IBM Watson text to speech API’s) to complete assignment:****

****Edamam Recipe's URL****:
Created a key for accessing the nutrition details of any food item using Edamam recipe's service.

Key: 831adc4c7b56fa5e1d472aa4d8a68f80
ID : 2253b471

Created a key for converting text to speech using IBM Watson service.

UserName: ee3f194c-eb5e-4daf-bfed-bef4ac390c47
Password: TS5t3IbHyE0T

***Edamam Recipe's URL****
https://api.edamam.com/api/nutrition-data?app_id=2253b471&app_key=831adc4c7b56fa5e1d472aa4d8a68f80&ingr=%E2%80%9D1%20large%20apple%E2%80%9D


****Watson Text to Speech URL****:
https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=ee3f194c-eb5e-4daf-bfed-bef4ac390c47&password=TS5t3IbHyE0T&text=SearchedKeyword

 ****Requirement 2: To make an application using Edamam url to display following info:Calories and Total Weight:****



 ****To use Watson Text to speech api using the created Watson Text to speech URL to speak out the searched keyword:****

* Code is available in source folder
* Screenshots are available in documentation folder

Display of the User Interface of the weather web application:
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/GUI.png)

**When Valid data is entered into the fields:**
**Case1:** State :MO;
            City  :Kansas City
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/SuccessCase1.png)

**Case2:** State :IL;
            City  :Chicago
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/SuccessCase2.png)

**When Invalid data is entered into the fields:**
**Case1:** State :Null;
            City  :Kansas City
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/Error_State.png)

**Case2:** State : MO;
            City  : Empty
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/Error_City.png)

**Case3:** State : MO;
            City  : Kansas(Typo)
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/Error_Details.png)

**Case4:** State : Null;
            City  : Null
![](https://github.com/sreenagasayana/ASE/blob/master/ICP2/Documentation/Error_None.png)


**Responsibilities**
Team member1: 50% of the code
Team member2: 50% of the code

**Please find the Wiki link of Team member2:**
https://github.com/harimanasag/ASE/wiki/ICP2-Weather-Report

**References:**
http://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/q/state code/cityname.json
https://www.csi.cuny.edu/sites/default/files/pdf/administration/ops/2letterstabbrev.pdf
https://jsfiddle.net/meghanagabhushan/t0fn3a6h/


