# Introduction
* This is a case study of a fictional bike-share company Cyclistic in Chicago, interested in converting casual riders (who purchase a daily or weekly passes) to annual members.
* I was asked to identify differentiating patterns between casual riders and members and recommend marketing strategies accordingly.
*	I was provided with a database of 12 months of usage by members and casual riders, where each row is one ride along with its timestamps, start/end locations (by station name and coordinates), bike type, user type, and ride length.
* I cleaned the data by trimming whitespaces, fixing typos in values, casting values to their intended types, and removing duplicate records.
* Below are the descriptions of the data considered, the main findings, and recommendations that follow the findings. 

# Extracted Data
The following metrics were considered:
* Ride distances
* Ride time of day, divided into three categories: daytime, evening, and night/early morning 
* Ride day of the week
* Bicycle's type - electric or classic
* Ride month and season 
* Ride durations 

In particular, the following combinations were checked:
* For every combination of month, bicycle type, and user type: 
ride count, average ride length, and average distance.
* For every combination of time of day and user type:
ride count, average ride length, and average distance.
* For every combination of day of the week and user type:
ride count, average ride length, and average distance.
* For every combination of day of the week, user type, and bicycle type: 
ride count.
* For every combination of station and user type, how many rides started at the station.

# Main Findings
1.	The average ride length of casual riders with a classic bike is about 29 minutes, and with an electric bike is about 15 minutes, while for members it is 14 minutes with a classic bike, and 11 minutes with an electric bike. Casual riders' ride length with classic bikes is slightly lower on Tue-Thu, at about 25 minutes. It is also lower in winter, at about 23 minutes, with other seasons maintaining about 30 minutes. In the evenings, this number drops to about 26 minutes, compared with about 30 minutes for daytime and night/early morning. Overall, the variance of this figure is low, except for the drop in winter.
2.	Casual users strongly prefer electric bikes - classic bikes consist around a quarter of all rides, as opposed to members that use classic bikes for around a third of their rides. 
3.	Casual users' preference for classic bikes increases during the weekend (Sat-Sun). 

![Distribution of bike type by day of week by casuals](images/casualBikeTypeByDayOfWeek.png)

4.  While the overall percentage of casuals is about a third, this jumps to nearly half on weekends. The absolute number of casuals during the weekend is also higher than weekdays, although the total number of rides is lower on Sunday because of significantly less member riders.

![Ride count and %casuals by day of week](images/casualsByDayOfWeek.png)

5.  In the evening, and to a lesser degree during the night and early morning, there are fewer rides, but the share of casual riders is larger than during daytime. 

![%casuals by part of day](images/casualsByTimeOfDay.png)

6.  In winter, there are far fewer rides by casual riders, whereas in summer, casual riders account for the highest volume of rides. 

![%casuals by season](images/casualsBySeason.png)

7.	During night and early morning, members cover greater distance in less time: 2.32 km in 11.56 min for members, vs. 2.07 km in 15.71 min for casual riders. 
8.	11 origin stations have been identified where casual riders account for over 70% of riders and with more than 15,000 total casual riders.

![High volume casual hubs vs. casual share](images/prominentStations.png)

# Recommendations
1.	Based on finding 8, I would recommend placing ads at the aforementioned 11 origin stations or near them. 
2.	Based on findings 4 and 6, I would recommend showing ads mostly on weekends (Saturdays and Sundays), mostly in Summer, and less during Winter. 
3.	Based on finding 2, I would recommend lowering the price per minute of electric bikes for members, as casuals significantly prefer electric bikes over classic, and may be attracted by a bigger cost spread between the plans.
4. Finding 1 suggests casual riders use classic bikes mainly for leisure or exercise - if commuting were the goal, they would likely prefer electric bikes or another mode of transportation over 30 minutes of manual ride. Finding 5 is consistent with this, showing that during night and early morning, casual riders cover less distance in more time than members. To address this use-case I suggest framing some membership ads around exercise and leisure:
   * Outside peak work hours, especially during the weekend, and at the stations noted above, tie         memberships to exercising, as a form of city-wide gym.
   * Test the effect of framing membership as a commitment to personal time, time together, or            family time. 
   * Offering and advertising a perk to members who ride classic bikes for over 30 minutes, such as       a coupon for future rides, may nudge the casuals who use classic bikes for leisure or sports to      subscribe.
