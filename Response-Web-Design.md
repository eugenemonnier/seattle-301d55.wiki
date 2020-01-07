Since 2009, the percentage of global web pages served to mobile phones has skyrocketed from 0.7% in 2009 to 52.2% in 2018.<a href="https://www.statista.com/statistics/241462/global-mobile-phone-website-traffic-share/"><sup>1</sup></a> Due to this, it is more common to design and develop for mobile first and then using responsive web design (RWD), adjust for desktop/laptop. One of the primary ways of creating RWD is through media queries that affect the styling of the page based on the device's screen size. The format for this is as follows:

    @media screen and (min-width > 950px) {
      body {
        font-size: 18px;
      }
      .div-images {
        display: flex;
      }
      nav a {
        display: inline-block;
        padding: 2rem;
      }
    }

For devices that have displays with a width resolution greater than 950px, this example will change the body font-size to 18px. All elements with the class .div-images will change their display property to flex. And all anchors inside the nav element will have their display property set to inline-block and have their padding adjusted to 2rem. 

You can completely change the style and layout of your website to fit various devices.