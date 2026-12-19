We are currently modelling tree growth with climatic effects as well as GP. We include two GPs in our model, one accounts for short-term patterns (e.g., a sudden canopy gap due to the death of a surrounding big tree) and the other accounts for long-term patterns (e.g., ring width changes due to age). The following model is the basic model without partial pooling, if we add in multiple stand, we will have a stand-level intercept.

$$
f_{i,t} = \alpha + \beta_{temp}(Temp_{summer,t} - 10) + \beta_{wp}\frac{Precip_{winter,t} - 1000}{500} + \beta_{vpd}(Vpd_{winter,t} - 10) + GP_{short}(\gamma_{short}, \rho_{short}) + GP_{long}(\gamma_{long}, \rho_{long})
$$

$$
\log(rw_{i,t}) \sim \mathrm{Normal}(f_{i,t}, \sigma)
$$

where  indexes trees and $t$ indexes years. $\gamma$ is the amplitude and $\rho$ is the length scale of each Gaussian process.

Parameters: 

$$\alpha$$ : log of the baseline ring width of a tree at baseline climate

$$\beta_{temp}$$ : effect of summer temperature

$$\beta_{wd}$$ : effect of winter precipitation

$$\beta_{vpd}$$ : effect of winter maximum Vpd

$$\rho_{long}$$ and $$\gamma_{long}$$ : length scale parameter and amplitude parameter for long-term GP

$$\rho_{short}$$ and $$\gamma_{short}$$ : length scale parameter and amplitude parameter for short-term GP

$$\sigma$$ : Overall standard deviation

Data:

$$Temp_{summer,t}$$, $$Precip_{winter,t}$$, $$Vpd_{winter,t}$$ : We downloaded climate data from PRISM monthly data, summer is defined as June to August, and winter is defined as September to May. Vpd is max vpd.

For each tree, we define its number of total observation, year of the start of the observation and end of the observation

