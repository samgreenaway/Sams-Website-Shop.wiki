## What's in the solution?

There are three projects for this solution, an MVC 5 web project, a service layer class library and a unit test project. 

The web project contains a sample website built using ASP.NET MVC 5, the front-end is a modified bootstrap template with four pages; a pricing table with buy now buttons, a purchase confirmation / invoice page, an order cancel page and an error page. The project makes use of Castle Windsor DI container and is used in this very simple example to decouple the call back controller from the PayPal service.

The service layer contains a service which provides an interface to PayPal PDT (Payment Data Transfer) to retrieve data related to PayPal transactions, it contains a service interface and class and a data model class.

The unit test project contains a simple unit test for testing the output of the PayPal service with known transaction id's.

## PayPal Set-up

This application connects to the PayPal Sandbox as it is only a demonstration. You will need a PayPal sandbox test buyer account to simulate the payment process. You can sign up to a test account here:
https://www.sandbox.paypal.com/us/signup/account