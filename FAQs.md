In this page, you will find the latest list of Frequently Answer Questions related to TransLink's Regional Transportation Model.

## Table of Contents  
* [Data and Inputs](#inputs)
* [Model Algorithms](#algorithms)
* [Analyzing Outputs](#outputs)

<br></br>
<!-- COMMENT: Start of Data and Inputs Section -->
<a name="inputs"/>

## Data and Inputs

<a name="inputs_1"/>

### Updating Network Links
* **Question**: We are trying to update the number of lanes on link in EMME. We changed lanes variable from 1 to 2 using the Network Editor in EMME in the master scenario `5000`, but when we ran the model, the number of lanes in the AM, MD, PM scenarios (50001, 50002, 50003) were unchanged.
* **Answer**: The lanes variables in the master scenario, which are used by the RTM to construct 3 separate scenarios in AM, MD and PM are `@lanesam`, `@lanesmd`, `@lanespm`, respectively. If you change those variables, the lanes variable will be updated in your AM, MD, PM scenarios during model run.

![network_lanes](https://raw.githubusercontent.com/TransLinkForecasting/rtmdoc/master/wiki/img/faqs/network_lanes.png)

<br></br>
<!-- COMMENT: Start of Algorithm Section -->
<a name="algorithms"/>

## Model Algorithms

### Question topic

<br></br>
<!-- COMMENT: Start of Outputs Section -->
<a name="outputs"/>

## Analyzing Outputs

### Question topic

<br></br>
<!-- COMMENT: End of Page -->
