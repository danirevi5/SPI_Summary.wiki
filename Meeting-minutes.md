<b><h1>Meeting minutes</h1></b>

<details>
<summary><b>14/05/2024</font></b></summary>

- Send the data so you can play around with it -> [ALL]

- Check if there are more APT observations -> [Crsitina]

- Check if NARVAL has started observing GJ 436 -> [Pedro]

- Start working on simulations trying to find what combination of periods and sampling can explain the peaks [Dani, ALL?]
    - I will start a Jupyter notebook whit this analysis so you can see all the steps I take.

- Overplot the spectra in the CaII IRTa region -> [Dani]

- Try Gaussian Processes -> [Rafa,Lev]

</details>

***

<details>
<summary><b>16/10/2023</font></b></summary>

Roberto recap the last minutes

- Dani updates on how the tentative SPI signal in GJ 436 was affected when removing the points that oulied 2 sigma but below the media. They almost don't have contribution to the signal.

- Roberto has analyzed CARMENES GJ 436 data to explain why the second half of the dataset had larger errorbars.
  The data with the higher errorbars look like they have the shorter exposure times with the highest airmass.
  Pedro suggest to plot error bars vs SNR
  
- Pedro asks for the progress on individual targets.

- Pedro asks Patrick for the plans for the next months publications
    Paper about what can we learn about the activity indicators on the SPI sample.
    Paper about the trend deviations of photosferic indicators due to broadening. 
    	He will try to get it done by the end of the year.

- Patrick suggest to publish SPI papers quite close in time.
- Pedro suggests putting deadlines for writing the papers, independently of whether we get the time or not.

- Patrick SPI paper:
  Discuss and propose a draft of the paper. **Deadline: 2 weeks**. <br>
  He will include Volker's new data regarding R'HK with a similar plot.
  Slow rotators that are active. Why?

- Pedro mentions that our presentations in the IAA group meeting should only last 5 min and go to the point.

</details>

***

<details>
<summary><b>10/11/2023</font></b></summary>
MINUTES

- Dani shared the agenda for today
- Ignacio shows his work: SPI and eccentric planets. So far they looked for candidates (transits and RV). Porb <100d, Ecc >0.5, 1 planet. Next step is to estimate the Alfven Radius
   · NASA and Exoplanet.eu: 21 transit and 6 Rv and 33 trasnits and 12 RV.
   · Only coherents in both: 14 transit and 3 RV. (Why must they be coherent in both datasets)
   · Recomend paper from summer: https://arxiv.org/pdf/2309.00324.pdf
   · Pedro mentions that the magnetic field obtained from spectropolarimetric zeeman dopler images is not the same as the one obtained from the Zeeman broadening (Ansgard) of the lines. ZDI tends to produce smaller values. It tends to cancel out part of the photosferic loops. And Zeeman breadenin is too large.
   · Paper of Ilin et al.
   · They will soon have a way of determining Alfven surface radius from values that are easily accesible. If they don't have it they can obtain it trough the Rosby number.

- Patrick shows the figure with Mass vs. logR'HK but with logR'HK/peW'[Halpha], actually log peW'[Halpha]/R'HK, because they do not tend to infinity. He did a plot only for the Halpha active stars and some groups disappear, Plot Lha/LbolR'HK, Mass vs. pEW' Ha/R'HK. Not to much to learn from this plots.
   · Paper progress: anything new to show. He spent most of the time thinking on using stacked periodograms. One problem regarding GJ 436 is that we only see the signal in one activity indicator there will be nothing in the stacked periiodogram.
   · Add today's paper on GJ 1151 about reversal.

- LSTperiod website: https://lstperiod.paginas.ufsc.br/ --> Problem with extracting the data (GLS)

- What happens with Barnard's star?! Look to the spectrum and compare with others, and another template for Barnard's with less observation

- DANI couldn update, we keeps his points:
   ·List from exoplanet.eu or NASA exoplanet archive CARMENEs 382 targets with more than 5 obs.
   ·GJ 436 synthetic data using the same dates to study the alias.
   ·Study l1 periodograms
   ·Put all of GJ436's reasoning in a document
   ·Alias Finder
   ·Deeper analysis of WX UMa TESS.

ACTION ITEMS

- Roberto: look Barnard's star spectrum and look what happens with it.
- Think about how to have some kind of significance on the stacked periodograms. There are no FAP levels. Whom?
- Ignacio: determining Alfven surface radius

</details>

***

<details>
<summary><b>24/11/2023</font></b></summary>
PAST ACTION ITEMS:

* Roberto: look Barnard's star spectrum and look what happens with it.
* Think about how to have some kind of significance on the stacked periodograms. There are no FAP levels. Whom?
* Ignacio: determining Alfvén surface radius.

AGENDA:
- Decide standard procedure for future contributions to SPI section.
  - PRE168 Goffo (TOI-4438 b) URGENT
  - PRE167 Mallorquín AU Mic URGENT or Published
  - PRE165 Murgas (Wolf 327b) URGENT ASK JOSE
  - PRE164 von Stauffenberg (GJ 581)
  - <del> PRE162 Sanz-Forcada (TOI-2093 Neptune in HZ) </del>
  - PRE143 Pérez-Torres (Search for radio emission from sub-Alfvénic star-planet interaction)
  
- Deadline for Patrick's and Dani's draft to be included in list
- Discussion on stacked periodograms

MEETING

**Summary:**
- We have finally decided a standar procedure for future contributions to the SPI section. [Check here](https://github.com/danirevi5/SPI_Summary/wiki/Standard-SPI-contribution-procedure) 
Most of the analysis can be carried out in a matter of few days. For the most interesting systems a deeper analysis could be done.
If the system does not show any hint of SPI the plot that will accompany the section will be Patrick's plot. If there is something remarkable in the activity indicators then one or two more plots could be added (sub-epoch plot of Act.Ind. and rolling periodogram).
- 'AND' version (i.e. multiplication) can show very clear peaks, but they quickly vanish if some indicators do not show a peak at this frequency. 'OR' version (i.e. addition) is more suitable for our work, although it is more noisy in general.
- Sampling effects can lead to very strong peaks (e.g. Barnard's star) or oddly shaped peridograms (e.g. AD Leo). 

We are looking for the next paper to which we can contribute and test our procedure.

**Action items:**
- [Patrick and Dani - 14 Dec]: Have a draft of their papers ready to be shared to the SCT by next CARMENES online meeting 14 Dec.
- [Patrick]:  For now, identify highest N peaks in 'OR' version of chromospheric indicators and check if they appear in 'OR' version of photospheric indicators. We would like to find a sample of stars with chromospheric signals that have no photospheric counterpart.

- [Pedro ASAP] Ask Dai and Kuzuhara about the parameters of the systems they are publishing GJ 4256 and GJ 12.
- [Dani ASAP] Ask José about the status of Mallorquin's AU Mic paper.

</details>

***

<details>
<summary><b>13/12/2023</font></b></summary>

Meeting before Christmas

- Review SPI section from Murgas et al paper.
  - Pedro proposes possible contributions from our side.
  - TOP PRIORITY: See what do we have and if we can contribute to Mallroquin's paper (To be submitted next weeks)

- Pedro would like to see, at some point, a skeleton of the steps and analysis of AU Mic. To see if we can do it, or who can.

Action items:

[Pedro - By next week]: Decide if GJ 436 paper belong to CARMENES series.





</details>
