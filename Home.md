# Lab2 - Weather App
## Introduction
This is a weather application that includes two textboxes for city and state. Users are able to enter either one of the inputs or both and the application displays weather for the time of the request as well as future forecast for every 3 hours. Our application utilizes OpenWeatherMap API to get the weather information.

## Objectives
Our Objective is to display current weather details as well as weather forecast for every 3 hours for the city or state entered. We aim to provide an interactive UI for best user experience. 

## Design/Implementation
1. First page: 
This is the 1st page users see, when they visit out website. They have the options to enter either state or city. If they enter just the city or state it displays weather for only the corresponding input. If they enter both it displays weather for the city for better and more accurate result.
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/kc_input.png)
1. Input validation: 
The application validates user input as well. It informs the user if they click search button without entering any value either in city or state textbox.
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/empty_alert.png)
1. Components & services:
We have few components and a service. weather service provides a specialized class that performs most of our data gathering. Weather service has two method getCurrentWeather & getHourlyWeather, which expect location as an argument and calls the OpenWeatherMap, retrieves the data and maps the data to our weather interface (user-defined data type). 
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/weather_service.png)
TopNavBar component displays the TopNavbar. Weather component displays the weather details. It subscribes to the getCurrentWeather method from weather services and includes appropriate image depending weather condition. It also subscribes to getHourlyWeather and displays it in the website. weather.html page uses bootstrap to visualize the gathered data in a nice UI.
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/component1.PNG) 
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/component2.PNG)
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/component3.PNG)
we have used state class to get full name of state from abbreviations.
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/state.png)

## Input/Output
Users can input state abbreviation or full state name to get the weather details. 
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/abb_input.png)
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/abb_result.png)
Users are able to get weather details by entering a city too.
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/kc_input.png)
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/kc_result.png)
![](https://github.com/paul-gmz/ASE-Lab2/blob/master/documentation/kc_result_2.png)

## Issues/Limitation
We have a few limitations. As OpenWeatherMap requires us to purchase the pro version to get hourly data, we were only able to show weather forecast for every 3 hours.
## Conclusion
The application provides a great UI and displays the weather details in a well readable format. However, we can include more functionality like weather forecast for a week. We can also make our UI more standout by using animated background for the corresponding weather condition.
