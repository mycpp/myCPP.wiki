# Welcome to the Tool User Guide

We'll walk you through the steps to using our tool.

This guide includes:
* [What is the Clean Power Plan?](#what-is-the-clean-power-plan-?)
* [How does this tool work?](#how-does-this-tool-work-?)
* [State Selection](#state-selection)
* [Map](#map)
* [CO<sub>2</sub> Emissions Graph](#CO<sub>2</sub>-emissions-graph)
* [Sliders](#sliders)
* [Walkthrough](#walkthrough)

Looking for how the EPA determined each state's goals? Click [here](https://github.com/bccpp/myCPP/wiki/How-does-EPA-arrive-at-the-CPP%E2%80%99s-2030-State-Goals%3F) for an explanation and example.

##What is the Clean Power Plan?##

In 2014 the United States Supreme Court ruled that the Environmental Protection Agency (EPA) is authorized to regulate carbon dioxide (CO<sub>2</sub>) emissions.  As a result, the EPA finalized the Clean Power Plan (CPP) in 2015 detailing state responsibilities in the regulation of CO<sub>2</sub>  emissions.  The CPP requires each state to generate an energy portfolio which leads to a 30% reduction from 2005 CO<SUB>2</SUB> emissions by 2030.  The state’s energy portfolio includes all energy generating sources, such as natural gas and coal plants, nuclear power plants, wind farms and solar farms.   The CPP applies to energy generating sources which are eligible under EPA guidelines to be counted towards the 30% CO<SUB>2</SUB> emission reduction requirements. 

##How does this tool work?##

The myCPP tool allows any user to adjust a state’s energy portfolio in order to meet the CPP’s requirements.  The user can pick any state and quickly see a snapshot of the state’s energy portfolio, such as: 

•	How close is the state to meeting CPP requirements?
•	How many energy generating sources exist in the state? 
•	What kind of sources are there?  
•	How much power is provided by each source? 
•	How much CO<SUB>2</SUB> is emitted by each source? 
•	How much of the anticipated consumer energy demand is being met? 

##State Selection##

The user first selects which state he or she would like to work with.  With the exception of Alaska, Hawaii and Vermont, every U.S. state is included.  Alaska and Hawaii are excluded from the CPP due to their relative isolation from the continental U.S., and Vermont is excluded because Vermont imports all energy from the surrounding states.  

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image1.png)

[(return to the top)](#welcome-to-the-tool-user-guide)
##Map##

Each state’s energy generating sources (power plant) is depicted with a colored circle.  The location of the circle corresponds to the location of the plant in the state. The color of the circle corresponds to the energy type, which is listed in the Plant Type key.  

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image2.png)

The user may select either Generation (MWh) Map or Carbon Emissions (tons of CO<sub>2</sub>) Map.

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image4.png)

The size of the colored circle in the Generation Map displays the proportional amount of energy provided by each power plant in 2012, and the size of the circle in the Carbon Emissions Map displays the amount of CO<SUB>2</SUB> emissions per power plant in 2012.  This allows the user to compare each power plant’s energy generation and CO<SUB>2</SUB> emissions. 

Generation (MWh) Map

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image5.png)

Carbon Emissions (tons of CO<sub>2</sub>) map:

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image6.png)

The user may click each power plant to learn more about the plant, including the plant name, energy fuel type, and category.  Categories include the power plant type, such as coal (COALST) or natural gas (NGCC), or will say EXCLUDE.  The EXCLUDE category means that the selected power plant cannot be counted as part of the selected state’s CO<SUB>2</SUB> emissions reduction calculations under CPP and other EPA guidelines.  

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image3.png)

[(return to the top)](#welcome-to-the-tool-user-guide)

##Meeting 2030 Consumer Demand & CPP Requirements##

A state must meet 100% of consumer energy demand.  Since new power plant construction or modification can take several years, states must anticipate consumer demand decades in advance.  Because the CPP requires a 30% reduction in CO<SUB>2</SUB> emissions by 2030, the myCPP tool allows the user to make changes to the state’s energy portfolio and see how those changes affect the state’s ability to satisfy both 2030 consumer demand and CPP requirements.  

A state may use either the rate-based or mass-based calculation method when creating an energy portfolio to meet CPP requirements.  Rate-based calculations are based on pounds of CO<SUB>2</SUB> emitted per megawatt hour (MWh) generated.  The myCPP tool displays the selected state’s CO<SUB>2</SUB> emitted in these units.  For comparison, a typical U.S. household uses around 10 MWh per year.  Mass-based calculations are based on total tons of CO<SUB>2</SUB> emitted.  The myCPP tool displays this in millions (M) of tons of CO<SUB>2</SUB>.  

The 2030 consumer energy demand is indicated using a total percentage.  The user’s goal is to meet 100% of the consumer demand.  The selected state’s 2012 CO<SUB>2</SUB> emissions is shown in gray, and the potential CO<SUB>2</SUB> emissions total based on the user’s energy portfolio changes is shown in orange.  A red bar indicates the state’s goal in order to reduce CO<SUB>2</SUB> emissions by 30%.  The user can click rate-based or mass-based calculations in order to view the differences in projected CO<SUB>2</SUB> emissions.

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image7.png)

The mass-based CPP compliance calculations are based on tons of CO<sub>2</sub> emitted:

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image8.png)

The user makes changes to the state energy portfolio using bar sliders.  Moving each slider left or right changes the percentage of the 2030 consumer demand met and the state’s CPP compliance.  The user’s goal is for both percentages to reach 100%.  The user is able to achieve both goals by adjusting plant modifications, energy capacity additions and energy capacity reductions:

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image9.png)

Limits are set on each energy generation source in order to mimic the EPA’s future use and efficiencies projections based on past historical trends. 

[(return to the top)](#welcome-to-the-tool-user-guide)
##Sliders:##

##Plant Modifications##

The Plant Modifications tab allows the user to adjust a state’s coal heat rate improvements, natural gas combined cycle (NGCC) average capacity factor, and nuclear capacity uprates.  The heat rate is way to measure the efficiency of energy generation of a coal or natural gas plant.  The higher the heat rate, the better the plant’s energy efficiency.  
The NGCC average capacity factor refers to the energy generation from a natural gas plant counted toward meeting average state consumer demand.  For example, a plant with a 40% average capacity factor will reliably provide 40% of the total energy generation ability.  The additional unused capacity allows the natural gas plant to provide additional energy generation during peak hours when consumption is high, such as summer afternoons with high air conditioning demand.  An increase in NGCC capacity factor decreases the need for new construction of energy generating sources.  

Nuclear capacity uprates increase the allowed power output of a nuclear power plant as specified by the Nuclear Regulatory Commission.  Similar to increasing NGCC capacity factors, this decreases the need for new construction of energy generating sources.  

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image10.png)

##Capacity Additions##

The user may also increase the capacity of any CPP-eligible energy sources.  These adjustments assume that the state will commit to new construction.  This new construction may be used as an alternative or in addition to plant modifications when adjusting the state’s energy portfolio.  In addition, the user is able to see the impact of different types of new generation capacity versus plant modifications alone.

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image11.png)

##Capacity Reductions## 

Similar to capacity addition, the user may also decrease the capacity of any CPP-eligible energy sources and see the corresponding effects on 2030 consumer demand and CPP requirements.  These adjustments assume the state will either reduce energy production or shut down existing energy generation sources.  

![](https://raw.githubusercontent.com/bccpp/myCPP/master/documentation/screenshots/media%20for%20wiki/image12.png)

[(return to the top)](#welcome-to-the-tool-user-guide)
