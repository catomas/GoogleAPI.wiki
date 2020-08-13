# Tutorial

What you want to teach is to create a simple application by consuming a google API
The application that is created is based on providing the latitude and longitude of any country in the world, for this we will use the Google maps API that provides us with this data

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/Aplicacion1.png)

## First

* To start you need to have a text editor (the preferred one) in the tutorial I used Visual Studio Code, You also need to have XAMPP control panel installed, to be able to have php and also to be able to test your application.

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/xampp2.png)

* Now we are going to get the google api, for this we must follow the google documentation

[Google API](https://developers.google.com/maps/gmp-get-started)

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/ApiGoogle3.png)

## Get Stared

### HTML

* the first thing is to use the HTML language to develop our application, create the structure and content

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/html5Codigo.png)

* As we see in the code, labels were used, the header to show the main part, an input and a button to create the interaction. This would look like

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/html4.png)

### PHP

* The code to consume the API is very simple, it consists of a url of the google maps API and followed by the credentials in the part **_"YOURKEY"_**, an array is created where the API data is saved in Json format, finally we get the information we need, which is the longitude and latitude.

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/php6codigo.png)

* The logic is already created, if we go back to the application we see that if I write Colombia and Argentina, it returns the latitude and longitude

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/php7Colombia.png) ![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/php8Argentina.png)

### CSS

* The application is already created, the only thing missing are the CSS so that the application looks more aesthetic

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/css9codigo.png)

* css is very intuitive, we can see that it says color, font, size and that they are concatenated with the labels


* And the application is already created

![](https://github.com/catomas/GoogleAPI/blob/master/Imagenes/10Total.png)
