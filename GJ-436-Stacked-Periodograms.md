Stacked periodogram analysis of several combinations.

We have the following activity indicators from CARMENES and HARPS:
HARPS: Ha, CaHK, CaI, NaI and HeI.
CARMENES: Ha, CaIRTa, CaIRTb, CaIRTc, NaD1, NaD2, HeD3, TiO and VO.

For now, the epoch of interest are HARPS' 2008, CARMENES' 2016 and CARMENES' 2024. For that reason, the activity indicators used in these plots are the ones corresponding to the the chunks of those epochs where the signal was the highest.

First, lets plot the stacked periodogram (SP hereinafter) of ALL the activity indicators of those best epochs for all the instruments.

![ALL_indicators_HARPS2 1-CARMENESsubset1-CARMENESnewObs](https://github.com/danirevi5/SPI_Summary/assets/101326944/d8147daf-dbd0-4ff3-8492-a826aa42d199)

The AND periodogram shows a very shy peak between the 2.8d and 2.64d vertical lines. The same applies to the OR periodogram, the one with more interest as Patrick said. However, we don't have a way to asses a significance to those peaks.

Now let's plot the SP of ALL the indicators for the individual instruments and epochs:
HARPS 2008:
![ALL_HARPS](https://github.com/danirevi5/SPI_Summary/assets/101326944/adab4608-96a9-42a2-9b59-bac3940eabd8)

CARMENES 2016:
![ALL_CARMENES_Old_Subset1](https://github.com/danirevi5/SPI_Summary/assets/101326944/77f63ca7-7b3b-4682-9058-9d625fd6f6de)

CARMENES 2024:
![ALL_CARMENESnewObs](https://github.com/danirevi5/SPI_Summary/assets/101326944/58c5b9d3-bf2a-4149-a227-bbb9642653a8)

As we are looking for chormosferic modulations, we can make the SP of only the indicators where the signal appears: CaHK for HARPS, CaIRTa for CARMENES 2016 and 2024:
![CaHK-CaIRTa_HARPS2 1-CARMENESsubset1-CARMENESnewObs](https://github.com/danirevi5/SPI_Summary/assets/101326944/80a31480-d1eb-47cb-9b9e-69b923a021bc)
In this case we can see a really clear peak around 2.8d. The main contributor of that peak is the CaHK time series from HARPS, as it is where the signals is more evident and significant. We can plot the SP of that single time series to show it. HARPS CaHK 2008:
![CaHK_HARPS2 1](https://github.com/danirevi5/SPI_Summary/assets/101326944/7367c383-1140-4333-949c-903c5028c431)

And if we only plot the SP of CARMENES 2016 and 2024 CaIRTa indicator:
![CaIRTa_CARMENESsubset1-CARMENESnewObs](https://github.com/danirevi5/SPI_Summary/assets/101326944/06f65fa8-e742-48d8-a8fb-cc12969975b4)

In the latest observations by CARMENES, a shy peak around 2.4d appears in the Na doublet. Let's plot the SP of the CaIRTa and NaD1 and 2 of CARMENES 2016 and 2024:
![CaIRTa-NaD_CARMENESsubset1-CARMENESnewObs](https://github.com/danirevi5/SPI_Summary/assets/101326944/6bcb9600-817d-4c7a-b5d3-0b5eaa23b885)
