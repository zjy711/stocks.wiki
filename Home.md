**Welcome to the Mailer App!**

* Introduction:

Mailer is a simple Rails app sends Email via widely used email services, like Mailgun.

Mailer provides a POST Api "/email", once you call it with email parameters, Mailer will validate the payload, process the email body, and send the email via service like Mailgun if it passes the validation.

Currently it only supports Mailgun, it'll surpport more services in future and switching service is very easy.


* How to install the Mailer App:

This app is built with ruby-2.2.5 and rails 5.1.4
Check out the app 
run `bundle`
run `rails s`

Now you can call the endpoint

* How to use/test the api

The endpoint is "http://localhost:3000/email", you can use your preferred api client or extension to test. CURL, Httparty, RestClient, or Chrome Extension "Advanced API Client". A simple way to test is:

Go to the app location,
run `rails console`


Sample Test is open Rails c. Use RestClient to call the end point /email.json


response = RestClient.post 'http://localhost:3000/email.json', to: 'zjj711@gmail.com', to_name: :jiajunzhu, from: 'zjy711@gmail.com', from_name: "Ann's Bakery", subject: "Greetings from Ann's Bakery!", body: "Happy Holidays!"

* Tech notes:

** Which language, framework, and libraries you chose, and why. Tradeoffs you might have made, anything you left out, or what you might do differently if you were to spend additional time on the project.

** library picked:
ROR, Rspec-rails: Elegant
rest-client - easy to use, and Mailgun uses it.

** Tradoffs:

1. Some places are hardcoded since I'm using mailgun sandbox testing doamin. In real life the domain_name, api_key should be stored as envoirment variable, it'll be easier to set and change for diferent enviorment, most importantly, api_key should be a secret and never checked into codebase. 

Also in code I hard coded the recipient name to my pesonal email since the snadbox domain can only sent to verified recipient. 

Since I only worked on it for ~ 10hours. For now the code doesn't anlayze the Mailgun api resopnse. could be an imporvment in future. 



** Might do different if more time:

1 May build a way to store incoming request and update it depends on mailgun, easier for testing.
2 deploy on heruku for checkout
3 implement the other service and test out how to swith easily. 
4 store the mail service name like :mailgun in an envoriment virable instand of application config(as you requested). In this case redeploying is not required for switching, for example if you are using heruko


