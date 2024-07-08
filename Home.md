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

## MATHEMATICAL MODELS
### Overview
In order to see the relevance of those five mathematical models, the following equations are presented [1]:

$$
N_{total}^S = \sum_{i=1}^{N_H} \sum_{j=1}^{N_D} F_{HS}(H_i) \frac{F_{DS}(D_j)}{F_{DS}(D_0)} P^{HD}(H_i, D_j)
$$

$$
N_{total}^C = \sum_{i=1}^{N_H} \sum_{j=1}^{N_D} F_{HC}(H_i) \frac{F_{DC}(D_j)}{F_{DC}(D_0)} P^{HD}(H_i, D_j)
$$

$$
F_{HS}(H_i) = \frac{3.9}{(1.03)^{4(H_i - 10)}}
$$

$$
F_{HC}(H_i) = \frac{6.5}{(1.02)^{4(H_i - 10)}}
$$

$$
F_{DS}(D_i) = \frac{1.7}{(1.03)^{100 - D_i}} + 2.2
$$

$$
F_{DC}(D_i) = \frac{13.5}{(1.03)^{120 - D_i}} + 0.2
$$

$$
P^{HD}(H_i, D_j) = \frac{1}{4} \cdot \frac{1}{0.1995 \sqrt{2\pi}} e^{-\frac{1}{2100}\left(\frac{H_i - 20}{0.1995}\right)^2} \cdot \frac{1}{0.1995 \sqrt{2\pi}} e^{-\frac{1}{2100}\left(\frac{D_j - 20}{0.1995}\right)^2}
$$

$$
y(x) = \sum_{i=1}^j \frac{1}{2 \cdot \gamma} \cdot  \left(|x + \phi(i - j) - \mu| + x + \phi(i - j) - \mu\right)
$$

$$
y(x) = \frac{1}{2} \left( |x| + x \right)
$$
