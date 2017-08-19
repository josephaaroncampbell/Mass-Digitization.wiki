**Program output examples from:** [Workflow Part 3: Automated Derivative Output](https://github.com/josephaaroncampbell/Mass-Digitization/wiki/Workflow-Part-3:-Automated-Derivative-Output)

The automated cropping script is made to remove the negative space around the actual object digitized. This provides a clean and even border around the object. It works by locating the objects bounds then finding the bound closest to the edge of the image frame. If the distance between the image edge and closest bound is less than 1/8th of the ppi, then that value is used to create the border. This ensures all edges are the same. Otherwise, the border is 1/8th of the ppi. 

**BEFORE** \________________________________________________________________________________________ **AFTER**

![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/AutoCrop/01.png)


![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/AutoCrop/02.png)