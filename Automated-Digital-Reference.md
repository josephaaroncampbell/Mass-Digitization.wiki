**Program output examples from:** [Workflow Part 3: Automated Derivative Output](https://github.com/josephaaroncampbell/Mass-Digitization/wiki/Workflow-Part-3:-Automated-Derivative-Output)

The final step to creating the Archive Master image is adding a digital reference using a javascript. The point of the digital reference is to provide scale as well as some method of visual quality control. If for example, the digital reference appeared to have a tone curve applied or unwanted color profile effect, we would then have a point of reference to investigate the images integrity. 

The script works by loading a pre-made digital reference based on ideal L*A*B* values taken from various standard color targets. The file is loaded, re-sampled to the receiving images ppi, and then placed in an extended canvas area below the actual image content. This method ensures that the digital reference is always roughly 1 inch in relation to the digitized objects ppi as shown in the the various size of negatives below. 


### Digital Reference
![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/DigitalReference/Digital-Reference.png)      

       
       
        

 
 
**BEFORE** \________________________________________________________________________________________ **AFTER**

### 35mm
![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/DigitalReference/02.png)


### 4x5
![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/DigitalReference/01.png)


### 8x10
![](https://github.com/josephaaroncampbell/Mass-Digitization-Screenshots/blob/master/DigitalReference/03.png)