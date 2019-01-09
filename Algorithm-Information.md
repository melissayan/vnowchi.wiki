# Variable Non-Overlapping Window
This was implemented using Nathan Lazar's scripts [to create constant expected reads per window](https://github.com/nathanlazar/Oocyte_CN/blob/master/PIPELINE_bins) and [to generate observed reads per window](https://github.com/nathanlazar/Oocyte_CN/blob/master/PIPELINE_VNOWC).
<kbd><img src="https://github.com/melissayan/vnowchi/blob/master/img/algorithm1_VNOW.png"></kbd>

# Circular Binary Segmentation (CBS)
CBS was implemented using the [DNAcopy R package](http://bioconductor.org/packages/release/bioc/html/DNAcopy.html).
<kbd><img src="https://github.com/melissayan/vnowchi/blob/master/img/algorithm2_CBS.png"></kbd>

# Hidden Markov Model (HMM)
HMM was implemented using the [HMMcopy R package](http://bioconductor.org/packages/release/bioc/html/HMMcopy.html). 
<kbd><img src="https://github.com/melissayan/vnowchi/blob/master/img/algorithm3_HMM.png"></kbd>

# CBS/HMM Intersect (CHI)
This was implemented using Kristof Torkenczy's scripts.
<kbd><img src="https://github.com/melissayan/vnowchi/blob/master/img/algorithm4_CHI.png" a></kbd>

# Classification Rules