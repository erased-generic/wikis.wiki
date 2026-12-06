## Introduction

This is mostly based on the "Neuronal Dynamics: From Single Neurons to Networks and Models of Cognition" textbook<sup><a href="#ref-1">[1]</a></sup>, unless stated otherwise.

The biological brain can be viewed as a complicated network that performs non-trivial, adaptive computations, allowing animals to thrive in their complex environments<sup><a href="#ref-2">[2]</a></sup>. This document aims to provide an accessible summary of more or less current knowledge about its organization and function on the level of individual neurons, as well as populations of neurons, parts of the brain and the brain as a whole, together with popular computational models that are used to simulate and match the underlying processes, so that the connections between different artificial neural networks and the biological principles they were inspired by can be better appreciated.

## Neurons

The central nervous system is composed of "supporter" glia cells and neurons, which perform the actual computation and are wired together into intricate patterns.

<div align="center">
  <img width=300 src="https://github.com/user-attachments/assets/846b3ca8-7166-4419-bbe9-54c7e5d98752" 
       alt="Pyramidal neurons in the cerebral cortex">
  <figcaption><div>
    Pyramidal neurons in the cerebral cortex<sup><a href="#ref-3">[3]</a></sup>
  </div></figcaption>
</div>

There is some diversity among neurons: based on their behavior we can separate them into spiking and non-spiking subtypes. Non-spiking neurons are present, for example, in the mammalian retina or in ganglia of insects and may function as intermediate relays and to amplify or reduce the incoming signal without changing its profile<sup><a href="#ref-4">[4]</a></sup>. In the remainder of the document the focus will be on the spiking neurons only.

A typical neuron can be separated into three functionally distinct parts:
- *dendrites*, which can be thought of the neuron's input device that collects electrical signals from other neurons and relays them to the soma;
- *soma*, or the cell body, which is the processing unit that generates an output signal if the input exceeds some threshold (which might change over time);
- *axon*, which is the output device that transmits this output signal to other neurons. Axons may or may not be covered in myelin - a material that insulates them and increases the speed at which signals travel along them.

<div align="center">
  <img width=500 src="https://github.com/user-attachments/assets/f6d051da-7d65-47cb-8b40-7c30901e06f1" 
       alt="The structure of a typical neuron">
  <figcaption><div>
    The structure of a typical neuron<sup><a href="#ref-5">[5]</a></sup>
  </div></figcaption>
</div>

Axons of the input neurons connect to the dendrites via *synapses*. The input neurons are called *presynaptic*, and the receiving neuron is called *postsynaptic*. Most synapses in a vertebrate brains are chemical. At a chemical synapse, the presynaptic signal causes neurotransmitter (a special molecule, for example, glutamate) to spill into the synaptic gap, or cleft, after which it binds to neurotransmitter receptors of the postsynaptic neuron. Neurons may also be coupled by direct electrical connections.

<div align=center>
  <img width=400 src="https://github.com/user-attachments/assets/7b70c17b-3ae8-4072-9dd4-37c68182f846" 
       alt="Signal transmission in a chemical synapse">
  <figcaption><div>
    Signal transmission in a chemical synapse<sup><a href="#ref-6">[6]</a></sup>
  </div></figcaption>
</div>

A single neuron in vertebrate cortex can connect to more than 10,000 postsynaptic neurons and from 1,000 to 10,000 presynaptic neurons. Cortical neurons are packed with density of over 10,000 cell bodies and several kilometers of "wires" per cubic millimeter. While dendritic branches are typically local and don't leave the neuron's neighborhood, some axons may stretch over several centimiters and reach neurons in other parts of the brain.

The actual mechanism of neuronal signal processing is a bit more nuanced. The signals consist of short electrical pulses called *action potentials* or *spikes*, which typically have an amplitude of about $100mV$ and a duration of 1-2ms. In the resting state neurons maintain a voltage between the inside and the outside of the cell across the membrane, which is called its *resting* voltage (or potential). In mammals this voltage is about $-70 mV$. *Ion pumps* continually transport ions (such as K+, Na+ or Cl-) between the extracellular fluid and the inside of the neuron, which creates a gradient in their concentration across the membrane. *Ion channels* on the other hand allow the ions to 

# References
1. <a id="ref-1"></a> Gerstner W, Kistler WM, Naud R, Paninski L. Neuronal Dynamics: From Single Neurons to Networks and Models of Cognition. Cambridge University Press; 2014.
2. <a id="ref-2"></a> Magee, J. C., & Grienberger, C. (2020). Synaptic Plasticity Forms and Functions. Annual review of neuroscience, 43, 95–117. https://doi.org/10.1146/annurev-neuro-090919-022842
3. <a id="ref-3"></a> https://richhakim.com/brain-images-data/ydy42o2i7n0h7pnctpw5kmo5x7zn6a
4. <a id="ref-4"></a> Melody V.S. Siegler. Nonspiking Interneurons and Motor Control in Insects. Advances in Insect Physiology, Academic Press, Volume 18, 1985, Pages 249-304. https://doi.org/10.1016/S0065-2806(08)60042-9.
5. <a id="ref-5"></a> https://www.britannica.com/science/neuron
6. <a id="ref-6"></a> https://www.simplypsychology.org/synapse.html

?. <a id="ref-?"></a> Mashour GA. Anesthesia and the neurobiology of consciousness. Neuron. 2024 May 15;112(10):1553-1567. doi: 10.1016/j.neuron.2024.03.002. Epub 2024 Apr 4. PMID: 38579714; PMCID: PMC11098701.