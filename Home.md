Stopped at 1.7 lesson
### Resources:
* https://www.youtube.com/watch?v=FU_pY2sTwTA
* https://www.youtube.com/watch?v=wCcARVbL_Dk
* https://www.gps.gov/multimedia/poster/poster-web.pdf
* https://www.youtube.com/watch?v=U3eX6QKS9kY
* https://www.e-education.psu.edu/geog862/node/1753
* https://www.e-education.psu.edu/geog862/node/1742#:~:text=The%20C%2FA%20Code%20or,carrier%20by%20phase%20modulation%2C%20too.
* https://hackaday.io/project/20965-full-stack-gps-receiver
* piazza.com course:
    * Go see quizzes, homework and laboratories!
    * Lectures:
        * https://www.youtube.com/watch?v=o1Fyn_h6LKU&list=PLGvhNIiu1ubyEOJga50LJMzVXtbUq6CPo&index=1
    * Books:
        * [Global Positioning System: Signals, Measurements, and Performance by Pratap Misra (Author), Per Enge](https://www.amazon.com/Global-Positioning-System-Measurements-Performance/dp/0970954425)
        * [A-GPS: Assisted GPS, GNSS, and SBAS by Frank van Diggelen ](https://www.amazon.com/GPS-Assisted-GPS-GNSS-SBAS/dp/1596933747/ref=sr_1_1?crid=2M6I4CK4LXX4I&keywords=A-GPS%3A+Assisted+GPS%2C+GNSS%2C+and+SBAS&qid=1653396913&s=books&sprefix=a-gps+assisted+gps%2C+gnss%2C+and+sbas%2Cstripbooks%2C40&sr=1-1)
            * see www.gps-lab.org 
    * Syllabus:
        * Part I. Fundamentals of GPS Introduction
            * Introduction
                * How GPS works and what it does for us (Enge)
                * Course objectives & schedule (Enge, van Diggelen)
                * The Joy of GPS (van Diggelen)
	        
            * Module 1: How GPS Works (Enge)
                * How GPS works
                * Navigation in Our Lives: The Exxon Valdez
	        
            * Module 2: Pseudoranges (Enge)
                * Linearization & error analysis
                * Accuracy & dilution of precision (DOP)
                * Differential GPS
                * Navigation in Our Lives: Landing Airplanes Using GPS
                * Experiment A: Accuracy 
	        
            * Module 3: Orbits and Signals (Enge)
                * Satellite orbits
                * Signals, codes
                * Navigation in Our Lives: Maritime & Air Surveillance
                * Experiment B: Satellite Visibility
        * Part II. Modern GPS receivers: cell phones, tablets and more!
            * Module 4: Receiver Design Basics (van Diggelen)
                * Power, Receiver design
                * Acquisition
                * Navigation in Our Lives: GPS in sports
                * Experiment C: GPS Signal Power
	        
            * Module 5: Assisted GPS (van Diggelen)
                * Supplanting the Navigation Message
                * Improving Sensitivity
                * Navigation in Our Lives: “There’s an app for that” 
	        
            * Module 6: The Future of GPS and Satellite Navigation (van Diggelen)
                * GNSS, all Global Navigation Satellite Systems
                * GLONASS, QZSS, Beidou, Galileo, IRNSS, and Future GPS (GPS III)
                * Navigation in Our Lives: GPS everywhere

#### Overview :
* GPS is comprised of 
    * **GPS satellite** (Space Segment): 
        * sends two major pieces of information which are 
            * the **Satellite Tx time** the signal was launched by the satellite (based on **Atomic Clock** found on board).
            * the **Satellite's location** with respect to the Earth at the time of transmission.
        * Contains these hardware:
            * **GPS almanac**: used by **GPS satellite** to keep track of its own **location** with respect to earth; also this information is updated from ground stations and contains info about other satellites as well..
            * **Atomic Clock**.
        * satellites operate at:
            * **LEO**: Lower Earth Orbit; satellites in this orbit cover very little earth surface and mostly used for survilance.
            * **MEO**: Medium Earth Orbit; satellites in this orbit cover 1/3 of the Earth surface.
            * **GEO**: Geostationary Equatorial Orbit; satellites in this orbit revolve with Earth and appear stationary as a result.
            * Orbits at the speed of about 2 miles per second.
    * **GPS Receiver** (User Segment):
        * receives the **Satellite Tx time** stamp and determines its **distance** from the satellite based on the **Satellite Tx time** and the **Receiver's Rx time**.
        * **Assisted GPS** receives **Ephemeris** and **Clock Information** over a **cellphone link** instead of the **Satellite Link**
    * **Ground Stations** (Control Segment):
        * utilize **radars** to determine the satellite's **location** in space and update the satellite with its **location** with respect to earth since moon's gravity affects the satellite's movement in the orbit.
* Operating principle: thus based on the information provided above, we can see that GPS location is determined based on: 
    1. **Satellite's Tx Time**.
    1. **Satellite's Location** (a.k.a. Ephemeris).
    1. **Receiver's Rx Time**.
    1. **The Speed of Radio Wave (~300M m/s)**.
* Location Mapping (**trilateration** not to be confused with **triangulation** nor **multilateration**): 
    * **2D trilateration** - calculates **Latitude** and **Longitude** (Meridians)
    * **3D trilateration** - same as 2D but includes **altitude**. 
* Precision/Performance:
    * 1 ns delay causes 1 foot (13 cm; sounds like it should be much greater distance) error.
    * **Ionosphere** affects precision of the signal since the signal passing thru it experiences **refraction**.
    * Clock precision of a **GPS receiver**:   1/10^5 or 10/10^6  (ten of a billionth) of a second.
    * General Relativity
        * **Gravity Effect** (**General Relativity**): Time runs **faster** as gravitation force **weakens** meaning satellite clocks run faster causing **-7 us error** every 24 hours.
        * **Speed Effect** (**Special Relativity**): Due to Satellite to Earth rotational speed difference, the satellite's clock run **+45.850 us slower every 24 hours.
        * 45.850 us - 7 us = 38.6 us per day (10 km per day pseudo-range error) - resolved by running the **GPS receiver**'s clocks at slightly **slower** frequency  (**10.22999999543 MHz** instead of **10.23 MHz**)
* Projections:
    * **Mollweide** Projection (True **Shape**)
    * **Cylindrical Equal-Area** Projection (True **Area**))
    * **Mercator** Projection (True **Direction**).
    * **Lambert Conformal Conic** Projection (cone over the earth; earth is projected onto the cone; the cone is unrolled.)
    * All projections distort the earth.

**Datums** and **Coordinate systems**:
* **Datum** defines where a **cartesian origin** is set (**NAD83**, NAD27 all use different geographical location). 
* **Datum** defines the **quantification** of **size** and **shape** of the earth.
* When using **GPS** with a **map**, the **datum** and the **coordinate systems** must match between the two (GPS and map).
* GPS actually operates based on Datum WGS84 and the ECEF (Earth Center4ed Earth Fixed) coordinate system.
* Two types of coordinate systems:
    * **Angular Coordinate System** (Lat/Long is a commonly used by GPS)
    * **Rectangular coordinate system** (UTM/UPS Universal Transverse Mercator is commonly used by GPS)
    * How about mixed coordinate systems that use both angle and distance like **Spherical Coordinate System**.
* say something:
    * UTM/UPS
        * Example: 11T 0557442m E 4836621m N 
    * MGRS
* **NAVSTAR** (US), **GLONASS** (RU), **GALLEO** (EU), **IRNSS** (India - non Global), **BEI-DOuw2** (China - non Global)
* Keplerian Elements:

    <img src="https://github.com/alex-aleyan/gps/blob/main/001.png" width="800">

    * Image Source: [Lesson 1.7 Navigation Messages](https://www.youtube.com/watch?v=DM4bikQdbDA&list=PLGvhNIiu1ubyEOJga50LJMzVXtbUq6CPo&index=8)
    * Orbit shape defining parameters (all contained in **Navigation Message**?):
        * 2*a - major axis
        * a - semi-major axis
        * e - eccentricity; if e=0, then it's a circle. GPS Orbits are close to circle but are in fact eliptic.Remember that earth is not necessary located at the center of the Orbit/Ellipse, but often at one of the focal.
    * Orbit to Earth orientation parameters:
        * i - inclination; defines pitch/angle of the orbital place to equatorial place.
        * Ω [Capital Omega]- right ascension of the ascending node; the angle of the vector (the vector stretching from the earth to the point on the orbit that crosses thru the equatorial place) with respect to the Vernal Equinox (what longitude is that? Greenwich, GB? ).
        * ω [Lower Case Omega] - ascending node to Perigee angle.
        * ν [nu[ - true anamely angle; satellite to Perigee
#### GPS Satellite:
* Each Satellite sends 3 pairs of the GPS Links.
* A Navigation Link consists of 2 threads of data - Navigation Signal and Navigation Message:
    * Navigation **Message**:
        * Transmitted at the bit rate of **50 bits/s**.
        * Contains the **Clock** (**Satellite's Tx Time**) and **Ephemeris** (**Satellite's Location**) information.
        * Each **message** consists of **25 Pages** ( takes **12.5 mins** = 25 Pages x 30 seconds = 750 sec).
        * Each **Page/Frame** consists of **5 Subframes** (takes **30 seconds** = 5 subframes x 6 seconds per subframe).
        * Each **Subframe** consists of 300 bits (takes **6 seconds** = 300 bits / 50 bps).
            * **Subframe1** (TLM, HOW, GPS Week Number, SV Accuracy and Health, Satellite Clock Correction Terms)
            * **Subframe2** (TLM, HOW, Ephemeris Parameters)
            * **Subframe3** (TLM, HOW, Ephemeris Parameters)
            * **Subframe4** (Almanac and Health Data for Satellites 25-32, Special Messages, Satellite Configuration Flags, and Ionospheric and UTC Data)
            * **Subframe5** (Almanac and Health Data for Satellites 1-24, Almanac Reference Time, Almanac Week Number)
            * Note: **Subframe4** and **Subframe5** contain **Almanac Information** which contains data about **current satellite** and **all other satellites**. Because this information is vast, it is **NOT** sent over **a signal Page/Frame** but requires **all 25 Pages/Frames** for it all to be transmitted to a **GPS Receiver**.
        * **Time Offset** (relative to GPS System)
            * The difference between **factual Tx time** and **nominal Tx time**. 
            * Determined with the help of **Ground Stations**.
    * Navigation **Signals**:
        * **Message Carrier** **@ 1.57542 GHz** for **L1** and **@ 1.2276 GHz** for **L2**.
        * **Navigation Data** **@ 50 bps** and **Code @ 1.023 Mcps** (Million Chips per Second) are modulated onto the **Message Carrier** via **Phase Modulation**.
#### GPS Receivers:
#### Ground Stations:
- Responsibilities:
    - Tracks GPS Satellite's factual location.
    - Estimates satellite's clock and orbit.
    - Keeps GPS time
    - Uploads data (to the receiver?) that describes each satellite's correct clock and orbit.
    - Commands maneuvers to correct the orbit or to compensate for any satellite failures.
    - Commands small clock corrections.