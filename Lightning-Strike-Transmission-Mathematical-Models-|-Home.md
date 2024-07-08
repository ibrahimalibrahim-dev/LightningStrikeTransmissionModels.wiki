![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/3e4ca9b3-5049-446e-beff-a4b4a3b483e9)

## Introduction
Transmission line outage is an event that can lead to detrimental consequences. While the effect of outage
ranges from trivial utilities, such as local street lampposts outage, it can lead to disastrous impacts especially over a long ranges of time.

In order to minimize such calamities, data obtained from LiDAR is used to analyze the impact trees have on shielding transmission line conductors from thunder strikes [1]. In the case of thunderstorms, transmission line structures simply shield transmission line conductors by discharging lightning current to the ground [1].

Upon understanding what tree parameters yield the optimal transmission lines shielding from lightning strikes,
sensors can be implemented to report back to a smart grid based system in the case of tree parameter breach. 

For this paper, those parameters are two: tree distance to the transmission line and tree height.
Hence, the number of lightning strikes terminating on transmission line structures and conductors are formulated [1].

However, to calculate those two, five parameters obtained from LiDAR are used. Thus, this paper focuses on remodeling those five LiDAR parameters as mathematical models. This is sought after for two reasons: Availability and flexibility. 

Since data retrieval can be inconvenient, as well as infeasible due to unavailability at times, when the objective is only to validate a paper’s results, having these formulas readily available can lead to time efficiency. As for flexibility, having these models accessible, all parameters can be tweaked due to the nature of equations. This aids in virtualizing hypothetical scenarios, which would not otherwise be feasible with a rigid dataset. It follows that these models are not restricted only to LiDAR data. With that, the ideal tree parameters according to LiDAR are not calculated for two reasons.

The first relates to avoiding repetitiveness since this has been covered in [1]. The second relates to inclusivity where these models are expected to be modified to fit all scenario imagined, not just LiDAR. This is why a MATLAB live script, which contains all of these equations with their respective documentation, already exists. Each parameter mentioned in each of the five models has a UI (user interface) to be tweaked. With that stated, this paper does not claim the presented models to be perfectly accurate since models can always be improved. Once those five models are obtained, they are analyzed in terms of accuracy.

## Mathematical Models
### Overview
In order to see the relevance of those five mathematical models, the following equations are presented [1]:

$$
N_{total}^S = \sum_{i=1}^{N_H} \sum_{j=1}^{N_D} F_{HS}(H_i) \frac{F_{DS}(D_j)}{F_{DS}(D_0)} P^{HD}(H_i, D_j)
$$

$$
N_{total}^C = \sum_{i=1}^{N_H} \sum_{j=1}^{N_D} F_{HC}(H_i) \frac{F_{DC}(D_j)}{F_{DC}(D_0)} P^{HD}(H_i, D_j)
$$

where $N_{total}^S$ and $N_{total}^C$ are the total number of flashes terminating on structures and onductors, respectively, across all tree heights and tree distances to centerline in a particular dataset. Aside from $N_{total}^S$ and $N_{total}^C$, all other variables are dataset extracted. In other words, $N_{total}^S$ and $N_{total}^C$ are the only ones that have formulas. The rest of them are substituted directly from a dataset.

$𝑁_H$ and $𝑁_𝐷$ are parameters used as indexes in the dataset of interest. $𝑁_𝐻$ is the index for different tree heights while $𝑁_𝐷$ is for trees' distance to centerline. For reference, figure 1 showcases the tree distance to centerline.

$𝐹_{𝐻𝑆}(𝐻_𝑖)$ and $𝐹_{𝐻𝐶}(𝐻_i)$ are the number of flashes collected by structures and conductors, respectively, per tree height in a year’s span. As opposed to $N_{total}^S$ and $N_{total}^C$, $𝐹_{𝐻𝑆}(𝐻_𝑖)$ and $𝐹_{𝐻𝐶}(𝐻_i)$ are locked at a tree distance to centerline of 40m.

Similarly, $𝐹_{DS}(D_j)$ and $𝐹_{DC}(D_j)$ are the number of flashes collected by structures and conductors, respectively, per tree distance to centerline in the dataset. These parameters are fixed at a tree height of 25m and density of 8 trees per span, 4 trees on each side.

Lastly, $𝑃_{𝐻𝐷}(𝐻_i, 𝐷_𝑗)$ is the frequency of occurrence per each tree height and tree distance to centerline in the dataset of interest.

### $𝐹_{𝐻𝑆}(𝐻_𝑖)$ and $𝐹_{𝐻𝐶}(𝐻_i)$

These two variables are presented in figure 2. Since these parameters’ impact diminishes for all trees/span/side greater than 10, this factor is neglected [1].

In this case, only two factors remain: tree height and Flash/100km/Year. This explains why only height is
considered in this case. As a result, these two variables reduce from 3-dimensional down to 2-dimensional.

Therefore, the objective is to create two 2-dimensional mathematical models that roughly mimic the graphs for $𝐹_{𝐻𝑆}(𝐻_𝑖)$ and $𝐹_{𝐻𝐶}(𝐻_i)$ alongside the same tree height range.
The following models are presented:

$$
F_{HS}(H_i) = \frac{3.9}{(1.03)^{4(H_i - 10)}}
$$

$$
F_{HC}(H_i) = \frac{6.5}{(1.02)^{4(H_i - 10)}}
$$


By graphing these models across the same tree heights specified in figure 2 (i.e., 10m to 40m), they yield a good approximation of how many flashes are collected, as shown in figure 3.

These models moderately validate the number of flashes collected by structures and conductors, whereby the number of flashes/100km/Year peak at 3.9 (for $𝐹_{𝐻𝑆}(𝐻_i)$ ) and 6.5 (for $𝐹_{𝐻𝐶}(𝐻_𝑖)$ ) at tree heights of 10m and diminishes to 0 (for $𝐹_{𝐻𝑆}(𝐻_𝑖)$ ) and 0.5 (for $𝐹_{𝐻𝐶}(𝐻_𝑖)$ ) at a tree height of 40m, analogous to the paper.

### $𝐹_{𝐷𝑆}(𝐷_𝑖)$ and $𝐹_{𝐷𝐶}(𝐷_𝑖)$
The top graph in Figure 4 presents these variables. parameters. Similar to $𝐹_{𝐻𝑆}(𝐻_𝑖)$ and $𝐹_{𝐻𝐶}(𝐻_𝑖)$ , two mathematical models are presented to mimic the graphs for $𝐹_{𝐷𝑆}(𝐷_𝑖)$ and $𝐹_{𝐷𝐶}(𝐷_𝑖)$ alongside the same distance to centerline range:

$$
F_{DS}(D_i) = \frac{1.7}{(1.03)^{100 - D_i}} + 2.2
$$

$$
F_{DC}(D_i) = \frac{13.5}{(1.03)^{120 - D_i}} + 0.2
$$

By substituting similar distances to centerline, the number of flashes/100km/Year closely mirrors the original graph as shown in the bottom graph of Figure 4.

It should be noted that while the top graph ranges from 20 to 120 along the ‘distance to centerline’ and 0 to 9 along the ‘Flashes/100km/Year’, the bottom graph only ranges from 20m to 100m along the x-axis and 0 to 8 along the y-axis.

Although this may seem minuscule to point out, this range difference can hide the fact that at 20m and 100m, the models correspond to the paper’s $𝐹_{𝐷𝑆}(𝐷_𝑖)$ and $𝐹_{𝐷𝐶}(𝐷_𝑖)$.

### $𝑃_{𝐻𝐷}(𝐻_𝑖,𝐷_𝑗)$
The frequency of occurrence $𝑃_{𝐻𝐷}(𝐻_𝑖,𝐷_𝑗)$ is presented in the top histogram of figure 5. Unlike with other parameters, remodeling 3-dimensional histograms into mathematical models should be done with consideration since three parameters are at play. 

From the top graph in figure 5, it can be seen that $𝑃_{𝐻𝐷}(𝐻_𝑖,𝐷_𝑗)$ only peaks when both tree height and distance to centerline are at 20m, coincidentally. Although it is difficult pinpoint the number of occurrences for the peak, the frequency of occurrence is not crucially important in terms of the exact number since it is supposed to be a percentage.

Therefore, let the peak be at 100%. Therefore, the objective is to design a model that only peaks according to those specifics. The mathematical model for this parameter is obtained by multiplying two PDFs (Probability Density Function) as follows:


$$
P^{HD}(H_i, D_j) = \frac{1}{4} \cdot \frac{1}{0.1995 \sqrt{2\pi}} e^{-\frac{1}{2100}\left(\frac{H_i - 20}{0.1995}\right)^2} \cdot \frac{1}{0.1995 \sqrt{2\pi}} e^{-\frac{1}{2100}\left(\frac{D_j - 20}{0.1995}\right)^2}
$$

Although the model can be further simplified, it is left as such to be better understood and tweaked. By multiplying the two parts, one for height and the other for centerline distance across both defined ranges, this results in a 3-dimentional shape that only peaks when both inputs are 20m as shown in the bottom histogram of figure 5.

## Discussion
The purpose behind each mathematical model is to represent the desired graph alongside the desired range. As
opposed to only the start and end points of a model, the plot is expected to match the same points across that range. Otherwise, the model would be inaccurate to the original data.

Starting with $𝐹_{𝐻𝐶}(𝐻_𝑖)$ and $𝐹_{𝐻𝑆}(𝐻_𝑖)$, $𝐹_{𝐻𝐶}(𝐻_𝑖)$ appears to resemble an exponential function shown in figure 2. Aside from the minimal jitter present in that figure, the model presented in figure 3 is considered an accurate model by comparing the two plots.

However, for 𝐹𝐻𝑆(𝐻𝑖) in figure 2, the graph resembles a typical slope, except for the range between 0 and 40 where it resembles an exponential curve. Similarly, for $𝐹_{𝐷𝐶}(𝐷_𝑖)$ and $𝐹_{𝐷𝑆}(𝐷_𝑖)$ , the model for $𝐹_{𝐷𝑆}(𝐷_𝑖)$ seem to correspond extremely well to the paper’s plot in part b of figure 4. In the contrary, the model for $𝐹_{𝐷𝐶}(𝐷_𝑖)$ does not seem to correspond well to the paper’s plot. To illustrate the inaccuracy of $𝐹_{𝐷𝐶}(𝐷_𝑖)$ , while the paper’s curves intersect at roughly 47m distance to centerline, the models
intersect at 65m. 

For a dataset the size of size 120m, an intersection difference of 18m is significant. Therefore, what is desired is a model ‘skeleton’ that combines portions of an exponential and slope, to ultimately use as a foundation to add further details. This skeleton would need to gradually transition, similar to how an exponential function would, only to stay constant with a slope at a specified point. Although this can be easily accomplished with limits, this paper aims to avoid limits due to difficulty in manual implementation.

Thus, the following skeleton is produced:

$$
y(x) = \sum_{i=1}^j \frac{1}{2 \cdot \gamma} \cdot  \left(|x + \phi(i - j) - \mu| + x + \phi(i - j) - \mu\right)
$$

where:
* 𝑗 regulates the length of the exponential portion (i.e., Transitioning portion). The larger it is, the longer the function takes to settle into a constant with a slope.
* 𝛾 controls the slope of the model.
* 𝜑 determines the number of points the transition phase contains (i.e., how blocky the transitioning phase should be). For small datasets (i.e., 1 to 10 long), this variable should range 0.1 to 0.4. However, it should be noted that it should be adjusted with 𝛾 accordingly.
* 𝜇 shifts the function along the x-axis.

To explain it in simpler terms, consider the following basic
version of the model:

$$
y(x) = \frac{1}{2} \left( |x| + x \right)
$$

From observation, plotting this simplified model yields only the positive portion of the slope equation where all negative values become zero. This is what is required in this paper since tree height and distance to centerline cannot be negative values. The constant ‘2’ simply divides the equation to retrieve unit slope of one, since it is a duplicate of itself. In figure 6, the model skeleton presents a curve that can be
potentially used as a basis to add on, ultimately to improve accuracy of models for $𝐹_{𝐷𝑆}(𝐷_𝑖)$ and $𝐹_{𝐻𝑆}(𝐻_𝑖)$. As for the bumps, PDF functions additions can be added appropriately to include precise details.

## Conclusion
In order to reduce transmission line outage, LiDAR data is utilized to examine the impact trees have on shielding transmission line conductors from thunder strikes.

To calculate the number of lightning strikesterminating on transmission line structures and conductors, LiDAR data is required. Therefore, this paper focuses on mathematically model five LiDAR parameters to avoid data retrieval inconvenience while allowing variable flexibility due to the nature of equations.

Although the models are based on LiDAR data, a MATLAB live script is formulated that allows virtualizing
hypothetical scenarios, which would not otherwise be feasible with a rigid dataset. Hence, it follows that these models are not restricted only to LiDAR data since the showcased patterns generally stay similar across other environments.

Despite inaccuracies shown with the presented models, they models have potential in determining what tree
parameters yield the optimal transmission lines shielding from lightning strikes for a given data set, especially with the model skeleton discussed. 

With that, by determining the ideal tree parameters and density for a specific setting, sensors can be implemented to report back to a smart grid-based system in the case of tree parameter breach.

## Figures
<div align="center">
<img src="https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/ff1f068f-37b8-41ad-8424-792b1bd86b1a">

![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/cae1d6d6-7c8c-49c9-b314-a31f028837a4)

![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/faa219f8-b56b-492e-b131-146b0aea296f)

![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/e37bbbf5-b45a-4e13-a66c-fcb1e6592bac)

![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/a40cfab2-d14d-4409-a1e1-b91580bd0643)

![image](https://github.com/EngrIbrahimAdnan/LightningStrikeTransmissionModels/assets/123921774/c5e69d22-79bb-4f57-b912-93a3c569811c)

</div>

## References
1. H. Ahmadi, M. Armstrong and A. Tavighi, (2018). “Quantifying the Shielding Effect of Trees Against Lightning Strikes for Power Transmission Lines”, 2018 IEEE Canadian Conference on Electrical & Computer Engineering (CCECE), Quebec, QC, Canada, pp. 1-5. http://doi.org//10.1109/CCECE.2018.8447591

