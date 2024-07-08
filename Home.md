## $Introduction$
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

## $Mathematical Models$
### $Overview$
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

## $Discussion$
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

## $Conclusion$
In order to reduce transmission line outage, LiDAR data is utilized to examine the impact trees have on shielding transmission line conductors from thunder strikes.

To calculate the number of lightning strikesterminating on transmission line structures and conductors, LiDAR data is required. Therefore, this paper focuses on mathematically model five LiDAR parameters to avoid data retrieval inconvenience while allowing variable flexibility due to the nature of equations.

Although the models are based on LiDAR data, a MATLAB live script is formulated that allows virtualizing
hypothetical scenarios, which would not otherwise be feasible with a rigid dataset. Hence, it follows that these models are not restricted only to LiDAR data since the showcased patterns generally stay similar across other environments.

Despite inaccuracies shown with the presented models, they models have potential in determining what tree
parameters yield the optimal transmission lines shielding from lightning strikes for a given data set, especially with the model skeleton discussed. 

With that, by determining the ideal tree parameters and density for a specific setting, sensors can be implemented to report back to a smart grid-based system in the case of tree parameter breach.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/ibrah/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=Edit-Time-Data
href="file:///C:/Users/ibrah/AppData/Local/Temp/msohtmlclip1/01/clip_editdata.mso">
<!--[if !mso]>
<style>
v\:* {behavior:url(#default#VML);}
o\:* {behavior:url(#default#VML);}
w\:* {behavior:url(#default#VML);}
.shape {behavior:url(#default#VML);}
</style>
<![endif]--><!--[if gte mso 9]><xml>
 <o:OfficeDocumentSettings>
  <o:AllowPNG/>
 </o:OfficeDocumentSettings>
</xml><![endif]-->
<link rel=themeData
href="file:///C:/Users/ibrah/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/ibrah/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
<!--[if gte mso 9]><xml>
 <w:WordDocument>
  <w:View>Normal</w:View>
  <w:Zoom>0</w:Zoom>
  <w:TrackMoves>false</w:TrackMoves>
  <w:TrackFormatting/>
  <w:PunctuationKerning/>
  <w:ValidateAgainstSchemas/>
  <w:SaveIfXMLInvalid>false</w:SaveIfXMLInvalid>
  <w:IgnoreMixedContent>false</w:IgnoreMixedContent>
  <w:AlwaysShowPlaceholderText>false</w:AlwaysShowPlaceholderText>
  <w:DoNotPromoteQF/>
  <w:LidThemeOther>EN-US</w:LidThemeOther>
  <w:LidThemeAsian>X-NONE</w:LidThemeAsian>
  <w:LidThemeComplexScript>AR-SA</w:LidThemeComplexScript>
  <w:Compatibility>
   <w:BreakWrappedTables/>
   <w:SnapToGridInCell/>
   <w:WrapTextWithPunct/>
   <w:UseAsianBreakRules/>
   <w:DontGrowAutofit/>
   <w:SplitPgBreakAndParaMark/>
   <w:EnableOpenTypeKerning/>
   <w:DontFlipMirrorIndents/>
   <w:OverrideTableStyleHps/>
   <w:UseFELayout/>
  </w:Compatibility>
  <m:mathPr>
   <m:mathFont m:val="Cambria Math"/>
   <m:brkBin m:val="before"/>
   <m:brkBinSub m:val="&#45;-"/>
   <m:smallFrac m:val="off"/>
   <m:dispDef/>
   <m:lMargin m:val="0"/>
   <m:rMargin m:val="0"/>
   <m:defJc m:val="centerGroup"/>
   <m:wrapIndent m:val="1440"/>
   <m:intLim m:val="subSup"/>
   <m:naryLim m:val="undOvr"/>
  </m:mathPr></w:WordDocument>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <w:LatentStyles DefLockedState="false" DefUnhideWhenUsed="false"
  DefSemiHidden="false" DefQFormat="false" DefPriority="99"
  LatentStyleCount="376">
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="Normal"/>
  <w:LsdException Locked="false" Priority="0" QFormat="true" Name="heading 1"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 2"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 3"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 4"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 5"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 6"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 7"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 8"/>
  <w:LsdException Locked="false" Priority="9" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="heading 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index 9"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 1"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 2"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 3"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 4"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 5"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 6"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 7"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 8"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" Name="toc 9"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation text"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" Name="header"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" Name="footer"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="index heading"/>
  <w:LsdException Locked="false" Priority="35" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="caption"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of figures"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="envelope return"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="footnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="line number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="page number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote reference"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="endnote text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="table of authorities"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="macro"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="toa heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Bullet 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Number 5"/>
  <w:LsdException Locked="false" Priority="10" QFormat="true" Name="Title"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Closing"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Signature"/>
  <w:LsdException Locked="false" Priority="1" SemiHidden="true"
   UnhideWhenUsed="true" Name="Default Paragraph Font"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" Name="Body Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="List Continue 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Message Header"/>
  <w:LsdException Locked="false" Priority="11" QFormat="true" Name="Subtitle"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Salutation"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Date"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text First Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Note Heading"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Body Text Indent 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Block Text"/>
  <w:LsdException Locked="false" Priority="0" SemiHidden="true"
   UnhideWhenUsed="true" Name="Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="FollowedHyperlink"/>
  <w:LsdException Locked="false" Priority="22" QFormat="true" Name="Strong"/>
  <w:LsdException Locked="false" Priority="20" QFormat="true" Name="Emphasis"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Document Map"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Plain Text"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="E-mail Signature"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Top of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Bottom of Form"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal (Web)"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Acronym"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Address"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Cite"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Code"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Definition"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Keyboard"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Preformatted"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Sample"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Typewriter"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="HTML Variable"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Normal Table"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="annotation subject"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="No List"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Outline List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Simple 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Classic 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Colorful 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Columns 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Grid 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 4"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 5"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 7"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table List 8"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table 3D effects 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Contemporary"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Elegant"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Professional"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Subtle 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 1"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 2"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Web 3"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Balloon Text"/>
  <w:LsdException Locked="false" Priority="39" Name="Table Grid"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Table Theme"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Placeholder Text"/>
  <w:LsdException Locked="false" Priority="1" QFormat="true" Name="No Spacing"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 1"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 1"/>
  <w:LsdException Locked="false" SemiHidden="true" Name="Revision"/>
  <w:LsdException Locked="false" Priority="34" QFormat="true"
   Name="List Paragraph"/>
  <w:LsdException Locked="false" Priority="29" QFormat="true" Name="Quote"/>
  <w:LsdException Locked="false" Priority="30" QFormat="true"
   Name="Intense Quote"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 1"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 1"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 1"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 1"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 1"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 2"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 2"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 2"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 2"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 2"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 2"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 3"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 3"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 3"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 3"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 3"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 3"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 4"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 4"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 4"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 4"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 4"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 4"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 5"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 5"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 5"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 5"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 5"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 5"/>
  <w:LsdException Locked="false" Priority="60" Name="Light Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="61" Name="Light List Accent 6"/>
  <w:LsdException Locked="false" Priority="62" Name="Light Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="63" Name="Medium Shading 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="64" Name="Medium Shading 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="65" Name="Medium List 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="66" Name="Medium List 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="67" Name="Medium Grid 1 Accent 6"/>
  <w:LsdException Locked="false" Priority="68" Name="Medium Grid 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="69" Name="Medium Grid 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="70" Name="Dark List Accent 6"/>
  <w:LsdException Locked="false" Priority="71" Name="Colorful Shading Accent 6"/>
  <w:LsdException Locked="false" Priority="72" Name="Colorful List Accent 6"/>
  <w:LsdException Locked="false" Priority="73" Name="Colorful Grid Accent 6"/>
  <w:LsdException Locked="false" Priority="19" QFormat="true"
   Name="Subtle Emphasis"/>
  <w:LsdException Locked="false" Priority="21" QFormat="true"
   Name="Intense Emphasis"/>
  <w:LsdException Locked="false" Priority="31" QFormat="true"
   Name="Subtle Reference"/>
  <w:LsdException Locked="false" Priority="32" QFormat="true"
   Name="Intense Reference"/>
  <w:LsdException Locked="false" Priority="33" QFormat="true" Name="Book Title"/>
  <w:LsdException Locked="false" Priority="37" SemiHidden="true"
   UnhideWhenUsed="true" Name="Bibliography"/>
  <w:LsdException Locked="false" Priority="39" SemiHidden="true"
   UnhideWhenUsed="true" QFormat="true" Name="TOC Heading"/>
  <w:LsdException Locked="false" Priority="41" Name="Plain Table 1"/>
  <w:LsdException Locked="false" Priority="42" Name="Plain Table 2"/>
  <w:LsdException Locked="false" Priority="43" Name="Plain Table 3"/>
  <w:LsdException Locked="false" Priority="44" Name="Plain Table 4"/>
  <w:LsdException Locked="false" Priority="45" Name="Plain Table 5"/>
  <w:LsdException Locked="false" Priority="40" Name="Grid Table Light"/>
  <w:LsdException Locked="false" Priority="46" Name="Grid Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="Grid Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="Grid Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="Grid Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="Grid Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="Grid Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="Grid Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="Grid Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="Grid Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="Grid Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="46" Name="List Table 1 Light"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark"/>
  <w:LsdException Locked="false" Priority="51" Name="List Table 6 Colorful"/>
  <w:LsdException Locked="false" Priority="52" Name="List Table 7 Colorful"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 1"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 1"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 1"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 1"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 1"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 1"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 2"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 2"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 2"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 2"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 2"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 2"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 3"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 3"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 3"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 3"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 3"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 3"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 4"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 4"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 4"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 4"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 4"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 4"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 5"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 5"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 5"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 5"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 5"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 5"/>
  <w:LsdException Locked="false" Priority="46"
   Name="List Table 1 Light Accent 6"/>
  <w:LsdException Locked="false" Priority="47" Name="List Table 2 Accent 6"/>
  <w:LsdException Locked="false" Priority="48" Name="List Table 3 Accent 6"/>
  <w:LsdException Locked="false" Priority="49" Name="List Table 4 Accent 6"/>
  <w:LsdException Locked="false" Priority="50" Name="List Table 5 Dark Accent 6"/>
  <w:LsdException Locked="false" Priority="51"
   Name="List Table 6 Colorful Accent 6"/>
  <w:LsdException Locked="false" Priority="52"
   Name="List Table 7 Colorful Accent 6"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Hyperlink"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Hashtag"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Unresolved Mention"/>
  <w:LsdException Locked="false" SemiHidden="true" UnhideWhenUsed="true"
   Name="Smart Link"/>
 </w:LatentStyles>
</xml><![endif]-->
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;
	mso-font-charset:2;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:0 268435456 0 0 -2147483648 0;}
@font-face
	{font-family:"MS Mincho";
	panose-1:2 2 6 9 4 2 5 8 3 4;
	mso-font-alt:"ＭＳ 明朝";
	mso-font-charset:128;
	mso-generic-font-family:modern;
	mso-font-pitch:fixed;
	mso-font-signature:-536870145 1791491579 134217746 0 131231 0;}
@font-face
	{font-family:SimSun;
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-alt:宋体;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:515 680460288 22 0 262145 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;
	mso-font-charset:0;
	mso-generic-font-family:roman;
	mso-font-pitch:variable;
	mso-font-signature:-536869121 1107305727 33554432 0 415 0;}
@font-face
	{font-family:"\@SimSun";
	panose-1:2 1 6 0 3 1 1 1 1 1;
	mso-font-charset:134;
	mso-generic-font-family:auto;
	mso-font-pitch:variable;
	mso-font-signature:515 680460288 22 0 262145 0;}
@font-face
	{font-family:"\@MS Mincho";
	panose-1:2 2 6 9 4 2 5 8 3 4;
	mso-font-charset:128;
	mso-generic-font-family:modern;
	mso-font-pitch:fixed;
	mso-font-signature:-536870145 1791491579 134217746 0 131231 0;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:"";
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
h1
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Heading 1 Char";
	mso-style-next:Normal;
	margin-top:8.0pt;
	margin-right:0in;
	margin-bottom:4.0pt;
	margin-left:0in;
	text-align:center;
	text-indent:0in;
	mso-pagination:widow-orphan lines-together;
	page-break-after:avoid;
	mso-outline-level:1;
	mso-list:l18 level1 lfo4;
	tab-stops:.15in list .4in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	font-variant:small-caps;
	mso-font-kerning:0pt;
	font-weight:normal;
	mso-no-proof:yes;}
h2
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Heading 2 Char";
	mso-style-next:Normal;
	margin-top:6.0pt;
	margin-right:0in;
	margin-bottom:3.0pt;
	margin-left:.2in;
	text-indent:-.2in;
	mso-pagination:widow-orphan lines-together;
	page-break-after:avoid;
	mso-outline-level:2;
	mso-list:l18 level2 lfo4;
	tab-stops:list .2in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	font-weight:normal;
	font-style:italic;
	mso-no-proof:yes;}
h3
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Heading 3 Char";
	mso-style-next:Normal;
	margin:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:.2in;
	line-height:12.0pt;
	mso-line-height-rule:exactly;
	mso-pagination:widow-orphan;
	mso-outline-level:3;
	mso-list:l18 level3 lfo4;
	tab-stops:list 27.0pt;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	font-weight:normal;
	font-style:italic;
	mso-no-proof:yes;}
h4
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Heading 4 Char";
	mso-style-next:Normal;
	margin-top:2.0pt;
	margin-right:0in;
	margin-bottom:2.0pt;
	margin-left:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:.35in;
	mso-pagination:widow-orphan;
	mso-outline-level:4;
	mso-list:l18 level4 lfo4;
	tab-stops:.5in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	font-weight:normal;
	font-style:italic;
	mso-no-proof:yes;}
h5
	{mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-link:"Heading 5 Char";
	mso-style-next:Normal;
	margin-top:8.0pt;
	margin-right:0in;
	margin-bottom:4.0pt;
	margin-left:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	mso-outline-level:5;
	tab-stops:.25in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	font-variant:small-caps;
	font-weight:normal;
	mso-no-proof:yes;}
p.MsoHeader, li.MsoHeader, div.MsoHeader
	{mso-style-unhide:no;
	mso-style-link:"Header Char";
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	tab-stops:center 3.25in right 6.5in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.MsoFooter, li.MsoFooter, div.MsoFooter
	{mso-style-unhide:no;
	mso-style-link:"Footer Char";
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	tab-stops:center 3.25in right 6.5in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.MsoBodyText, li.MsoBodyText, div.MsoBodyText
	{mso-style-unhide:no;
	mso-style-link:"Body Text Char";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:.2in;
	line-height:95%;
	mso-pagination:widow-orphan;
	tab-stops:.2in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	letter-spacing:-.05pt;
	mso-ansi-language:X-NONE;
	mso-fareast-language:X-NONE;}
a:link, span.MsoHyperlink
	{mso-style-unhide:no;
	color:#0563C1;
	mso-themecolor:hyperlink;
	text-decoration:underline;
	text-underline:single;}
a:visited, span.MsoHyperlinkFollowed
	{mso-style-noshow:yes;
	mso-style-priority:99;
	color:#954F72;
	mso-themecolor:followedhyperlink;
	text-decoration:underline;
	text-underline:single;}
span.MsoPlaceholderText
	{mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-unhide:no;
	color:gray;}
span.Heading1Char
	{mso-style-name:"Heading 1 Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:"Heading 1";
	font-variant:small-caps;
	mso-no-proof:yes;}
span.Heading2Char
	{mso-style-name:"Heading 2 Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:"Heading 2";
	font-style:italic;
	mso-no-proof:yes;}
span.Heading3Char
	{mso-style-name:"Heading 3 Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:"Heading 3";
	font-style:italic;
	mso-no-proof:yes;}
span.Heading4Char
	{mso-style-name:"Heading 4 Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:"Heading 4";
	font-style:italic;
	mso-no-proof:yes;}
span.Heading5Char
	{mso-style-name:"Heading 5 Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:"Heading 5";
	font-variant:small-caps;
	mso-no-proof:yes;}
p.Abstract, li.Abstract, div.Abstract
	{mso-style-name:Abstract;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:10.0pt;
	margin-left:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:13.6pt;
	mso-pagination:widow-orphan;
	font-size:9.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	font-weight:bold;}
p.Affiliation, li.Affiliation, div.Affiliation
	{mso-style-name:Affiliation;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.Author, li.Author, div.Author
	{mso-style-name:Author;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:.25in;
	margin-right:0in;
	margin-bottom:2.0pt;
	margin-left:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:11.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	mso-no-proof:yes;}
span.BodyTextChar
	{mso-style-name:"Body Text Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-parent:"";
	mso-style-link:"Body Text";
	letter-spacing:-.05pt;
	mso-ansi-language:X-NONE;
	mso-fareast-language:X-NONE;}
p.bulletlist, li.bulletlist, div.bulletlist
	{mso-style-name:"bullet list";
	mso-style-unhide:no;
	mso-style-parent:"Body Text";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:.4in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:-.2in;
	line-height:95%;
	mso-pagination:widow-orphan;
	mso-list:l16 level1 lfo1;
	tab-stops:.2in;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	letter-spacing:-.05pt;
	mso-ansi-language:X-NONE;
	mso-fareast-language:X-NONE;}
p.equation, li.equation, div.equation
	{mso-style-name:equation;
	mso-style-unhide:no;
	margin-top:12.0pt;
	margin-right:0in;
	margin-bottom:12.0pt;
	margin-left:0in;
	text-align:center;
	line-height:90%;
	mso-pagination:widow-orphan;
	tab-stops:center 1.75in right 3.5in;
	font-size:10.0pt;
	font-family:Symbol;
	mso-fareast-font-family:SimSun;
	mso-bidi-font-family:Symbol;}
p.figurecaption, li.figurecaption, div.figurecaption
	{mso-style-name:"figure caption";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:4.0pt;
	margin-right:0in;
	margin-bottom:10.0pt;
	margin-left:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:0in;
	mso-pagination:widow-orphan;
	mso-list:l21 level1 lfo2;
	tab-stops:26.65pt;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	mso-no-proof:yes;}
p.footnote, li.footnote, div.footnote
	{mso-style-name:footnote;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:2.0pt;
	margin-left:0in;
	text-indent:.2in;
	mso-pagination:widow-orphan;
	mso-list:l15 level1 lfo3;
	tab-stops:list .45in;
	mso-element:frame;
	mso-element-frame-hspace:9.35pt;
	mso-element-frame-vspace:9.35pt;
	mso-element-wrap:no-wrap-beside;
	mso-element-anchor-vertical:paragraph;
	mso-element-anchor-horizontal:page;
	mso-element-left:306.05pt;
	mso-element-top:28.85pt;
	mso-height-rule:exactly;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.papersubtitle, li.papersubtitle, div.papersubtitle
	{mso-style-name:"paper subtitle";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:14.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"MS Mincho";
	mso-no-proof:yes;}
p.papertitle, li.papertitle, div.papertitle
	{mso-style-name:"paper title";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:24.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"MS Mincho";
	mso-no-proof:yes;}
p.references, li.references, div.references
	{mso-style-name:references;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:0in;
	margin-right:0in;
	margin-bottom:2.5pt;
	margin-left:.25in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:-.25in;
	line-height:9.0pt;
	mso-line-height-rule:exactly;
	mso-pagination:widow-orphan;
	mso-list:l20 level1 lfo5;
	tab-stops:list .25in;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:"MS Mincho";
	mso-no-proof:yes;}
p.sponsors, li.sponsors, div.sponsors
	{mso-style-name:sponsors;
	mso-style-unhide:no;
	mso-style-parent:"";
	margin:0in;
	text-indent:.2in;
	mso-pagination:widow-orphan;
	border:none;
	mso-border-top-alt:solid windowtext .5pt;
	padding:0in;
	mso-padding-alt:2.0pt 0in 0in 0in;
	mso-element:frame;
	mso-element-wrap:auto;
	mso-element-anchor-horizontal:column;
	mso-element-left:30.75pt;
	mso-element-top:111.95pt;
	mso-height-rule:exactly;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.tablecolhead, li.tablecolhead, div.tablecolhead
	{mso-style-name:"table col head";
	mso-style-unhide:no;
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	font-weight:bold;}
p.tablecolsubhead, li.tablecolsubhead, div.tablecolsubhead
	{mso-style-name:"table col subhead";
	mso-style-unhide:no;
	mso-style-parent:"table col head";
	margin:0in;
	text-align:center;
	mso-pagination:widow-orphan;
	font-size:7.5pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	font-weight:bold;
	font-style:italic;}
p.tablecopy, li.tablecopy, div.tablecopy
	{mso-style-name:"table copy";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	mso-pagination:widow-orphan;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	mso-no-proof:yes;}
p.tablefootnote, li.tablefootnote, div.tablefootnote
	{mso-style-name:"table footnote";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:3.0pt;
	margin-right:0in;
	margin-bottom:1.5pt;
	margin-left:2.9pt;
	text-align:right;
	text-indent:-1.45pt;
	mso-pagination:widow-orphan;
	mso-list:l19 level1 lfo21;
	font-size:6.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;}
p.tablehead, li.tablehead, div.tablehead
	{mso-style-name:"table head";
	mso-style-unhide:no;
	mso-style-parent:"";
	margin-top:12.0pt;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:0in;
	text-align:center;
	text-indent:0in;
	line-height:90%;
	mso-pagination:widow-orphan;
	mso-list:l22 level1 lfo6;
	tab-stops:list .75in;
	font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	font-variant:small-caps;
	mso-no-proof:yes;}
p.Keywords, li.Keywords, div.Keywords
	{mso-style-name:Keywords;
	mso-style-unhide:no;
	mso-style-qformat:yes;
	mso-style-parent:Abstract;
	margin-top:0in;
	margin-right:0in;
	margin-bottom:6.0pt;
	margin-left:0in;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:13.7pt;
	mso-pagination:widow-orphan;
	font-size:9.0pt;
	font-family:"Times New Roman",serif;
	mso-fareast-font-family:SimSun;
	font-weight:bold;
	font-style:italic;
	mso-bidi-font-style:normal;}
span.HeaderChar
	{mso-style-name:"Header Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:Header;}
span.FooterChar
	{mso-style-name:"Footer Char";
	mso-style-unhide:no;
	mso-style-locked:yes;
	mso-style-link:Footer;}
.MsoChpDefault
	{mso-style-type:export-only;
	mso-default-props:yes;
	font-size:10.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	mso-fareast-font-family:SimSun;
	mso-font-kerning:0pt;
	mso-ligatures:none;}
@page WordSection1
	{size:8.5in 11.0in;
	margin:1.0in 1.0in 1.0in 1.0in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;
	mso-paper-source:0;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 @list l0
	{mso-list-id:-227;
	mso-list-template-ids:2050412190;}
@list l0:level1
	{mso-level-number-format:bullet;
	mso-level-text:"";
	mso-level-tab-stop:0in;
	mso-level-number-position:left;
	margin-left:0in;
	text-indent:0in;
	font-family:Symbol;}
@list l0:level2
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:.5in;
	mso-level-number-position:left;
	margin-left:.75in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l0:level3
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:1.0in;
	mso-level-number-position:left;
	margin-left:1.25in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l0:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:1.5in;
	mso-level-number-position:left;
	margin-left:1.75in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l0:level5
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:2.0in;
	mso-level-number-position:left;
	margin-left:2.25in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l0:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:2.5in;
	mso-level-number-position:left;
	margin-left:2.75in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l0:level7
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:3.0in;
	mso-level-number-position:left;
	margin-left:3.25in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l0:level8
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:3.5in;
	mso-level-number-position:left;
	margin-left:3.75in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l0:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:4.0in;
	mso-level-number-position:left;
	margin-left:4.25in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l1
	{mso-list-id:-132;
	mso-list-type:simple;
	mso-list-template-ids:-580740114;}
@list l1:level1
	{mso-level-tab-stop:74.6pt;
	mso-level-number-position:left;
	margin-left:74.6pt;
	text-indent:-.25in;}
@list l2
	{mso-list-id:-131;
	mso-list-type:simple;
	mso-list-template-ids:642310596;}
@list l2:level1
	{mso-level-tab-stop:60.45pt;
	mso-level-number-position:left;
	margin-left:60.45pt;
	text-indent:-.25in;}
@list l3
	{mso-list-id:-130;
	mso-list-type:simple;
	mso-list-template-ids:-1657218220;}
@list l3:level1
	{mso-level-tab-stop:46.3pt;
	mso-level-number-position:left;
	margin-left:46.3pt;
	text-indent:-.25in;}
@list l4
	{mso-list-id:-129;
	mso-list-type:simple;
	mso-list-template-ids:1663837410;}
@list l4:level1
	{mso-level-tab-stop:32.15pt;
	mso-level-number-position:left;
	margin-left:32.15pt;
	text-indent:-.25in;}
@list l5
	{mso-list-id:-128;
	mso-list-type:simple;
	mso-list-template-ids:-2111403500;}
@list l5:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:74.6pt;
	mso-level-number-position:left;
	margin-left:74.6pt;
	text-indent:-.25in;
	font-family:Symbol;}
@list l6
	{mso-list-id:-127;
	mso-list-type:simple;
	mso-list-template-ids:-1945208834;}
@list l6:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:60.45pt;
	mso-level-number-position:left;
	margin-left:60.45pt;
	text-indent:-.25in;
	font-family:Symbol;}
@list l7
	{mso-list-id:-126;
	mso-list-type:simple;
	mso-list-template-ids:390478264;}
@list l7:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:46.3pt;
	mso-level-number-position:left;
	margin-left:46.3pt;
	text-indent:-.25in;
	font-family:Symbol;}
@list l8
	{mso-list-id:-125;
	mso-list-type:simple;
	mso-list-template-ids:-1314077688;}
@list l8:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:32.15pt;
	mso-level-number-position:left;
	margin-left:32.15pt;
	text-indent:-.25in;
	font-family:Symbol;}
@list l9
	{mso-list-id:-120;
	mso-list-type:simple;
	mso-list-template-ids:580816382;}
@list l9:level1
	{mso-level-tab-stop:.25in;
	mso-level-number-position:left;
	margin-left:.25in;
	text-indent:-.25in;}
@list l10
	{mso-list-id:-119;
	mso-list-type:simple;
	mso-list-template-ids:-360416514;}
@list l10:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:.25in;
	mso-level-number-position:left;
	margin-left:.25in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l11
	{mso-list-id:58791007;
	mso-list-type:hybrid;
	mso-list-template-ids:-1981671352 67698689 67698691 67698693 67698689 67698691 67698693 67698689 67698691 67698693;}
@list l11:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:.7in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l11:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:1.2in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l11:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:1.7in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l11:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.2in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l11:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.7in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l11:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:3.2in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l11:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:3.7in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l11:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:4.2in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l11:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:4.7in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l12
	{mso-list-id:504856215;
	mso-list-type:hybrid;
	mso-list-template-ids:-1505346610 68419603 68419609 68419611 68419599 68419609 68419611 68419599 68419609 68419611;}
@list l12:level1
	{mso-level-number-format:roman-upper;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	margin-left:.65in;
	text-indent:-.25in;}
@list l12:level2
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:1.15in;
	text-indent:-.25in;}
@list l12:level3
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	margin-left:1.65in;
	text-indent:-9.0pt;}
@list l12:level4
	{mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.15in;
	text-indent:-.25in;}
@list l12:level5
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.65in;
	text-indent:-.25in;}
@list l12:level6
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	margin-left:3.15in;
	text-indent:-9.0pt;}
@list l12:level7
	{mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:3.65in;
	text-indent:-.25in;}
@list l12:level8
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:4.15in;
	text-indent:-.25in;}
@list l12:level9
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	margin-left:4.65in;
	text-indent:-9.0pt;}
@list l13
	{mso-list-id:540093918;
	mso-list-type:hybrid;
	mso-list-template-ids:-1348311894 67698689 67698691 67698693 67698689 67698691 67698693 67698689 67698691 67698693;}
@list l13:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Symbol;}
@list l13:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l13:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l13:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Symbol;}
@list l13:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l13:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l13:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Symbol;}
@list l13:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l13:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l14
	{mso-list-id:548340531;
	mso-list-type:hybrid;
	mso-list-template-ids:-888242354 -527394336 67698713 67698715 67698703 67698713 67698715 67698703 67698713 67698715;}
@list l14:level1
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";
	mso-ansi-font-style:normal;
	mso-bidi-font-style:normal;}
@list l14:level2
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:1.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level3
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:1.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level4
	{mso-level-tab-stop:2.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level5
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:2.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level6
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:3.0in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level7
	{mso-level-tab-stop:3.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level8
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:4.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l14:level9
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:4.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l15
	{mso-list-id:654188495;
	mso-list-type:hybrid;
	mso-list-template-ids:864184674 -1567327904 67698713 67698715 67698703 67698713 67698715 67698703 67698713 67698715;}
@list l15:level1
	{mso-level-style-link:footnote;
	mso-level-text:"%1 ";
	mso-level-tab-stop:.45in;
	mso-level-number-position:left;
	margin-left:0in;
	text-indent:.2in;
	mso-ansi-font-size:8.0pt;
	mso-bidi-font-size:8.0pt;
	font-family:"Times New Roman",serif;
	color:black;
	mso-hide:none;
	text-transform:none;
	mso-style-textoutline-type:none;
	mso-style-textoutline-outlinestyle-dpiwidth:0pt;
	mso-style-textoutline-outlinestyle-linecap:round;
	mso-style-textoutline-outlinestyle-join:bevel;
	mso-style-textoutline-outlinestyle-pctmiterlimit:0%;
	mso-style-textoutline-outlinestyle-dash:solid;
	mso-style-textoutline-outlinestyle-align:center;
	mso-style-textoutline-outlinestyle-compound:simple;
	mso-effects-shadow-color:black;
	mso-effects-shadow-alpha:100.0%;
	mso-effects-shadow-dpiradius:0pt;
	mso-effects-shadow-dpidistance:0pt;
	mso-effects-shadow-angledirection:0;
	mso-effects-shadow-align:none;
	mso-effects-shadow-pctsx:0%;
	mso-effects-shadow-pctsy:0%;
	mso-effects-shadow-anglekx:0;
	mso-effects-shadow-angleky:0;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:normal;
	mso-bidi-font-style:normal;
	text-decoration:none;
	text-line-through:none;
	vertical-align:super;}
@list l15:level2
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:1.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level3
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:1.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level4
	{mso-level-tab-stop:2.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level5
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:2.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level6
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:3.0in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level7
	{mso-level-tab-stop:3.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level8
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:4.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l15:level9
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:4.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l16
	{mso-list-id:929432374;
	mso-list-type:hybrid;
	mso-list-template-ids:1968090244 -999786518 67698691 67698693 67698689 67698691 67698693 67698689 67698691 67698693;}
@list l16:level1
	{mso-level-number-format:bullet;
	mso-level-style-link:"bullet list";
	mso-level-text:;
	mso-level-tab-stop:.45in;
	mso-level-number-position:left;
	margin-left:.45in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l16:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:1.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l16:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:1.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l16:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:2.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Symbol;}
@list l16:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:2.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l16:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:3.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l16:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:3.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Symbol;}
@list l16:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:4.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:"Courier New";
	mso-bidi-font-family:"Times New Roman";}
@list l16:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:4.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l17
	{mso-list-id:971329478;
	mso-list-type:simple;
	mso-list-template-ids:1534232788;}
@list l17:level1
	{mso-level-start-at:14;
	mso-level-text:%1;
	mso-level-tab-stop:.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l18
	{mso-list-id:1099522110;
	mso-list-template-ids:179334674;}
@list l18:level1
	{mso-level-number-format:roman-upper;
	mso-level-style-link:"Heading 1";
	mso-level-tab-stop:.4in;
	mso-level-number-position:center;
	margin-left:0in;
	text-indent:.15in;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Times New Roman",serif;
	color:windowtext;
	mso-hide:none;
	text-transform:none;
	mso-style-textoutline-type:none;
	mso-style-textoutline-outlinestyle-dpiwidth:0pt;
	mso-style-textoutline-outlinestyle-linecap:round;
	mso-style-textoutline-outlinestyle-join:bevel;
	mso-style-textoutline-outlinestyle-pctmiterlimit:0%;
	mso-style-textoutline-outlinestyle-dash:solid;
	mso-style-textoutline-outlinestyle-align:center;
	mso-style-textoutline-outlinestyle-compound:simple;
	mso-effects-shadow-color:black;
	mso-effects-shadow-alpha:100.0%;
	mso-effects-shadow-dpiradius:0pt;
	mso-effects-shadow-dpidistance:0pt;
	mso-effects-shadow-angledirection:0;
	mso-effects-shadow-align:none;
	mso-effects-shadow-pctsx:0%;
	mso-effects-shadow-pctsy:0%;
	mso-effects-shadow-anglekx:0;
	mso-effects-shadow-angleky:0;
	text-decoration:none;
	text-line-through:none;
	vertical-align:baseline;}
@list l18:level2
	{mso-level-number-format:alpha-upper;
	mso-level-style-link:"Heading 2";
	mso-level-tab-stop:.25in;
	mso-level-number-position:left;
	margin-left:.2in;
	text-indent:-.2in;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Times New Roman",serif;
	color:windowtext;
	mso-hide:none;
	text-transform:none;
	mso-style-textoutline-type:none;
	mso-style-textoutline-outlinestyle-dpiwidth:0pt;
	mso-style-textoutline-outlinestyle-linecap:round;
	mso-style-textoutline-outlinestyle-join:bevel;
	mso-style-textoutline-outlinestyle-pctmiterlimit:0%;
	mso-style-textoutline-outlinestyle-dash:solid;
	mso-style-textoutline-outlinestyle-align:center;
	mso-style-textoutline-outlinestyle-compound:simple;
	mso-effects-shadow-color:black;
	mso-effects-shadow-alpha:100.0%;
	mso-effects-shadow-dpiradius:0pt;
	mso-effects-shadow-dpidistance:0pt;
	mso-effects-shadow-angledirection:0;
	mso-effects-shadow-align:none;
	mso-effects-shadow-pctsx:0%;
	mso-effects-shadow-pctsy:0%;
	mso-effects-shadow-anglekx:0;
	mso-effects-shadow-angleky:0;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:italic;
	mso-bidi-font-style:italic;
	text-decoration:none;
	text-line-through:none;
	vertical-align:baseline;}
@list l18:level3
	{mso-level-style-link:"Heading 3";
	mso-level-text:"%3\)";
	mso-level-tab-stop:27.0pt;
	mso-level-number-position:left;
	margin-left:0in;
	text-indent:9.0pt;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Times New Roman",serif;
	color:windowtext;
	mso-hide:none;
	text-transform:none;
	mso-style-textoutline-type:none;
	mso-style-textoutline-outlinestyle-dpiwidth:0pt;
	mso-style-textoutline-outlinestyle-linecap:round;
	mso-style-textoutline-outlinestyle-join:bevel;
	mso-style-textoutline-outlinestyle-pctmiterlimit:0%;
	mso-style-textoutline-outlinestyle-dash:solid;
	mso-style-textoutline-outlinestyle-align:center;
	mso-style-textoutline-outlinestyle-compound:simple;
	mso-effects-shadow-color:black;
	mso-effects-shadow-alpha:100.0%;
	mso-effects-shadow-dpiradius:0pt;
	mso-effects-shadow-dpidistance:0pt;
	mso-effects-shadow-angledirection:0;
	mso-effects-shadow-align:none;
	mso-effects-shadow-pctsx:0%;
	mso-effects-shadow-pctsy:0%;
	mso-effects-shadow-anglekx:0;
	mso-effects-shadow-angleky:0;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:italic;
	mso-bidi-font-style:italic;
	text-decoration:none;
	text-line-through:none;
	vertical-align:baseline;}
@list l18:level4
	{mso-level-number-format:alpha-lower;
	mso-level-style-link:"Heading 4";
	mso-level-text:"%4\)";
	mso-level-tab-stop:31.5pt;
	mso-level-number-position:left;
	margin-left:0in;
	text-indent:.25in;
	mso-ansi-font-size:10.0pt;
	mso-bidi-font-size:10.0pt;
	font-family:"Times New Roman",serif;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:italic;
	mso-bidi-font-style:italic;}
@list l18:level5
	{mso-level-number-format:none;
	mso-level-reset-level:level1;
	mso-level-text:"";
	mso-level-tab-stop:2.25in;
	mso-level-number-position:left;
	margin-left:2.0in;
	text-indent:0in;
	mso-bidi-font-family:"Times New Roman";}
@list l18:level6
	{mso-level-number-format:alpha-lower;
	mso-level-text:"\(%6\)";
	mso-level-tab-stop:2.75in;
	mso-level-number-position:left;
	margin-left:2.5in;
	text-indent:0in;
	mso-bidi-font-family:"Times New Roman";}
@list l18:level7
	{mso-level-number-format:roman-lower;
	mso-level-text:"\(%7\)";
	mso-level-tab-stop:3.25in;
	mso-level-number-position:left;
	margin-left:3.0in;
	text-indent:0in;
	mso-bidi-font-family:"Times New Roman";}
@list l18:level8
	{mso-level-number-format:alpha-lower;
	mso-level-text:"\(%8\)";
	mso-level-tab-stop:3.75in;
	mso-level-number-position:left;
	margin-left:3.5in;
	text-indent:0in;
	mso-bidi-font-family:"Times New Roman";}
@list l18:level9
	{mso-level-number-format:roman-lower;
	mso-level-text:"\(%9\)";
	mso-level-tab-stop:4.25in;
	mso-level-number-position:left;
	margin-left:4.0in;
	text-indent:0in;
	mso-bidi-font-family:"Times New Roman";}
@list l19
	{mso-list-id:1228685174;
	mso-list-type:hybrid;
	mso-list-template-ids:-1700904564 739831716 67698713 67698715 67698703 67698713 67698715 67698703 67698713 67698715;}
@list l19:level1
	{mso-level-number-format:alpha-lower;
	mso-level-style-link:"table footnote";
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	margin-left:20.9pt;
	text-indent:-.25in;
	mso-ansi-font-size:8.0pt;
	font-family:"Times New Roman",serif;
	color:windowtext;
	mso-hide:none;
	text-transform:none;
	position:relative;
	top:0pt;
	mso-text-raise:0pt;
	letter-spacing:0pt;
	mso-font-width:100%;
	mso-font-kerning:0pt;
	mso-style-textoutline-type:none;
	mso-style-textoutline-outlinestyle-dpiwidth:0pt;
	mso-style-textoutline-outlinestyle-linecap:round;
	mso-style-textoutline-outlinestyle-join:bevel;
	mso-style-textoutline-outlinestyle-pctmiterlimit:0%;
	mso-style-textoutline-outlinestyle-dash:solid;
	mso-style-textoutline-outlinestyle-align:center;
	mso-style-textoutline-outlinestyle-compound:simple;
	mso-effects-shadow-color:black;
	mso-effects-shadow-alpha:100.0%;
	mso-effects-shadow-dpiradius:0pt;
	mso-effects-shadow-dpidistance:0pt;
	mso-effects-shadow-angledirection:0;
	mso-effects-shadow-align:none;
	mso-effects-shadow-pctsx:0%;
	mso-effects-shadow-pctsy:0%;
	mso-effects-shadow-anglekx:0;
	mso-effects-shadow-angleky:0;
	mso-ansi-font-weight:normal;
	mso-ansi-font-style:normal;
	text-decoration:none;
	text-line-through:none;
	vertical-align:super;}
@list l19:level2
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;}
@list l19:level3
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	text-indent:-9.0pt;}
@list l19:level4
	{mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;}
@list l19:level5
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;}
@list l19:level6
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	text-indent:-9.0pt;}
@list l19:level7
	{mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;}
@list l19:level8
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	text-indent:-.25in;}
@list l19:level9
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:none;
	mso-level-number-position:right;
	text-indent:-9.0pt;}
@list l20
	{mso-list-id:1388991562;
	mso-list-type:simple;
	mso-list-template-ids:-1361652098;}
@list l20:level1
	{mso-level-style-link:references;
	mso-level-text:"\[%1\]";
	mso-level-tab-stop:.25in;
	mso-level-number-position:left;
	margin-left:.25in;
	text-indent:-.25in;
	mso-ansi-font-size:8.0pt;
	mso-bidi-font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:normal;
	mso-bidi-font-style:normal;}
@list l21
	{mso-list-id:1816144984;
	mso-list-type:hybrid;
	mso-list-template-ids:-1709399944 -925477110 67698713 67698715 67698703 67698713 67698715 67698703 67698713 67698715;}
@list l21:level1
	{mso-level-style-link:"figure caption";
	mso-level-text:"Fig\. %1\.";
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:.25in;
	text-indent:-.25in;
	mso-ansi-font-size:8.0pt;
	mso-bidi-font-size:8.0pt;
	font-family:"Times New Roman",serif;
	color:windowtext;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:normal;
	mso-bidi-font-style:normal;}
@list l21:level2
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:1.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level3
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:1.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level4
	{mso-level-tab-stop:2.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level5
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:2.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level6
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:3.0in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level7
	{mso-level-tab-stop:3.5in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level8
	{mso-level-number-format:alpha-lower;
	mso-level-tab-stop:4.0in;
	mso-level-number-position:left;
	text-indent:-.25in;
	mso-bidi-font-family:"Times New Roman";}
@list l21:level9
	{mso-level-number-format:roman-lower;
	mso-level-tab-stop:4.5in;
	mso-level-number-position:right;
	text-indent:-9.0pt;
	mso-bidi-font-family:"Times New Roman";}
@list l22
	{mso-list-id:1825779112;
	mso-list-type:simple;
	mso-list-template-ids:375681218;}
@list l22:level1
	{mso-level-number-format:roman-upper;
	mso-level-style-link:"table head";
	mso-level-text:"TABLE %1\. ";
	mso-level-tab-stop:.75in;
	mso-level-number-position:left;
	margin-left:0in;
	text-indent:0in;
	mso-ansi-font-size:8.0pt;
	mso-bidi-font-size:8.0pt;
	font-family:"Times New Roman",serif;
	mso-ansi-font-weight:normal;
	mso-bidi-font-weight:normal;
	mso-ansi-font-style:normal;
	mso-bidi-font-style:normal;}
@list l23
	{mso-list-id:1891646340;
	mso-list-type:hybrid;
	mso-list-template-ids:-382455832 67698689 67698691 67698693 67698689 67698691 67698693 67698689 67698691 67698693;}
@list l23:level1
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:.7in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l23:level2
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:1.2in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l23:level3
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:1.7in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l23:level4
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.2in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l23:level5
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:2.7in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l23:level6
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:3.2in;
	text-indent:-.25in;
	font-family:Wingdings;}
@list l23:level7
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:3.7in;
	text-indent:-.25in;
	font-family:Symbol;}
@list l23:level8
	{mso-level-number-format:bullet;
	mso-level-text:o;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:4.2in;
	text-indent:-.25in;
	font-family:"Courier New";}
@list l23:level9
	{mso-level-number-format:bullet;
	mso-level-text:;
	mso-level-tab-stop:none;
	mso-level-number-position:left;
	margin-left:4.7in;
	text-indent:-.25in;
	font-family:Wingdings;}
ol
	{margin-bottom:0in;}
ul
	{margin-bottom:0in;}
-->
</style>
<!--[if gte mso 10]>
<style>
 /* Style Definitions */
 table.MsoNormalTable
	{mso-style-name:"Table Normal";
	mso-tstyle-rowband-size:0;
	mso-tstyle-colband-size:0;
	mso-style-noshow:yes;
	mso-style-priority:99;
	mso-style-parent:"";
	mso-padding-alt:0in 5.4pt 0in 5.4pt;
	mso-para-margin:0in;
	mso-pagination:widow-orphan;
	font-size:10.0pt;
	font-family:"Times New Roman",serif;}
</style>
<![endif]--><!--[if gte mso 9]><xml>
 <o:shapedefaults v:ext="edit" spidmax="1029"/>
</xml><![endif]--><!--[if gte mso 9]><xml>
 <o:shapelayout v:ext="edit">
  <o:idmap v:ext="edit" data="1"/>
 </o:shapelayout></xml><![endif]-->
</head>

<body lang=EN-US link="#0563C1" vlink="#954F72" style='tab-interval:.5in;
word-wrap:break-word'>
<!--StartFragment--><!--[if gte vml 1]><o:wrapblock><v:group id="Group_x0020_5"
  o:spid="_x0000_s1026" style='position:absolute;left:0;text-align:left;
  margin-left:310pt;margin-top:177.5pt;width:247.65pt;height:133.5pt;z-index:251659264;
  mso-position-vertical-relative:page;mso-width-relative:margin;
  mso-height-relative:margin' coordsize="31451,16957" o:gfxdata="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
">
  <v:shapetype id="_x0000_t75" coordsize="21600,21600" o:spt="75"
   o:preferrelative="t" path="m@4@5l@4@11@9@11@9@5xe" filled="f" stroked="f">
   <v:stroke joinstyle="miter"/>
   <v:formulas>
    <v:f eqn="if lineDrawn pixelLineWidth 0"/>
    <v:f eqn="sum @0 1 0"/>
    <v:f eqn="sum 0 0 @1"/>
    <v:f eqn="prod @2 1 2"/>
    <v:f eqn="prod @3 21600 pixelWidth"/>
    <v:f eqn="prod @3 21600 pixelHeight"/>
    <v:f eqn="sum @0 0 1"/>
    <v:f eqn="prod @6 1 2"/>
    <v:f eqn="prod @7 21600 pixelWidth"/>
    <v:f eqn="sum @8 21600 0"/>
    <v:f eqn="prod @7 21600 pixelHeight"/>
    <v:f eqn="sum @10 21600 0"/>
   </v:formulas>
   <v:path o:extrusionok="f" gradientshapeok="t" o:connecttype="rect"/>
   <o:lock v:ext="edit" aspectratio="t"/>
  </v:shapetype><v:shape id="Picture_x0020_2" o:spid="_x0000_s1027" type="#_x0000_t75"
   alt="Diagram&#10;&#10;Description automatically generated" style='position:absolute;
   width:31451;height:14293;visibility:visible;mso-wrap-style:square'
   o:gfxdata="UEsDBBQABgAIAAAAIQDb4fbL7gAAAIUBAAATAAAAW0NvbnRlbnRfVHlwZXNdLnhtbHyQz07DMAyH
70i8Q+QralM4IITa7kDhCAiNB7ASt43WOlEcyvb2pNu4IODoPz9/n1xv9vOkForiPDdwXVagiI23
jocG3rdPxR0oScgWJ8/UwIEENu3lRb09BBKV0ywNjCmFe63FjDSjlD4Q50nv44wpl3HQAc0OB9I3
VXWrjedEnIq03oC27qjHjympx31un0wiTQLq4bS4shrAECZnMGVTvbD9QSnOhDInjzsyuiBXWQP0
r4R18jfgnHvJr4nOknrFmJ5xzhraRtHWf3Kkpfz/yGo5S+H73hkquyhdjr3R8m2lj09svwAAAP//
AwBQSwMEFAAGAAgAAAAhAFr0LFu/AAAAFQEAAAsAAABfcmVscy8ucmVsc2zPwWrDMAwG4Ptg72B0
X5TuUMaI01uh19I+gLGVxCy2jGSy9e1nemrHjpL4P0nD4SetZiPRyNnCruvBUPYcYp4tXC/Htw8w
Wl0ObuVMFm6kcBhfX4Yzra62kC6xqGlKVgtLreUTUf1CyWnHhXKbTCzJ1VbKjMX5LzcTvvf9HuXR
gPHJNKdgQU5hB+ZyK23zHztFL6w81c5zQp6m6P9TMfB3PtPWFCczVQtB9N4U2rp2HOA44NMz4y8A
AAD//wMAUEsDBBQABgAIAAAAIQCq15paxQAAANoAAAAPAAAAZHJzL2Rvd25yZXYueG1sRI9Ba8JA
FITvQv/D8gq9iNmYQyupqxStIISCNQoeH9lnEpJ9G7Orpv++KxR6HGbmG2a+HEwrbtS72rKCaRSD
IC6srrlUcMg3kxkI55E1tpZJwQ85WC6eRnNMtb3zN932vhQBwi5FBZX3XSqlKyoy6CLbEQfvbHuD
Psi+lLrHe4CbViZx/CoN1hwWKuxoVVHR7K9GQfx1aU7+XB83eebG2WyX6c/1m1Ivz8PHOwhPg/8P
/7W3WkECjyvhBsjFLwAAAP//AwBQSwECLQAUAAYACAAAACEA2+H2y+4AAACFAQAAEwAAAAAAAAAA
AAAAAAAAAAAAW0NvbnRlbnRfVHlwZXNdLnhtbFBLAQItABQABgAIAAAAIQBa9CxbvwAAABUBAAAL
AAAAAAAAAAAAAAAAAB8BAABfcmVscy8ucmVsc1BLAQItABQABgAIAAAAIQCq15paxQAAANoAAAAP
AAAAAAAAAAAAAAAAAAcCAABkcnMvZG93bnJldi54bWxQSwUGAAAAAAMAAwC3AAAA+QIAAAAA
">
   <v:imagedata src="file:///C:/Users/ibrah/AppData/Local/Temp/msohtmlclip1/01/clip_image001.png"
    o:title="Diagram&#10;&#10;Description automatically generated"/>
  </v:shape><v:shapetype id="_x0000_t202" coordsize="21600,21600" o:spt="202"
   path="m,l,21600r21600,l21600,xe">
   <v:stroke joinstyle="miter"/>
   <v:path gradientshapeok="t" o:connecttype="rect"/>
  </v:shapetype><v:shape id="Text_x0020_Box_x0020_3" o:spid="_x0000_s1028"
   type="#_x0000_t202" style='position:absolute;top:14325;width:31451;height:2632;
   visibility:visible;mso-wrap-style:square;v-text-anchor:top' o:gfxdata="UEsDBBQABgAIAAAAIQDb4fbL7gAAAIUBAAATAAAAW0NvbnRlbnRfVHlwZXNdLnhtbHyQz07DMAyH
70i8Q+QralM4IITa7kDhCAiNB7ASt43WOlEcyvb2pNu4IODoPz9/n1xv9vOkForiPDdwXVagiI23
jocG3rdPxR0oScgWJ8/UwIEENu3lRb09BBKV0ywNjCmFe63FjDSjlD4Q50nv44wpl3HQAc0OB9I3
VXWrjedEnIq03oC27qjHjympx31un0wiTQLq4bS4shrAECZnMGVTvbD9QSnOhDInjzsyuiBXWQP0
r4R18jfgnHvJr4nOknrFmJ5xzhraRtHWf3Kkpfz/yGo5S+H73hkquyhdjr3R8m2lj09svwAAAP//
AwBQSwMEFAAGAAgAAAAhAFr0LFu/AAAAFQEAAAsAAABfcmVscy8ucmVsc2zPwWrDMAwG4Ptg72B0
X5TuUMaI01uh19I+gLGVxCy2jGSy9e1nemrHjpL4P0nD4SetZiPRyNnCruvBUPYcYp4tXC/Htw8w
Wl0ObuVMFm6kcBhfX4Yzra62kC6xqGlKVgtLreUTUf1CyWnHhXKbTCzJ1VbKjMX5LzcTvvf9HuXR
gPHJNKdgQU5hB+ZyK23zHztFL6w81c5zQp6m6P9TMfB3PtPWFCczVQtB9N4U2rp2HOA44NMz4y8A
AAD//wMAUEsDBBQABgAIAAAAIQBh+J+VxQAAANoAAAAPAAAAZHJzL2Rvd25yZXYueG1sRI9Pa8JA
FMTvQr/D8gpepG409A+pq4ioFW812tLbI/uaBLNvQ3ZN0m/vFgSPw8z8hpktelOJlhpXWlYwGUcg
iDOrS84VHNPN0xsI55E1VpZJwR85WMwfBjNMtO34k9qDz0WAsEtQQeF9nUjpsoIMurGtiYP3axuD
Psgml7rBLsBNJadR9CINlhwWCqxpVVB2PlyMgp9R/r13/fbUxc9xvf5o09cvnSo1fOyX7yA89f4e
vrV3WkEM/1fCDZDzKwAAAP//AwBQSwECLQAUAAYACAAAACEA2+H2y+4AAACFAQAAEwAAAAAAAAAA
AAAAAAAAAAAAW0NvbnRlbnRfVHlwZXNdLnhtbFBLAQItABQABgAIAAAAIQBa9CxbvwAAABUBAAAL
AAAAAAAAAAAAAAAAAB8BAABfcmVscy8ucmVsc1BLAQItABQABgAIAAAAIQBh+J+VxQAAANoAAAAP
AAAAAAAAAAAAAAAAAAcCAABkcnMvZG93bnJldi54bWxQSwUGAAAAAAMAAwC3AAAA+QIAAAAA
" fillcolor="white [3201]" stroked="f" strokeweight=".5pt">
   <v:textbox>
    <![if !mso]>
    
 
--
  |  


 </span><![endif]><!--[if gte vml 1]></o:wrapblock><![endif]--><br
style='mso-ignore:vglayout' clear=ALL>
<!--EndFragment-->
</body>

</html>


## $References$
1. H. Ahmadi, M. Armstrong and A. Tavighi, (2018). “Quantifying the Shielding Effect of Trees Against Lightning Strikes for Power Transmission Lines”, 2018 IEEE Canadian Conference on Electrical & Computer Engineering (CCECE), Quebec, QC, Canada, pp. 1-5. http://doi.org//10.1109/CCECE.2018.8447591

