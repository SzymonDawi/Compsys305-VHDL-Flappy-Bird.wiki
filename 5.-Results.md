## Resource consumption 

The program uses about 17% of the total logic elements, majority is combinational logic. Only about 2% is sequential. The collision and reset code does the most computation, this is where most of the LEs are used. Given more time the code could be optimised. The program uses less than 1% of the total memory bits, this is where the character data for rendering ascii characters is stored. A total of 48 pins were used to connect the various I/O sources used in the project.  

![Results](https://user-images.githubusercontent.com/20148199/66972353-e23d5b80-f0f0-11e9-9336-a2bfc4f6fb8f.png)

## Time analysis
The maximum operating frequency is 25.2MHz, this is due to the vga standard. We could increase this by running the other components of a 50MHz DEO clock, however is this unnecessary as 25.2Mhz is more than enough for this application. 
