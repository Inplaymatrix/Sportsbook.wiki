# [Back To Sportsbook Home Page](https://github.com/Inplaymatrix/Sportsbook/wiki)

> _**** 1. Getbet Detail - How long does API able to get? ****_
- Current Month + Previouse Last Two Months (Calendar Month)

> _** 2. Getbet Detail result is base on what kind of time? **_
- Getbetlog is base on Match Time, Sportsbook BO also follow Match Time, if Mix Parlay bet, merchant need to get all the matches match time, especially last match time.

> _** 3. Sunflower API Whitelist? **_
- Currently no need to whitelist, will implement soon (No ETA Yet), after implement, merchant need to submit the IP for whitelist.

> _** 4. What is the logic of VND & IDR currency in Direct Integration of Sportsbook? **_
- Direct Integration Sportsbook and IMON Sportsbook's logic is same, system is base on 1:1000, frontend and backoffice also same.
- **Example:** If player transfer 1000 VND in Merchant site, Merchant fire API of transfer to Sportsbook is 1 (Merchant need to do filter by their side)