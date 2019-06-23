# Welcome to the User-Registration-Form-Using-jQuery-and-Bootstrap

## Building A User Input Form Using Bootstrap and jQuery

**QUICK SUMMARY**

The speed of development is one of its major advantages. If you want to develop an application or a website promptly, it is imperative to consider using Bootstrap. It helps to save your coding effort by offering less CSS functionality and pre-built blocks of code rather than structuring code from the scratch.This article aims to help you avoid mistakes and assist you with building your own User Input Form.
> Why Bootstrap ?
- Bootstrap is the most popular framework for creating layouts. 
- Bootstrap's responsive CSS adjusts to phones, tablets, and desktops.
- Mobile-first styles are part of the framework.
- Bootstrap is compatible with all modern browsers (Chrome, Firefox, Internet Explorer, Safari, and Opera).

> What is jQuey ?

jQuery is a lightweight, "write less, do more", JavaScript library.The purpose of jQuery is to make it much easier to use JavaScript on your website.jQuery takes a lot of common tasks that require many lines of JavaScript code to accomplish, and wraps them into methods that you can call with a single line of code.jQuery also simplifies a lot of the complicated things from JavaScript, like AJAX calls and DOM manipulation.
The jQuery library contains the following features

HTML/DOM manipulation
CSS manipulation
HTML event methods
Effects and animations
AJAX
Utilities

* Tip: In addition, jQuery has plugins for almost any task out there.

### IF YOU SEARCH FOR HOW TO CREATE USER INPUT FORM USING jQuery AND BOOTSTRAP,YOU WILL come across many different approaches and libraries.HTML,CSS-in-JS libraries,Validation using Bootstrap Validators.You come across all of these in articles and blogs, tutorials.

 How do we choose between them? Why do so many approaches exist in the first place? If you’re already comfortable with one method, why even consider moving to another?

In this article, I’m going to take a look at the code I have used for creating registration form using Bootstrap and validating it using jQuery. I’ve worked on, comparing features from what I’ve actually encountered rather than summarizing the content.We will have a look at bootstrap forms also have a look at not just how we style forms in a beautiful way like this but also how we validate them and make sure that we provide good user feedback to ensure our users can really work with our forms in the way we want them to work with.

## Getting Started

This tutorial was created from a programmer’s perspective and If you have atleast some basic knowledge of HTML and CSS,It should help you get started with creating, organizing and maintaining a user registration form.

> Requirements

Before starting, there are some requirements that we have to cover to define the code using Bootstrap and validating it.

> Creating Registration form using Bootstrap

Now we're going to create a Bootstrap template of User Registration Form by including the HTML,Bootstrap CSS and JS files, as well as other JavaScript dependencies like jQuery.

> How do we add forms ?

It's actually pretty straight forward first of all we add the form element not strictly required for bootstrap but semantically it makes sense to create a HTML form I guess and in there a typical form obviously has some inputs.let's say we add an input element type text and we could give that some name like maybe user name whatever you want to fetch eventually with that input and we could have another input maybe off type password and we could well fetch the user password so this would be like a typical standard form.

* Tip: Create a basic HTML form and add CSS and Bootstrap links to it

![HTML 5](https://www.oxfordwebstudio.com/user/pages/06.da-li-znate/sta-je-html/sta-je-html.jpg)

Now we probably also want to have some labels to give the user an idea of what we actually want to get so we could add a label here for an element with the ID user name, so let's add that ID here too and this is not required by bootstrap this just semantically makes sense here and let's add another label in front of the password for an element with the ID password so let's add this ID here.
Also add ID first name and last name along and keep it optional.Further add a checkbox of Terms and Conditions page and make it mandatory.

* Tip: Create div’s of class “form-group” for every different ID’s.

![Div's](https://i.stack.imgur.com/KvsHF.png)

> Text Styles properties that you can define within a text style:

* Font size
* Font weight
* Line-height
* Letter spacing

### BUTTONS!
Every system has different types of buttons to represent the importance of the actions. You can start having both primary and secondary buttons with only texts and one size, but the reality is that you’ll probably end up having to maintain something like this:

* 2 color types (Primary | Secondary)
* 2 sizes of buttons (Regular | Small)
* 4 content types (Text Only | Icon Only | Text + Icon right | Icon Left + Text)
* 5 states (Default | Hover | Active | Disabled | Focus)

Now what about checkboxes and radio buttons,well we can style these too so let's quickly go back to the HTML code and in there let's add an input which is of type checkbox where we also of course want to add a label which shows the text after the checkbox here and there we could maybe say accept terms and conditions.Also add radio button for SignUp and save it all.

Before we move on to validation styles let’s understand what are different validation tools.

> Data Validation

Data validation is the process of ensuring that user input is clean, correct, and useful.

### Typical validation tasks are:

* has the user filled in all required fields?
* has the user entered a valid date?
* has the user entered text in a numeric field?
Most often, the purpose of data validation is to ensure correct user input.

Validation can be defined by many different methods, and deployed in many different ways.

Server side validation is performed by a web server, after input has been sent to the server.

Client side validation is performed by a web browser, before input is sent to a web server.

> Why jQuery ?

Whatever your preferences are in terms of JavaScript frameworks and libraries, jQuery has played a big part in the JavaScript ecosystem.

It used to be much more popular a few years ago, and now some of the needs of jQuery have been superseded by modern browsers (luckily!), but this JavaScript library is still used by a lot of people.

> Why did jQuery become so popular in the first place? 

First, jQuery was born in a world where JavaScript applications weren’t a thing. In the early-mid 2000s JavaScript was mainly used to power slideshows and other widgets that appeared inside a page, like image galleries, date pickers and so on. It wasn’t powerful enough to do a lot of things without being too slow (computers were slower too, of course).

![jQuery](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTl-EO4yt40CHycn2yO-Mzhg2LkoEywWs_L2lnlUYEn9kU-mzI)

> Why jQuery and Javascript aren't same ?

Since jQuery is nothing but a library of JavaScript, it cannot replace JavaScript. All jQuery code is JavaScript, but jQuery doesn’t include all the JavaScript code.
 
One thing you should understand is that they are not two programming languages; instead, they both are JavaScript. jQuery is just optimized to do the common scripting functions with fewer lines of code.

1. Lines of code
 
Many actions like Animate, Delay, Fade-In can be done using jQuery with very few lines of code. On the other hand, JavaScript will take lots of lines of code for the same.
 
We can consider a simpler example, 
Suppose I want to select all elements having class- simple-li,
 
If I use JavaScript,
 document.getElementsByClassName("simple-li");  
On the other hand, if I use jQuery,
 $('simple-li') 

2.  Performance
 
If you check the performance of the two, you can find that plain JavaScript is faster than jQuery for accessing DOM. But JavaScript can be slower when you write some complex logic given the fact that we may make major mistakes or use poor code which may lead to a performance hit. On the other hand, jQuery has been tested for years to use best and fast JavaScript codes.
 In my view, it is not right to compare the two or you cannot say one is better than the other. We need to use whichever is better suited to our requirement.

![jQuery](https://cdn0.scrvt.com/scrival/f12614ef3f2b8cd8/1511c0b9ee15/v/62b28a8340e5/19-DOM-Filtering-with-jQuery.jpg)
 
In this tutorial for this form validation we will be using jQuery plugin,the plugin offers a lot of features and also helps you define your own validation logic.

Before we can start using the plugin in our fields, we have to include the necessary files in our project. There are two different files to include. The first is the core file, which includes the core features of the plugin, including everything from different validation methods to some custom selectors. The second file contains additional methods to validate inputs.

Since this is a jQuery-based plugin, you will also need to add a link to the jQuery library.

First of all bootstrap offers a couple of helper classes which we can manually add to our elements to our form elements to change the appearance off the inputs,for example let me show you what I mean what we can do is we can go to an input let's say - the first name is validated and on the server so the form we submitted and on the server we found out that it's invalid.The first name is invalid now what we typically do is we send back the page from the server and we add CSS classes to the inputs which were incorrect to signal well that they were incorrect and to give the user some UI help in filling the form out correctly .So what we do is we go to that input which we want to mark invalid and add a validation condition.

> How does the Code Execution goes on ?

### Layout 

## HTML
Our design consists of a Bootstrap form with a couple of input fields and a submit button. For this example we have used 3 different types of input fields - a text input, a password input, and an email input.
## CSS
We've also added some basic CSS styles to make the form a bit easier on the eyes

## Validation Types
HTML5 offers a nice and easy way for inline validation, using input attributes. There is a large number of attributes available, we will only take a look at some of the most common. For a full list you can visit this excellent [MDN Guide](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes)

> required

This attribute specifies that the input field can not be empty. It requires the user to enter something before submitting the form.

## Steps of Code Execution:

* First create a new HTML document and save it with name index file [Index MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Index)
* Import bootstrap validate ASN to HTML document create a new element with classes container and margin 
* Create Row and Column element.
* Create a card element and a form element and input with label element and also create a more input field such as max text input UserName required,input password required,input email required,input first name,input last name.
* Create Div's of class type - "Form group" , further you can read about Div's at [MDN Div](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div)
*  We will also add labels to let the user understand input field specified.
* Let's add some Javascript files(.js) for verification of our user registration form. [Javascript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* To send a valid request we need to add bootstrap validators
* Add a script code and you could outsource it into seperate file and I'll write it inline
* Here we will get access to our form by using document query selector method and access my form by it's tag
* Use query selectors as we have multiple classes
* Now add event listener for the sign up event and provide a function that should be executed when this event occurs.
* We will check whether our form is valid or not by calling check validity(a built in method offered by browser) [Check Validity MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSelectElement/checkValidity) and if it is false then our form is invalid
* Then we can prevent default so that no request is sent.[Prevent default MDN](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) as we are preventing the form if it's invalid.
* Add was-validated class and add needs validation in line 15,that allows the bootstrap to assign the right style to elements of the input.
* To let bootstrap understand that something is invalid add some built-in attributes to our input fields i.e is "required".
* Add a button class for checking out the terms and conditions.[Buttons MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)

 ## Conclusion
Finally,our User Registration Form is created and ready to be deployed.

> Link To Our Project:[User Registration Form](https://pankaj14476.github.io/User-Registration-Form-Using-jQuery-and-Bootstrap/)