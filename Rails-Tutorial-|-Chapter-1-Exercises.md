# Rails Tutorial | Chapter 1 Exercises

### 1.1.1 Prerequisites

1. **Which website hosts the Ruby gem for Ruby on Rails?**
https://rubygems.org/?locale=pt-BR

2. **What is the current version number of Rails?**
Rails 5.1.5

3. **As of this moment, how many total times has Ruby on Rails been downloaded?**
123.994.123 times

### 1.3 The First Application

1. **According to the default Rails page, what is the version of Ruby on your system? Confirm by running ruby -v at the command line.**
`ruby -v` =>
`ruby 2.5.0p0 (2017-12-25 revision 61468) [x86_64-linux]`

2. **What is the version of Rails? Confirm that it matches the version installed in Listing 1.1.**
`rails -v` =>
`Rails 5.1.4`

### 1.3.4 Hello, World!

1. **Change the content of the hello action in Listing 1.7 to read “hola, mundo!” instead of “hello, world!”.**
```
def hello
    render html: "Hola, Mundo!"
end
```

2. **Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!” (Figure 1.16).18**
```
def hello
    render html: "¡Hola, mundo!"
end
```

3. **By following the example of the hello action in Listing 1.7, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.9 so that the root route goes to goodbye instead of to hello**
```
def goodbye
    render html: "Goodbye, World!"
end

root 'application#goodbye'
```

### 1.5.4 Heroku deployment, step two

1. **By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”.**
```
def hello
    render html: "Hola, Mundo!"
end
```

2. **As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku.**
`git push heroku` => `Everything up-to-date`

### 1.5.4 Heroku Commands
1. **Run heroku help to see a list of Heroku commands. What is the command to display logs for an app?**
```
$ heroku help

>> Help topics, type heroku help TOPIC for more details:

 2fa
 access          manage user access to apps
 addons          tools and services for developing, extending, and operating your app
 apps            manage apps
 auth            heroku authentication
 authorizations  OAuth authorizations
 buildpacks      manage the buildpacks for an app
 certs           a topic for the ssl plugin
 ci              run an application test suite on Heroku
 clients         OAuth clients on the platform
 config          manage app config vars
 container       Use containers to build and deploy Heroku apps
 domains         manage the domains for an app
 drains          list all log drains
 features        manage optional features
 git             manage local git repository for app
 keys            manage ssh keys
 labs            experimental features
 local           run heroku app locally
 logs            display recent log output
 maintenance     manage maintenance mode for an app
 members         manage organization members
 notifications   display notifications
 orgs            manage organizations
 outbound-rules
 pg              manage postgresql databases
 pipelines       manage collections of apps in pipelines
 plugins         add/remove CLI plugins
 ps              Client tools for Heroku Exec
 redis           manage heroku redis instances
 regions         list available regions
 releases        manage app releases
 run             run a one-off process inside a Heroku dyno
 sessions        OAuth sessions
 spaces          manage heroku private spaces
 status          status of the Heroku platform
 teams           manage teams
 twofactor
 webhooks        setup HTTP notifications of app activity
```

The command to show Heroku logs is `heroku logs`

2. **Use the command identified in the previous exercise to inspect the activity on your application. What was the most recent event? (This command is often useful when debugging production apps.)**
```
$ heroku logs

>> 2018-03-07T15:37:57.841522+00:00 heroku[router]: - at=info method=GET path="/favicon.ico" host=vast-caverns-64426.herokuapp.com request_id=082e9dc9-4983-4e02-9a9b-6290c99f6e73 fwd="191.179.227.94" dyno=web.1 connect=1ms service=2ms status=200 bytes=143 protocol=https
```


